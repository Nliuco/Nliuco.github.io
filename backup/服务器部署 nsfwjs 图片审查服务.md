> 之前把图床换成了 CloudFlare-ImgBed，部署在 Cloudflare Pages 上。最近想给上传的图片加上内容审查，翻官方文档看到安全设置里支持 nsfwjs，但需要自己在服务器上跑一个审查 API。正好 RackNerd 的 VPS 重装后还没正式部署什么服务，就拿它来试试。

> [!NOTE]
> 省流版：VPS 用 Docker 运行 `eugencepoi/nsfw_api`，只监听 `127.0.0.1:5000`，再通过 Cloudflare Tunnel 暴露成 `https://nsfw.example.com`。cf-bed 后台开启图像审查并填入这个地址后，普通图片标记 `everyone`，违规图片标记 `adult` 并默认禁止公开访问。
>
> 文中的域名只是示例，实际部署时换成了自己的域名。

## 1. 请求链路

cf-bed 跑在 Cloudflare 上，是外部程序，没法直接访问 VPS 的 `127.0.0.1:5000`。回环地址只有本机能访问，需要给它一个公网 HTTPS 入口。

常见做法有反向代理和 Cloudflare Tunnel 两种。反向代理是在 VPS 上运行 Caddy/Nginx，监听公网 443 再转发到本机 5000，需要开放 80/443 并处理证书；Tunnel 则是 VPS 主动连上 Cloudflare，公网请求先到 Cloudflare，再通过这条隧道送到 VPS，不需要开放公网端口，也不用自己管证书。最后选了 Cloudflare Tunnel：

```mermaid
flowchart LR
    A["cf-bed 上传图片"] --> B["https://nsfw.example.com"]
    B --> C["Cloudflare"]
    C -->|Tunnel| D["cloudflared"]
    D --> E["http://127.0.0.1:5000"]
    E --> F["nsfw-api 容器"]
    F -->|返回 score| A
```

## 2. 安装 Docker

VPS 是 Ubuntu 24.04、x86_64，还没有装 Docker，用 Docker 官方 apt 源安装。先装依赖并添加 Docker 的 GPG key：

```bash
sudo apt update
# 安装ca证书包, 一般vps上就有
sudo apt install -y ca-certificates curl
# 添加 Docker 的 GPG key, 并授予权限
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

> [!TIP]
> `chmod a+r` 里的 `a+r` 是权限的符号写法：`a` 表示所有人（all），`+` 表示增加权限，`r` 表示可读，合起来就是“让所有人都能读这个文件”。对应的对象还有 `u`（属主）、`g`（组）、`o`（其他人），把 `+` 换成 `-` 就是去掉权限。

然后创建并编辑 `/etc/apt/sources.list.d/docker.list`，比如用 `sudo nano /etc/apt/sources.list.d/docker.list`，把下面这一行写进去（新文件直接写在第一行，已有内容就追加到末尾），保存退出：

```text
deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu noble stable
```

这里的 `noble` 是 Ubuntu 24.04 的版本代号。

写好软件源后更新并安装docker：

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

这几个包分别是：

| 包名                      | 作用                     |
| ----------------------- | ---------------------- |
| `docker-ce`             | Docker 引擎本体，负责运行容器     |
| `docker-ce-cli`         | `docker` 命令行工具         |
| `containerd.io`         | 底层容器运行时，Docker 依赖它     |
| `docker-buildx-plugin`  | 构建镜像用的 Buildx 插件       |
| `docker-compose-plugin` | 提供 `docker compose` 命令 |

装完确认版本和服务状态：

```bash
docker --version
sudo docker compose version
sudo systemctl is-active docker
```

## 3. 启动 nsfw-api 容器

按 cf-bed 文档运行镜像，并加上容器名、只监听本机和自动重启：

```bash
sudo docker run -d \
  --name nsfw-api \
  -p 127.0.0.1:5000:5000/tcp \
  --env PORT=5000 \
  --restart=always \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  eugencepoi/nsfw_api:latest
