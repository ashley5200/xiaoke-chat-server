# 小克聊天服务端

## 安装依赖

```bash
cd "C:\Users\MECHREVO\Desktop\小克聊天-服务端"
npm install
```

## 启动服务器

```bash
npm start
```

## 开发模式（自动重启）

```bash
npm run dev
```

## 访问地址

- 本地: http://localhost:3000
- 手机同网络: http://192.168.119.6:3000

## 下一步

1. 把前端 HTML 文件放到 `public/` 文件夹
2. 修改前端代码，调用 `/api/chat` 而不是直接调 OpenAI API
3. 后续可以扩展：
   - 接入 MCP 工具
   - 添加文件上传处理
   - 添加数据库存储
   - 添加用户认证
