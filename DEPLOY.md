# 🚀 部署到GitHub Pages 完整指南

## 📦 文件已准备完毕
以下文件已经创建好：
- ✅ index.html (主页面)
- ✅ manifest.json (PWA配置)
- ✅ README.md (说明文档)
- ✅ .gitignore (Git忽略配置)

## 🔧 推送步骤

### 方法1：命令行推送（推荐）

```bash
# 1. 进入项目目录
cd /home/claude/useout

# 2. 配置Git（首次使用需要）
git config user.email "你的邮箱@example.com"
git config user.name "你的名字"

# 3. 提交所有文件
git commit -m "🎉 Initial commit: 小样消灭战 v1.0"

# 4. 关联远程仓库
git remote add origin https://github.com/xminami/useout.git

# 5. 推送到GitHub
git branch -M main
git push -u origin main
```

### 方法2：GitHub网页上传（简单）

1. 访问 https://github.com/xminami/useout
2. 点击"uploading an existing file"
3. 将以下文件拖拽上传：
   - index.html
   - manifest.json
   - README.md
   - .gitignore

## 🌐 启用GitHub Pages

推送成功后：

1. 进入仓库设置：https://github.com/xminami/useout/settings/pages
2. Source选择：Deploy from a branch
3. Branch选择：main
4. Folder选择：/ (root)
5. 点击Save

⏱️ 等待1-2分钟，访问：
**https://xminami.github.io/useout/**

## 📱 添加到iPhone主屏幕

1. 用Safari打开：https://xminami.github.io/useout/
2. 点击底部分享按钮 📤
3. 向下滚动，选择"添加到主屏幕"
4. 点击"添加"

现在你有一个原生App般的体验！🎉

## 🔄 以后更新文件

```bash
cd /home/claude/useout
git add .
git commit -m "更新说明"
git push
```

## ⚠️ 常见问题

**Q: 推送时要求输入用户名密码？**
A: GitHub已不支持密码登录，需要使用Personal Access Token：
   1. 访问：https://github.com/settings/tokens
   2. 生成新Token（勾选repo权限）
   3. 用Token替代密码

**Q: GitHub Pages没有生效？**
A: 检查Settings → Pages是否正确配置为main分支

**Q: 数据会丢失吗？**
A: 不会！数据存在浏览器localStorage中，定期导出备份更安全