```

- `-p 127.0.0.1:5000:5000/tcp`：只映射到本机回环地址，不直接暴露到公网
- `--restart=always`：异常退出或服务器重启后自动拉起
- `--cap-drop ALL`、`--security-opt no-new-privileges:true`：去掉容器内进程额外的系统权限、禁止进程提权；这两个是部署时 AI 顺手加的额外保险，不是运行必需，不加也能正常跑

启动后先在本机验证：

```bash
sudo docker ps
sudo ss -lntp

curl -sS "http://127.0.0.1:5000/?url=https%3A%2F%2Fwww.google.com%2Fimages%2Fbranding%2Fgooglelogo%2F2x%2Fgooglelogo_color_272x92dp.png"
```

返回：

```json
{"score":0.00016061133646871895,"url":"https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png"}
```

容器内存占用大约 300MiB，VPS 是 2G 内存，另外有 1G swap，跑起来压力不大。

## 4. 用 Cloudflare Tunnel 暴露 HTTPS

在 Cloudflare 控制台页面操作：进入 **联网 → 创建隧道**，先设定隧道名称，下一步会显示隧道 ID。环境选 **Debian**，架构选 **64 位**，页面会给三条命令，官方说明第 2、3 条选一种执行即可。我选的是第二条，把它复制到 VPS 上粘贴执行：

```bash
# 第一条：添加 Cloudflare 软件源并安装 cloudflared
# ======
# Add cloudflare gpg key
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
# Add this repo to your apt repositories
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
# install cloudflared
sudo apt-get update && sudo apt-get install cloudflared
# ======

# 第二条：注册成系统服务
sudo cloudflared service install <你的 Token>

# 第三条：前台临时运行
cloudflared tunnel run --token <你的 Token>
```

回到 Cloudflare 控制台，给隧道添加一条路由：

- 子域名：`nsfw`
- 域名：`example.com`
- 服务类型：`HTTP`
- 服务地址：`http://127.0.0.1:5000`

保存后，可以用公网地址再测一次：

```bash
curl -sS "https://nsfw.example.com/?url=https%3A%2F%2Fwww.google.com%2Fimages%2Fbranding%2Fgooglelogo%2F2x%2Fgooglelogo_color_272x92dp.png"
```

返回同样的 `score` 就说明公网 HTTPS 入口也通了。隧道创建, 服务器连接这段时间可能得多等一会。

## 5. 接入 cf-bed

在 cf-bed 管理后台进入 **系统设置 → 安全设置 → 上传管理 → 图像审查**：

- 开启图像审查
- 审查服务选择 `nsfwjs`
- API 路径填写 `https://nsfw.example.com`
- 保存

然后上传图片测试。注意图像审查只对非分块上传生效，历史图片不会重新审查。

实测结果：

- 普通图片：`正常 everyone`
- 违规测试图片：`已屏蔽（审查不通过）adult`
- 开启审查之前上传的旧图片标签：`None`

违规图片仍然能上传成功，在管理后台也能看到，但公开访问链接会返回屏蔽页或 404 类页面，拿不到原图。这是 cf-bed 的默认逻辑：`adult` 标签且不在白名单时禁止公开访问，文件本身没有删除。

cf-bed 里的判定规则是：

- `score >= 0.9` → `adult`
- `score >= 0.7` → `teen`
- 其他 → `everyone`
- 请求失败或超时 → `None`，上传仍会成功

所以以前看到 `None` 不代表审查通过，功能没开或者调用失败都会是 `None`。

## 6. 一些注意点

- 这个镜像底层用的是 `open_nsfw`（Caffe / Python 2），不是 TensorFlow.js 的 nsfwjs (后续有空研究一下这个)，镜像比较老
- 接口没有鉴权，而且会让 VPS 去下载传入 `url` 对应的图片；公开到公网后，知道地址的人都能调用，也可能被用来让服务器访问别的网址。不过就自己用用, 到也不用搞那么复杂
- 图片审查只适用于非分块上传；需要阻断时依赖 cf-bed 的 `adult` 标签逻辑

整体流程还算简单, 让AI操作估计一会儿的事儿, 主要是没用过Cloudflare Tunnel这种方式, 正好记录一下。
