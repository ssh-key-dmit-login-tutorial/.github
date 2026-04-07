
> DMIT 的 VPS 默认强制使用 SSH 密钥登录——不支持密码登录。这对新手来说可能是第一道坎。这篇文章从零开始，手把手带你完成整个流程。无论你用的是 Windows、macOS 还是 Linux，看这一篇就够了。

---

## 为什么 DMIT 要用 SSH Key 登录？

很多人买了 DMIT 的 VPS，第一件事就是打开 XShell 或者 PuTTY，输入 IP、root、密码……然后连不上。

不是密码错了，是根本没有密码这回事。

DMIT 从一开始就选择了更安全的方式：**SSH 密钥登录（Key-based Authentication）**。所有默认镜像都禁用了密码认证，只接受密钥。

这个设计逻辑很简单——密码可以被暴力破解，密钥不行。一个 2048 位的 RSA 密钥，就算用全世界的算力同时跑，你的孙子的孙子都等不到结果。

所以 DMIT 不是在给你添麻烦，是在帮你少踩坑。

搞清楚这一点之后，我们来说怎么用。

---

## 关于 DMIT：先认识一下这家服务商

在进入教程之前，简单说说 DMIT 是什么来头，这样你后面操作的时候心里有底。

DMIT 是 2017 年成立的 VPS 服务商，美国纽约注册，背后团队有中文背景，所以客服可以直接用中文沟通。他们主打的是**高端优化线路**——洛杉矶、香港、东京三个机房，每个机房都有 CN2 GIA、CMIN2 或 CMI 等中国大陆优化线路可选。

硬件方面清一色 AMD EPYC 处理器 + NVMe SSD，不超售。很多人用过之后说，晚高峰延迟稳在 160ms 左右，丢包率极低，这在这个价位段很难得。

支付支持支付宝、微信、PayPal，对国内用户很友好。

