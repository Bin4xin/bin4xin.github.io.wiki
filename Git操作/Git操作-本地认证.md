# 🔑 Git 本地认证

> 配置 Git 身份认证方式，实现安全、便捷的远程仓库交互。

---

## 凭据管理器

在 Windows 系统下，首次 push 仓库到 GitHub 时，需要先登录。有两种方式：

**方式一：网页登录**

跳转到网页，在网页上登录后，其凭据会保存在电脑中的 **凭据管理器** 里，下次再 push 时则无需再次输入密码。

---

## 基于令牌（Token）的身份验证

第二种方式就是直接输入 GitHub 给你生成的 **Token** 码。

### 生成 Token 的步骤

1. 在个人设置页找到 **Settings**
2. 找到开发者设置 **Developer settings**
3. 继续找到 **Personal access tokens**
4. 点击 **Generate new token**
5. 在该页面对令牌进行设置（令牌名称、有效期、删改权限等）
6. 生成后复制 Token，粘贴到输入密码的位置即可

> ⚠️ **注意：** Token 即为你的新密码，请妥善保管，不要泄露。

---

## SSH 公钥

使用远程仓库时，设置本机绑定 SSH 公钥，可以实现 **免密码登录**！

### 配置步骤

1. 进入 `.ssh` 目录并生成公钥：

```bash
# Linux / macOS
cd ~/.ssh

# Windows
# 进入 C:\Users\用户名\.ssh 目录

# 生成公钥
ssh-keygen -t rsa
```

2. 将生成好的 `id_rsa.pub` 文件内容复制到 GitHub：
   - 进入 GitHub → **Settings** → **SSH and GPG keys**
   - 点击 **New SSH key**
   - 粘贴公钥内容并保存

3. 验证 SSH 连接：

```bash
ssh -T git@github.com
```

> 成功后会显示：`Hi username! You've successfully authenticated...`