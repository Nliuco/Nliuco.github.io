<p align="center">
  <img src="https://assets.pianone.dpdns.org/file/pic/blog/ptzZeMbB.svg" alt="obsidian-logo-text-white-purple.svg" title="Obsidian图片" width="50%">
</p>

> [!NOTE]
> 对于安卓端的操作，建议提前配置好 PC 端（参考：[Obsidian Git 云同步配置（PC 端）](https://blog.pianone.dpdns.org/post/Obsidian%20Git%20-yun-tong-bu-pei-zhi-%28PC%20-duan-%29.html)），这样会省去仓库初始化、Obsidian 插件下载与配置等一系列操作，便于安卓端快速集成使用。下文操作都基于 PC 端已配置好的前提，记录了如何在安卓端进行同步工作的教程。

## 一、安装与拉取仓库

### 1. 下载

可以去 [GitHub 发布页](https://github.com/ViscousPot/GitSync/releases/latest) 或者在 Google Play 应用市场中搜索 [`Git Sync`](https://gitsync.viscouspotenti.al/)，安装到手机上。

### 2. 快速设置

打开下载好的 `Git Sync` 应用：
- 跳过新手教程引导步骤，给予必要的通知和文件访问权限即可
- 快进到 `Set up` 操作

### 3. 身份验证

<img src="https://assets.pianone.dpdns.org/file/pic/blog/4qv9p8Qz.webp" alt="认证方式选择.webp" title="认证方式选择" width="100" />    <img src="https://assets.pianone.dpdns.org/file/pic/blog/EF7HMtOU.webp" alt="用户及令牌填写页面.webp" title="用户及令牌填写页面" width="100" />

默认可以直接使用 `GitHub` 的 `OAuth 提供商`进行身份验证。不过由于 PC 端是在 `Gitee` 上进行的仓库创建和初始化，而 `Git Sync` 并没有直接提供 `Gitee` 的 `OAuth 提供商`，所以我们选择 `GIT 协议` 进行认证，本文选择使用 `GIT 协议` 下的 `HTTPS` 协议进行身份验证。

选择后，提示需要输入 `用户` 和 `令牌`：

- **`用户`**：如果 Gitee 账号在 [`设置 > 个人资料`](https://gitee.com/profile) 里面曾经设置过用户名称，一定要区分这里输入的用户字段是**手机号**而非用户名称，否则无论如何也不能认证成功。
- **`令牌`**：需要到 [设置私人令牌页面](https://gitee.com/profile/personal_access_tokens) 生成一个新令牌，保证令牌拥有合法访问仓库并拉取/推送代码的权限即可；当然，也可以另外设置一个有效期以增强安全性。

输入完成后会出现登录按钮，点击登录按钮会跳转到克隆远程仓库页面。

> [!WARNING]
> `Git Sync` 并不会在此时直接验证输入的用户和令牌是否有效，而是在后面的仓库 clone 时才会提示错误信息，一定要确认好用户名和令牌的正确性！

### 4. Clone 仓库

1. 将自己 Gitee 仓库的 clone 地址复制到 `Git Sync` 的输入栏，点击 `克隆` 按钮。
2. 此时会提供 `直接克隆` 或 `嵌套克隆` 两种方式（具体请查看其弹窗描述），选择其一并指定一个本地目标文件夹 clone 即可。(我选择的是嵌套克隆, 指定存放在Document文件夹下)

## 二、配置仓库级提交作者信息

<img src="https://assets.pianone.dpdns.org/file/pic/blog/E5r23PIe.webp" alt="未配置作者信息的报错.webp" title="未配置作者信息的报错" width=100 />   <img src="https://assets.pianone.dpdns.org/file/pic/blog/tn4RNg9K.webp" alt="GitSync首页.webp" title="GitSync首页" width=100 />   <img src="https://assets.pianone.dpdns.org/file/pic/blog/HJDrRTAm.webp" alt="项目作者信息.webp" title="项目作者信息" width=100 />   <img src="https://assets.pianone.dpdns.org/file/pic/blog/dlLrECNw.webp" alt="全局作者信息.webp" title="全局作者信息" width=100 />

仓库 clone 完成后，还需要为当前仓库配置提交作者信息，否则 Git Sync 无法向远程推送，拉取也受影响。

1. 打开仓库页面，在屏幕中间找到「当前分支 master」下方的「上传更改」按钮。
2. 点击「上传更改」按钮右侧的齿轮按钮，设置当前项目的作者名称和作者邮箱。
3. **作者名称**填写 Gitee 上的用户昵称（不是手机号）；**作者邮箱**建议使用 Gitee 上开启并复制的 [noreply 邮箱](https://gitee.com/profile/emails)。
4. 输入后可能依然会显示拉取/推送错误，可能需要重启生效。

> [!WARNING]
> 不要在 Git Sync 首屏顶部齿轮打开的全局默认配置中填写默认作者名称和默认作者邮箱。这里的全局配置不能代替当前仓库的项目级配置。即使设置了全局默认值，如果项目级作者信息没有配置，推送时日志仍可能提示缺少提交作者名称或邮箱。

## 三、手机端 Obsidian 禁用 Git 插件

<img src="https://assets.pianone.dpdns.org/file/pic/blog/PGXCdx0d.webp" alt="Obsidian左滑侧边栏.webp" title="Obsidian左滑侧边栏" width=100 />   <img src="https://assets.pianone.dpdns.org/file/pic/blog/dmFBeSJz.webp" alt="Git插件设置.webp" title="Git插件设置" width=100 />   <img src="https://assets.pianone.dpdns.org/file/pic/blog/CtcSp8J6.webp" alt="Git插件本设备禁用.webp" title="Git插件本设备禁用" width=100 />

当 clone 完毕仓库之后，`Git Sync` 会检测到我们使用了 Obsidian Git 插件（即之前在 PC 端下载的 Obsidian Git 同步插件）。由于在手机上我们使用 `Git Sync`，二者同时使用可能会有冲突，详见下方 Git Sync 官方文档链接。

**具体操作**：在手机上先打开 Obsidian 的 `Git` 设置，然后启用 **“在此设备上禁用”** 选项。

> [!IMPORTANT]
> 相关说明可参考 Git Sync 官方文档：[文档地址](https://gitsync.viscouspotenti.al/wiki/troubleshooting#concurrent-repository-access)

## 四、启用自动同步

<img src="https://assets.pianone.dpdns.org/file/pic/blog/ctfyWw7e.webp" alt="同步方式配置.webp" title="同步方式配置" width=100 />

`Git Sync` 提供了很多种自动同步的方式，这里我推荐两种：

1. **打开或关闭应用进行同步**：可以选择监听的应用 `Obsidian`，等我们手动打开或者关闭 Obsidian 的时候，`Git Sync` 就会自动帮我们拉取最新的笔记内容并提交本地的变更信息到远程。
2. **计划同步**：可以设置定时多久在后台自动执行一次同步，这里我设置为 `12 小时` 自动同步一次，避免没有打开软件的情况下太长时间仓库不更新。

> [!NOTE]
> 这里需要给 `Git Sync` 启用手机系统的**无障碍功能**，才能保证自动同步功能的正常使用。

到此为止，App 端就可以正常获取最新的笔记内容，在 App 端的变更也可以自动提交到远程分支了~
