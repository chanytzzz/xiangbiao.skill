# 快速上传到GitHub

## 🚀 三步上传

### 1️⃣ 在GitHub创建仓库

访问: https://github.com/new

填写:
- **Repository name:** `xiangbiao-skill`
- **Description:** `项飙.skill — 在焦虑时代重建"附近"的认知框架`
- **Public** ✅
- **不要** 勾选 "Initialize this repository with a README" ❌

点击 "Create repository"

---

### 2️⃣ 关联并推送

复制GitHub上显示的命令,或者运行:

```bash
cd ~/Desktop/xiangbiao-skill

# 关联远程仓库 (替换YOUR_USERNAME为你的GitHub用户名)
git remote add origin https://github.com/YOUR_USERNAME/xiangbiao-skill.git

# 推送
git push -u origin main
```

---

### 3️⃣ 完成!

访问你的仓库: `https://github.com/YOUR_USERNAME/xiangbiao-skill`

---

## 📦 项目已包含

✅ 已初始化Git仓库  
✅ 已创建首次提交  
✅ 14个文件,2,965行代码  
✅ 完整的README、SKILL、DEMO  
✅ 6个调研资料文件  
✅ 10+个对话示例  
✅ LICENSE和贡献指南  

---

## 🎯 推送后可做的事

### 立即可做:
1. **添加Topics** - 在仓库页面添加关键词标签
2. **创建Release** - 标记v1.0.0版本
3. **分享链接** - 在社交媒体、技术社区分享

### 后续可做:
4. **设置GitHub Pages** - 展示skill文档
5. **发布到npm** - 让用户可以 `npx skills add`
6. **添加CI/CD** - 自动测试和部署

---

## 📋 推送清单

推送前确认:
- [ ] 已在GitHub创建仓库
- [ ] 已复制仓库URL
- [ ] 已替换命令中的YOUR_USERNAME
- [ ] 网络连接正常

推送后确认:
- [ ] 在GitHub上看到所有文件
- [ ] README正确显示
- [ ] 没有敏感信息泄露

---

## 🆘 遇到问题?

**问题1: push被拒绝**
```bash
# 解决方案: 先pull再push
git pull origin main --rebase
git push -u origin main
```

**问题2: 需要登录**
```bash
# 使用Personal Access Token
# 1. 在GitHub Settings > Developer settings > Personal access tokens
# 2. 创建新token,勾选repo权限
# 3. 使用token代替密码
```

**问题3: 文件太大**
```bash
# 检查大文件
find . -type f -size +10M

# 如果有PDF等大文件,考虑使用Git LFS
git lfs install
git lfs track "*.pdf"
```

---

## ✨ 成功后的下一步

1. **在README中更新GitHub链接**
2. **添加GitHub徽章** (Stars, License等)
3. **写一篇博客介绍这个项目**
4. **在Claude Code社区分享**

---

**准备好了吗? 开始推送吧!** 🎉
