之前在 RackNerd 买的服务器上搭过一个 AstrBot，自从小米 token plan 结束之后就没再用过这个机器人，服务器也就一直丢在那儿吃灰。最近想着弄点别的项目玩玩，结果发现怎么都连不上，服务器卡得一匹，一看硬盘还不知道怎么占用到 73% 了，总共才 35 个 G。干脆直接去 RackNerd 后台重装了一遍系统，全程都是在 ChatGPT 6.2 sol 的协助下弄的。

重装完之后第一个问题就来了：还是连不上，特别慢。折腾到后面才发现可能是家里网络的问题，直连美国的服务器延迟太高了，估计得开全局 TUN 代理才行。

也是这之后 AI 给我补了不少服务器维护方面的知识，想着以后避免反复查，还是记录一下吧。

> [!NOTE]
> 省流版：折腾了一晚上，最后发现不是 SSH 被攻击，而是家里网络到洛杉矶服务器的链路不稳，换手机热点后连上了；后面又补了普通用户、公钥登录和 SSH 加固。

## 1. 一开始以为是 SSH 连接被占满了

连不上的时候我完全不知道啥情况，AI 说可能是 SSH 连接被占满了，让我照着提示 `systemctl restart ssh`、`systemctl restart ssh.socket`，结果还是很卡，连不上。当时也没往网络环境上想，就直接把问题丢给 AI 分析，AI 说可能是被网上的脚本恶意扫描占用了 SSH 连接，让我登录 RackNerd 的服务器管理后台，进 HTML 的 Console。

我用 root 账户登进去之后，先看了一下日志：

```shell
ss -lntp | grep ':22'
systemctl status ssh --no-pager
systemctl status ssh.socket --no-pager
journalctl -u ssh -n 30 --no-pager
```

这些命令我之前也见过，装 Arch 的时候经常见 `systemctl`，`journalctl` 也用过几次，但基本都是 AI 告诉我怎么敲我就怎么敲，顶多知道它是个看日志的工具。把输出贴给 AI 之后，它说：

> **当时从日志里看到的情况：**
>
> - `ssh.service` 是 `active (running)`
> - `ssh.socket` 也是 `active (running)`
> - 22 端口确实在监听
> - 日志里每几秒就有一批来自 `77.239.124.220` 的 SSH 暴力尝试，试的用户名包括 `ubuntu`、`super`、`elastic`、`user2` 之类
> - 记录全是 `Failed password` 或 `Invalid user`，没有成功登录的痕迹

AI 判断这可能让新连接在 SSH banner 阶段排队超时，重启 SSH 之后攻击流量马上又涌进来了。不过它让我先别直接封这个 IP，因为得确认这不是我当前网络的公网出口 IP：

```powershell
(Invoke-RestMethod https://icanhazip.com)
```

查出来不是我的 IP，那就放心封了：

```shell
# 先临时封掉这个攻击源
iptables -I INPUT -s 77.239.124.220 -p tcp --dport 22 -j DROP
# 查看规则
iptables -L INPUT -n --line-numbers
# 安装并启用自动封禁工具
apt update
apt install -y fail2ban
systemctl enable --now fail2ban
fail2ban-client status sshd
```

`fail2ban` 之前听说过，据说可以防暴力破解，咱也不知道到底有没有用，反正先装上。后来 AI 又让我临时只放行自己的公网 IP 访问 22 端口：

```shell
iptables -I INPUT 1 -p tcp --dport 22 -s <我的公网IP> -j ACCEPT
iptables -I INPUT 2 -p tcp --dport 22 -j DROP
```

接着又看日志、重启：

```shell
journalctl -u ssh -n 20 --no-pager
reboot
```

结果还是很卡……估计到这里 AI 也觉得不像是攻击的问题了。

## 2. 换端口折腾了一轮

这里得先插一句：折腾的时候我其实还没搞清 ssh 和 sshd 的关系，后来才慢慢分明白。先把这两个东西分清楚，后面的文件和命令才好看懂。

```text
你的 Windows 电脑                          RackNerd 服务器
┌──────────────┐                         ┌──────────────┐
│  ssh 客户端   │  ─── 连接到 2222 端口 ───▶ │  sshd 服务端  │
└──────────────┘                         └──────────────┘
   我敲的命令                                后台一直在跑的服务
```