👉 [点击查看 DMIT 最新套餐与优惠](https://www.dmit.io/aff.php?aff=13832)

---

## SSH Key 是什么？基础概念扫盲

用最简单的话说：

SSH 密钥是一对文件——**公钥**和**私钥**。

- **公钥**（public key）：放在服务器上，可以公开，相当于锁
- **私钥**（private key）：保存在你本地电脑里，不能泄露，相当于钥匙

登录的时候，你的 SSH 客户端拿出私钥，服务器用公钥验证，匹配就放行。整个过程没有密码参与，安全性远高于传统密码登录。

DMIT 在你创建 VPS 的时候，会自动帮你生成这对密钥，然后让你下载私钥文件。公钥已经自动配置到服务器里了，你只需要把私钥保存好，用来登录就行。

---

## 第一步：购买 VPS 并下载 SSH 私钥

### 1.1 注册并购买

打开 DMIT 官网，注册账户，选好套餐。购买完成后，VPS 一般在 3 分钟内开通，同时会发邮件通知你。

👉 [前往 DMIT 选购合适的 VPS 套餐](https://www.dmit.io/aff.php?aff=13832)

### 1.2 下载私钥——这一步非常关键

VPS 开通后，第一次点进后台管理页面，会**自动弹出一个 SSH 密钥管理的对话框**。

这里有两个按钮：下载公钥、下载私钥。

**你需要点击"下载私密金钥（Download Private Key）"**，把压缩包保存到本地。

> ⚠️ 特别注意：**私钥只能下载一次**。如果你不小心关掉了弹窗、或者没有保存就离开了，你就只能去"SSH 金钥管理"页面重新生成密钥对。重新生成之后，记得重启 VPS 才能生效。

解压下载的压缩包，你会看到两个文件夹：

- `public_key/` — 里面是公钥，已经配置到 VPS 上了，你不需要管它
- `private_key/` — 里面是你真正需要的东西：
  - `id_rsa.pem` — 给 macOS/Linux 和 Windows OpenSSH 用
  - `id_rsa.ppk` — 给 PuTTY、XShell 用

把这个文件夹放在你能记住的地方，比如 `D:\ssh_keys\dmit\`，别乱放。

---

## 第二步：使用 SSH Key 登录 VPS

根据你使用的工具，选择对应的方法。

### 方法一：命令行（Windows CMD / PowerShell / macOS / Linux Terminal）——推荐新手直接用这个

这是最通用、最简单的方式。Windows 10 以上系统已经内置了 OpenSSH，不需要安装任何东西。

**Windows 用户：** 打开 CMD 或者 PowerShell，输入：

bash
ssh -i D:/ssh_keys/dmit/private_key/id_rsa.pem root@你的VPS_IP -p 22


**macOS / Linux 用户：** 打开 Terminal，先设置私钥权限（这步是必须的，否则 SSH 会拒绝使用这个私钥）：

bash
chmod 600 /path/to/private_key/id_rsa.pem


然后连接：

bash
ssh -i /path/to/private_key/id_rsa.pem root@你的VPS_IP -p 22


第一次连接会弹出一个确认提示，问你是否信任这台服务器的指纹，输入 `yes` 回车就好。

如果 Windows 提示 `bad permissions` 错误，说明私钥文件权限过于宽松。解决方法：右键 `id_rsa.pem` → 属性 → 安全 → 高级，把所有者改为当前用户，禁用继承，只保留当前用户的"完全控制"权限。

---

### 方法二：XShell

XShell 是很多国内用户习惯用的 SSH 客户端，操作也不复杂。

1. 打开 XShell，点击菜单栏"工具" → "用户密钥管理者"
2. 点击"导入"，选择解压出来的 `id_rsa.pem` 文件，导入成功
3. 点击"文件" → "新建会话"，填入会话名称和 VPS 的 IP 地址
4. 点击左侧"用户身份验证"，方法选择 `Public Key`，用户名填 `root`，选择刚才导入的密钥
5. 如果私钥没有设置密码，密码栏留空
6. 点击连接，第一次会弹出安全警告，选择"接受并保存"

---

### 方法三：PuTTY

PuTTY 使用的是 `.ppk` 格式的私钥，DMIT 下载包里已经包含了这个文件，直接用就行。

1. 打开 PuTTY，在 `Session` 页面填入 IP 和端口（22）
2. 左侧导航进入 `Connection` → `SSH` → `Auth`
3. 点击 `Browse`，选择 `id_rsa.ppk` 文件
4. 回到 `Session`，点击 `Open` 连接
5. 登录用户名填 `root`

---

### 方法四：Termius（手机 / 跨平台）

如果你需要在手机上管理 VPS，或者喜欢跨平台工具，Termius 是个不错的选择。

1. 打开 Termius，点击左上角下拉菜单，选择 `Keychain`
2. 点击 `+` 导入私钥，选择 `id_rsa.pem` 文件
3. 新建 Host，填入 IP、用户名 `root`，认证方式选择 `Key`，选择刚才导入的密钥
4. 连接

---

## 第三步：可选进阶——上传自己生成的公钥

如果你不想用 DMIT 生成的密钥，或者你想用同一个密钥管理多台服务器，可以上传自己的公钥。

**生成密钥对（如果你还没有的话）：**

bash
ssh-keygen -t rsa -b 2048


一路回车，默认会在 `~/.ssh/` 目录下生成 `id_rsa`（私钥）和 `id_rsa.pub`（公钥）。

**上传公钥到 DMIT：**

进入 DMIT 后台，找到对应 VPS 的管理页面，点击"SSH Key Management"，找到"SSH Public Key"编辑入口，把 `id_rsa.pub` 里的内容粘贴进去，保存。重启 VPS 后生效。

之后你就可以直接用 `ssh root@IP` 连接，不用每次指定 `-i` 参数（前提是把私钥放在默认位置 `~/.ssh/id_rsa`）。

---

## 常见问题排查

**Q：连接时提示 "Permission denied (publickey)"**

可能原因有几个：
- 私钥文件没有正确指定（检查 `-i` 后面的路径）
- 私钥文件权限不对（Linux/macOS 需要 `chmod 600`）
- 密钥生成后 VPS 没有重启（上传自定义公钥后需要 Reboot）

**Q：私钥丢失了怎么办？**

进入 DMIT 后台 → VPS 管理页面 → SSH Key Management → 重新生成密钥，下载新的私钥，然后重启 VPS。

**Q：可以改成密码登录吗？**

可以，但不建议。如果你一定要用密码，可以在连接到 VPS 之后，手动修改 `/etc/ssh/sshd_config`，把 `PasswordAuthentication no` 改为 `yes`，然后重启 SSH 服务。但这会大幅降低安全性，请自行评估风险。

**Q：IP 被墙了怎么办？**

DMIT 有免费换 IP 政策：IP 被墙的情况下，每 15 天可以免费更换一次，其他情况收费 5 美元/次。2026 年 1 月之后已经支持用户在后台自助换 IP，不需要发工单等客服了。

---

## DMIT 全系套餐价格对比表

以下是截至 2026 年的 DMIT 各机房完整套餐信息，供你参考选购。

### 洛杉矶 LAX — Premium 系列（三网 CN2 GIA）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1000GB | 1Gbps | $9.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=237) |
| Pocket | 2核 | 2GB | 40GB SSD | 1500GB | 4Gbps | $14.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=238) |
| STARTER | 2核 | 2GB | 80GB SSD | 3000GB | 10Gbps | $29.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=239) |
| MINI | 4核 | 4GB | 80GB SSD | 5000GB | 10Gbps | $58.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=240) |
| MICRO | 4核 | 4GB | 160GB SSD | 7000GB | 10Gbps | $74.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=241) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 15000GB | 10Gbps | $168.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=242) |
| LARGE | 8核 | 16GB | 320GB SSD | 25000GB | 10Gbps | $338.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=243) |
| GIANT | 12核 | 24GB | 640GB SSD | 50000GB | 10Gbps | $619.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=244) |

### 洛杉矶 LAX — Eyeball 系列（电信联通 AS9929 + 移动 CMIN2）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 2GB | 20GB SSD | 1500GB | 2Gbps | $9.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=245) |
| Pocket | 2核 | 2GB | 40GB SSD | 3000GB | 4Gbps | $14.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=246) |
| STARTER | 2核 | 2GB | 80GB SSD | 5000GB | 10Gbps | $29.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=247) |
| MINI | 4核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $58.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=248) |
| MICRO | 4核 | 4GB | 160GB SSD | 14000GB | 10Gbps | $74.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=249) |
| MEDIUM | 6核 | 8GB | 160GB SSD | 30000GB | 10Gbps | $168.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=250) |
| LARGE | 8核 | 16GB | 320GB SSD | 50000GB | 10Gbps | $338.88/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=251) |
| GIANT | 12核 | 24GB | 640GB SSD | 100000GB | 10Gbps | $619.99/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=252) |

### 洛杉矶 LAX — Tier 1 系列（VOLUME 大流量，AMD EPYC 9005）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| V2C2G | 2核 | 2GB | 40GB SSD | 5000GB | 10Gbps | $14.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=169) |
| V2C4G | 2核 | 4GB | 80GB SSD | 10000GB | 10Gbps | $23.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=170) |
| V4C4G | 4核 | 4GB | 120GB SSD | 20000GB | 10Gbps | $36.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=171) |
| V4C8G | 4核 | 8GB | 160GB SSD | 40000GB | 10Gbps | $52.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=180) |
| V8C16G | 8核 | 16GB | 240GB SSD | 80000GB | 10Gbps | $119.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=172) |
| V12C24G | 12核 | 24GB | 320GB SSD | 160000GB | 10Gbps | $199.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=173) |

### 洛杉矶 LAX — Tier 1 系列（GENERAL，AMD EPYC 9004）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| G2C4G | 2核 | 4GB | 80GB SSD | 4000GB | 10Gbps | $16.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=234) |
| G4C8G | 4核 | 8GB | 160GB SSD | 8000GB | 10Gbps | $36.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=235) |
| G8C16G | 8核 | 16GB | 320GB SSD | 12000GB | 10Gbps | $79.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=236) |
| G12C24G | 12核 | 24GB | 480GB SSD | 240000GB | 10Gbps | $119.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=174) |
| G16C32G | 16核 | 32GB | 640GB SSD | 320000GB | 10Gbps | $199.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=175) |

### 洛杉矶 LAX — Tier 1 系列（低配年付/月付）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB SSD | 1000GB | $36.90/年 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=71) |
| TINY | 1核 | 1GB | 20GB SSD | 2000GB | $6.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=116) |
| STARTER | 2核 | 2GB | 40GB SSD | 4000GB | $12.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=117) |
| MINI | 2核 | 4GB | 80GB SSD | 8000GB | $21.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=118) |
| MICRO | 4核 | 4GB | 120GB SSD | 16000GB | $32.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=119) |

### 香港 HKG — Premium 系列（三网 CN2 GIA，延迟最低）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 1GB | 20GB SSD | 500GB | 1Gbps | $39.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=123) |
| STARTER | 1核 | 2GB | 40GB SSD | 1000GB | 1Gbps | $79.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=124) |
| MINI | 2核 | 2GB | 60GB SSD | 1500GB | 1Gbps | $119.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=125) |
| MICRO | 4核 | 4GB | 80GB SSD | 2000GB | 1Gbps | $159.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=126) |
| MEDIUM | 4核 | 8GB | 160GB SSD | 2500GB | 1Gbps | $179.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=127) |
| LARGE | 8核 | 16GB | 320GB SSD | 3000GB | 1Gbps | $239.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=128) |
| GIANT | 8核 | 24GB | 640GB SSD | 6000GB | 1Gbps | $499.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=129) |

### 香港 HKG — Eyeball 系列（三网 CMI 优化）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINYv2 | 1核 | 1GB | 20GB SSD | 1000GB | 1Gbps | $29.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=210) |
| STARTERv2 | 1核 | 2GB | 40GB SSD | 2000GB | 2Gbps | $59.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=211) |
| MINIv2 | 2核 | 2GB | 60GB SSD | 3000GB | 2Gbps | $89.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=212) |
| MICROv2 | 4核 | 4GB | 80GB SSD | 4000GB | 4Gbps | $129.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=213) |
| MEDIUMv2 | 4核 | 8GB | 160GB SSD | 6000GB | 4Gbps | $199.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=214) |
| LARGEv2 | 8核 | 16GB | 320GB SSD | 12000GB | 4Gbps | $389.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=215) |
| GIANTv2 | 8核 | 24GB | 640GB SSD | 24000GB | 4Gbps | $789.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=216) |

### 香港 HKG — Tier 1 系列（国际线路）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB SSD | 1000GB | $36.90/年 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=197) |
| TINY | 1核 | 1GB | 20GB SSD | 2000GB | $6.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=198) |
| STARTER | 1核 | 2GB | 40GB SSD | 4000GB | $12.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=199) |
| MINI | 2核 | 2GB | 60GB SSD | 8000GB | $21.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=200) |
| MICRO | 4核 | 4GB | 80GB SSD | 16000GB | $32.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=201) |
| MEDIUM | 4核 | 8GB | 160GB SSD | 32000GB | $49.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=202) |
| LARGE | 8核 | 16GB | 320GB SSD | 64000GB | $99.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=203) |
| GIANT | 8核 | 24GB | 640GB SSD | 128000GB | $199.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=204) |

### 东京 TYO — Premium 系列（三网 CN2 GIA）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 1GB | 20GB SSD | 500GB | 1Gbps | $21.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=138) |
| STARTER | 1核 | 2GB | 40GB SSD | 1000GB | 1Gbps | $39.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=139) |
| MINI | 2核 | 2GB | 60GB SSD | 2000GB | 1Gbps | $79.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=140) |
| MICRO | 4核 | 4GB | 80GB SSD | 4000GB | 1Gbps | $159.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=141) |
| MEDIUM | 4核 | 8GB | 160GB SSD | 5000GB | 1Gbps | $259.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=142) |
| LARGE | 8核 | 16GB | 320GB SSD | 8000GB | 1Gbps | $429.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=143) |
| GIANT | 8核 | 24GB | 640GB SSD | 15000GB | 1Gbps | $799.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=144) |

### 东京 TYO — Eyeball 系列（三网 CMI 优化）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|------|-----|------|------|--------|------|------|------|
| TINY | 1核 | 1GB | 20GB SSD | 1000GB | 1Gbps | $25.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=221) |
| STARTER | 1核 | 2GB | 40GB SSD | 2000GB | 2Gbps | $55.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=222) |
| MINI | 2核 | 2GB | 60GB SSD | 3000GB | 2Gbps | $85.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=223) |
| MICRO | 4核 | 4GB | 80GB SSD | 4000GB | 4Gbps | $119.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=224) |
| MEDIUM | 4核 | 8GB | 160GB SSD | 6000GB | 4Gbps | $179.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=225) |
| LARGE | 8核 | 16GB | 320GB SSD | 12000GB | 4Gbps | $369.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=226) |
| GIANT | 8核 | 24GB | 640GB SSD | 24000GB | 4Gbps | $749.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=227) |

### 东京 TYO — Tier 1 系列（国际线路）

| 套餐 | CPU | 内存 | 硬盘 | 流量 | 价格 | 购买 |
|------|-----|------|------|------|------|------|
| WEE | 1核 | 1GB | 20GB SSD | 1000GB | $36.90/年 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=228) |
| TINY | 1核 | 1GB | 20GB SSD | 2000GB | $6.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=131) |
| STARTER | 1核 | 2GB | 40GB SSD | 4000GB | $12.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=132) |
| MINI | 2核 | 2GB | 60GB SSD | 8000GB | $21.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=133) |
| MICRO | 4核 | 4GB | 80GB SSD | 16000GB | $32.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=134) |
| MEDIUM | 4核 | 8GB | 160GB SSD | 32000GB | $49.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=135) |
| LARGE | 8核 | 16GB | 320GB SSD | 64000GB | $99.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=136) |
| GIANT | 8核 | 24GB | 640GB SSD | 128000GB | $199.90/月 |  [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=229) |

> 💡 **套餐选择建议：** 个人博客或轻量用途首选 LAX.T1 系列（WEE 年付仅 $36.9）；面向国内用户建站优先考虑香港 Premium 或洛杉矶 Premium；性价比均衡选 LAX.EB Eyeball 系列；流量需求大选 LAX.T1 VOLUME 系列。

---

## 新手常见错误：这几个坑不要踩

**错误一：购买后没有及时下载私钥**

私钥弹窗只出现一次，很多人手快点掉了。记住，下载私钥是购买后的第一件事，比装系统还优先。

**错误二：把私钥文件随意放置或分享**

私钥就是你的"门钥匙"，泄露了别人就能登录你的服务器。不要传到网盘，不要截图，不要发给任何人。

**错误三：用 Windows 记事本打开 .pem 文件**

记事本可能会破坏文件编码，尤其是老版本 Windows。如果你想查看私钥内容，用 VSCode 或者 Notepad++ 就行。

**错误四：选了 PPK 格式却用命令行连接**

`.ppk` 是 PuTTY 专属格式，命令行 SSH 认不了。命令行要用 `.pem`，PuTTY/XShell 用 `.ppk`，两个文件 DMIT 都给你了，别用错。

---

## 总结

用 SSH key 登录 DMIT，整个流程就三个核心动作：

1. 购买 VPS 后立刻下载私钥，保存到安全位置
2. 根据你用的工具（命令行/XShell/PuTTY），选对私钥格式连接
3. 遇到权限报错，检查文件权限（Linux/macOS 要 chmod 600，Windows 要去掉继承权限）

熟悉了之后，整个过程其实比用密码登录还快——因为你根本不需要输密码。

DMIT 的 SSH key 机制既是安全保障，也是他们严肃对待产品质量的一个缩影。如果你还没有在 DMIT 买过 VPS，现在是个不错的时机：

👉 [查看 DMIT 全部套餐，找到适合你的方案](https://www.dmit.io/aff.php?aff=13832)
