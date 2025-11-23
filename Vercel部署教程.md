# Vercel 部署教程

## 方法一：通过 GitHub 部署（推荐）

### 步骤 1：创建 GitHub 仓库
1. 访问 https://github.com
2. 登录你的账号（如果没有账号，先注册一个）
3. 点击右上角的 "+" 号，选择 "New repository"
4. 填写仓库信息：
   - Repository name: `xiaoya-portfolio`（或其他你喜欢的名字）
   - Description: `Personal Portfolio Website for Xiaoya Xie`
   - 选择 **Public**（公开）
   - 不要勾选 "Add a README file"
5. 点击 "Create repository"

### 步骤 2：上传代码到 GitHub
在你的项目文件夹中打开命令行（PowerShell），依次执行以下命令：

```bash
# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交代码
git commit -m "Initial commit"

# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/xiaoya-portfolio.git

# 推送代码
git branch -M main
git push -u origin main
```

### 步骤 3：在 Vercel 部署
1. 访问 https://vercel.com
2. 点击 "Sign Up" 注册账号
3. **选择 "Continue with GitHub"** 用 GitHub 账号登录
4. 授权 Vercel 访问你的 GitHub
5. 点击 "Import Project"
6. 选择 "Import Git Repository"
7. 找到并选择 `xiaoya-portfolio` 仓库
8. 点击 "Import"
9. 保持默认设置，直接点击 "Deploy"
10. 等待 1-2 分钟，部署完成！

### 步骤 4：访问你的网站
部署完成后，Vercel 会给你一个网址，格式类似：
```
https://xiaoya-portfolio-xxx.vercel.app
```

点击这个链接就能访问你的网站了！

---

## 方法二：直接上传部署（更简单，但不推荐）

### 步骤 1：安装 Vercel CLI
在项目文件夹中打开命令行，执行：
```bash
npm install -g vercel
```

### 步骤 2：登录 Vercel
```bash
vercel login
```
按提示完成登录

### 步骤 3：部署
```bash
vercel
```
按提示操作：
- 第一次会问 "Set up and deploy?"，输入 `y`
- "Which scope?"，选择你的账号
- "Link to existing project?"，输入 `n`
- "What's your project's name?"，输入 `xiaoya-portfolio`
- "In which directory is your code located?"，直接回车（当前目录）
- 等待部署完成

---

## 🎉 部署成功后

### 查看网站
Vercel 会提供三个网址：
- **Production**: `https://xiaoya-portfolio.vercel.app`（主网址）
- **Preview**: 预览网址
- **Inspect**: 部署详情

### 更新网站
如果使用 GitHub 方式：
1. 修改代码后，执行：
```bash
git add .
git commit -m "更新说明"
git push
```
2. Vercel 会自动检测并重新部署

如果使用 CLI 方式：
1. 修改代码后，执行：
```bash
vercel --prod
```

---

## 📝 注意事项

1. **图片文件**：确保 `images` 文件夹中的所有图片都已上传
   - profile.jpg（个人照片）
   - patent1.jpg（专利1）
   - patent2.jpg（专利2）
   - wechat-qr.jpg（微信二维码）
   - paper1.pdf（论文1）
   - paper2.pdf（论文2）

2. **首次访问**：部署后首次访问可能需要等待几秒钟

3. **自定义域名**（可选）：
   - 在 Vercel 项目设置中可以绑定自己的域名
   - 免费版支持自定义域名

---

## ❓ 遇到问题？

### 问题1：git 命令不存在
**解决方案**：需要先安装 Git
- 访问 https://git-scm.com/download/win
- 下载并安装 Git for Windows
- 重新打开命令行

### 问题2：npm 命令不存在
**解决方案**：需要先安装 Node.js
- 访问 https://nodejs.org
- 下载并安装 LTS 版本
- 重新打开命令行

### 问题3：图片显示不出来
**解决方案**：
- 检查图片文件名是否正确
- 确保图片文件已上传到 GitHub
- 检查图片路径是否正确（区分大小写）

---

## 🎯 推荐使用方法一（GitHub + Vercel）

优点：
- ✅ 代码有备份
- ✅ 自动部署，推送代码即更新
- ✅ 可以回滚到之前的版本
- ✅ 更专业的工作流程