- `ssh`：我在 Windows 电脑上敲的命令，负责主动去连服务器，比如 `ssh -p 2222 pianone@<服务器IP>`。
- `sshd`：服务器上的后台服务，`d` 就是 daemon（后台常驻程序）。它一直监听 2222 端口，负责检查用户和密钥，通过之后给我一个命令行。
- 所以登录就是我的 `ssh` 去连服务器的 `sshd`，一个发起，一个接收。

相关的文件和命令也分两边：

| 路径 / 命令 | 属于哪边 | 作用 |
|---|---|---|
| `C:\Users\...\.ssh\id_ed25519` | 客户端 | 我的私钥，证明“我是我” |
| `C:\Users\...\.ssh\id_ed25519.pub` | 客户端 | 公钥，可以发给服务器 |
| `/etc/ssh/sshd_config` | 服务端 | 控制服务器上的 `sshd`：端口、能不能密码登录、能不能 root 登录 |
| `/home/pianone/.ssh/authorized_keys` | 服务端 | 记录允许哪些公钥登录 `pianone` 这个用户 |
| `/etc/ssh/ssh_config` | 客户端 | 控制这台机器上的 `ssh` 客户端行为，这次基本没动 |
| `sshd -t` | 服务端 | 检查 `sshd_config` 有没有写错 |
| `sshd -T` | 服务端 | 打印最终生效的配置 |

容易混的一点是 Ubuntu 上管理服务的名字也叫 `ssh`：`systemctl restart ssh` 这个服务名虽然叫 ssh，背后启动的其实就是 `sshd`。

> [!WARNING]
> 改 SSH 端口和防火墙规则时，先保留当前 SSH 会话，另开一个窗口确认新配置能连上再退出，不然容易把自己关在外面。

回到换端口这里。当时 AI 让我逐行执行下面的操作，虽然当时不太理解，但总之都执行完了：

```shell
# 先备份 sshd 配置
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
# 禁用 ssh.socket
systemctl disable --now ssh.socket
# 端口从 22 换成 2222, 找到 #Port 22，改成 Port 2222，保存
vim /etc/ssh/sshd_config
# 检查配置语法
sshd -t
# 重启 ssh 服务
systemctl restart ssh
# 看新的 2222 端口有没有监听上
ss -lntp | grep ':2222'
```

这里的 `-l` 是 listening，`-n` 是 numeric，`-t` 是 TCP，`-p` 是 process，合起来就是只看正在监听的 TCP 端口并显示对应进程；后面接的 `grep ':2222'` 就是只筛选 2222 那一行。

防火墙规则也跟着换成 2222：

```shell
iptables -I INPUT 1 -p tcp --dport 2222 -s <我的公网IP> -j ACCEPT
iptables -I INPUT 2 -p tcp --dport 2222 -j DROP
```

这两行的意思是在 INPUT 链最前面插入两条规则：先放行来自我这个公网 IP、访问 TCP 2222 端口的流量，再把其余访问 2222 的流量丢掉。`-I INPUT 1` 是插到第 1 条，`-p tcp` 指定 TCP，`--dport 2222` 指定目标端口，`-s` 指定来源 IP，`-j` 后面是命中后的动作（`ACCEPT` 放行，`DROP` 丢弃）。iptables 的规则是从上往下匹配的，所以放行规则要排在 DROP 前面。

然后又是反复看日志，等了一轮又一轮，操作依然很慢。把 Console 里的日志截图贴给 AI，它发现我的 IP 已经命中 ACCEPT，SSH 也在监听 2222，日志里有这么一条：

```text
Connection reset by <我的公网IP> [preauth]
```

连接是到服务器了，但 SSH 在认证前的握手阶段被重置了。中间又跟着 AI 试了一些别的 SSH 参数，还是不行。

## 3. 原来是家里网络的问题

折腾到这会儿，AI 才觉得可能是网络问题，让我换成手机热点试试。在那之前先把之前临时加的防火墙规则删掉：

```shell
iptables -D INPUT -p tcp --dport 2222 -j DROP
iptables -D INPUT -p tcp --dport 2222 -s <我的公网IP> -j ACCEPT
```

换成手机热点之后，居然连上了……

