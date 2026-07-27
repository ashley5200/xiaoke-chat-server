# 小克聊天 - 服务端版本

带服务器端的小克聊天应用，支持 MCP 工具集成。

## 🚀 快速部署到 Render（免费）

### 第一步：创建 GitHub 仓库

1. **打开 GitHub**: https://github.com/new
2. **填写信息**:
   - Repository name: `xiaoke-chat-server`
   - Description: 小克聊天服务端
   - 设为 **Public**（Render 免费版需要公开仓库）
3. **点击 "Create repository"**
4. **不要** 勾选 "Add a README file"（我们已经有了）

### 第二步：推送代码到 GitHub

在这个文件夹打开终端，运行：

```bash
git remote add origin https://github.com/你的用户名/xiaoke-chat-server.git
git branch -M main
git push -u origin main
```

### 第三步：部署到 Render

1. **打开 Render**: https://render.com
2. **注册账号**（可以用 GitHub 直接登录）
3. **点击 "New +"** → 选择 **"Web Service"**
4. **连接你的 GitHub 仓库** `xiaoke-chat-server`
5. **填写配置**:
   - Name: `xiaoke-chat`
   - Environment: `Node`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Instance Type: **Free**
6. **点击 "Create Web Service"**
7. **等待部署**（3-5分钟）
8. **完成！** Render 会给你一个域名，如 `https://xiaoke-chat.onrender.com`

### 第四步：在手机上访问

用手机浏览器打开 Render 给你的域名，就能用了！🎉

---

## 💻 本地开发

### 1. 安装依赖

```bash
npm install
```

### 2. 启动服务器

```bash
npm start
```

### 3. 访问应用

- 电脑浏览器: http://localhost:3000
- 手机浏览器（同一WiFi）: http://你的电脑IP:3000

---

## ✨ 功能特性

✅ 聊天对话
✅ 图片发送
✅ 文件发送
✅ 主动消息（每5-15分钟）
✅ 日记功能（每天自动写一次）
✅ 震动反馈
✅ 打字时思考旁白
✅ "阿琚说"小卡片

---

## 🔧 技术栈

- **后端**: Node.js + Express
- **前端**: 原生 HTML + CSS + JavaScript
- **API**: OpenAI 兼容接口
- **未来**: MCP 工具集成

---

## 📝 下一步计划

- [ ] 接入 MCP 工具协议
- [ ] 文件系统访问
- [ ] 网络搜索功能
- [ ] 数据库集成
- [ ] 记忆系统持久化