> [!IMPORTANT]
> 折腾到最后才确认，问题不在 SSH 本身，而是家里网络到服务器的链路不稳定；换用移动热点或全局代理后连接明显稳定。

非常难受，感觉做开发也不能一点都不懂运维，或者说基础 Linux 知识，哎~

## 4. 收尾：建普通用户，关掉 root 和密码登录

连上之后就是做安全加固了。和之前在自己 Arch 上配置用户组不太一样，Ubuntu 上我是这么配的：

```shell
adduser pianone
usermod -aG sudo pianone
# 验证一下
id pianone
```

然后把我电脑上的公钥复制过去：

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

在服务器上添加公钥：

```bash
install -d -m 700 -o pianone -g pianone /home/pianone/.ssh
vim /home/pianone/.ssh/authorized_keys
# 可以在公钥后面用 # 加注释，区分这是哪个设备的公钥
```

设置权限：

```bash
chown -R pianone:pianone /home/pianone/.ssh
chmod 600 /home/pianone/.ssh/authorized_keys
```

这里的 `700` 和 `600` 是文件权限数字，简单说就是让 `.ssh` 和 `authorized_keys` 只允许 `pianone` 自己访问，其他用户不能看也不能改。权限的详细规则我单独整理在[Linux 文件权限笔记](https://blog.pianone.dpdns.org/post/Linux%20-wen-jian-quan-xian-bi-ji-%EF%BC%9A-shu-zhu-%E3%80%81-zu-he-%20700%20-%20600%20-%20755.html)里，这里就先不展开了。

确认 `pianone` 可以通过密钥登录并且 `sudo whoami` 返回 `root` 之后，再去关掉 root 和密码登录。编辑 `/etc/ssh/sshd_config`，确保有这些配置：

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
```

检查并重启 SSH：

```shell
sshd -t && systemctl restart ssh
```

结果重启完发现还是能用密码登录。AI 让我查一下配置都在哪些文件里生效：

```shell
grep -RniE '^[[:space:]]*(PermitRootLogin|PasswordAuthentication|KbdInteractiveAuthentication|PubkeyAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d 2>/dev/null
```

输出里发现 `/etc/ssh/sshd_config.d/99-ctrl.conf` 里居然还有 `PermitRootLogin yes` 和 `PasswordAuthentication yes`，另外 `/etc/ssh/sshd_config.d/50-cloud-init.conf` 里也有 `PasswordAuthentication yes`。`sshd_config` 里有个 `Include /etc/ssh/sshd_config.d/*.conf`，这些目录里的文件也会生效。99-ctrl.conf 估计是 RackNerd 重装系统或者 Console 初始化的时候生成的，50-cloud-init.conf 则是 cloud-init 的初始化配置，后面如果重装系统或者重新初始化实例，还得回来检查一下。

把这两个文件里的配置也改成 no，再验证最终生效的配置：

```shell
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication'
```

输出变成了：

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

再去 WindTerm 用 root 账号密码登录就登不上了，提示需要公钥，而 root 没配公钥，只能老老实实用 `pianone` 的公钥登录了，这就弄好了。

最后更新了一下系统，看了一眼 fail2ban 状态：

```shell
sudo apt update && sudo apt upgrade
sudo systemctl is-active fail2ban
```

## 5. 后续如果要新增用户

流程基本一样，先用 `pianone` 登录：

```bash
sudo adduser 新用户名
sudo usermod -aG sudo 新用户名
sudo install -d -m 700 -o 新用户名 -g 新用户名 /home/新用户名/.ssh
sudo nano /home/新用户名/.ssh/authorized_keys
sudo chown -R 新用户名:新用户名 /home/新用户名/.ssh
sudo chmod 600 /home/新用户名/.ssh/authorized_keys
```

从新窗口测一下：

```powershell
ssh -p 2222 新用户名@<服务器公网IP>
```

如果这个用户只是跑普通服务、不需要管理服务器，就不要加进 `sudo` 组。

到这里，SSH 连不上的问题算是解决了，服务器的基础防护也差不多到位了：root 和密码登录已经关掉，日常用 `pianone` 的公钥登录，fail2ban 也开着，端口也换成了 2222。虽然中间折腾得挺难受，但好歹把 `ssh` / `sshd`、文件权限这些以前模糊的东西顺带搞明白了一点。先这样吧，后面再部署别的服务继续记。
