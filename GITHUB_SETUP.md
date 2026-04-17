# GitHub上传指南

**项目:** 项飙.skill  
**目标:** 上传到GitHub并发布

---

## 📋 准备工作清单

### 1. 确认文件完整性

```bash
cd ~/Desktop/xiangbiao-skill

# 查看所有文件
find . -type f | grep -v ".git" | sort
```

**应该包含:**
- [x] README.md
- [x] SKILL.md
- [x] LICENSE
- [x] DEMO.md
- [x] CONTRIBUTING.md
- [x] .gitignore
- [x] references/research/ (6个文件)
- [x] examples/ (1个文件)

### 2. 检查敏感信息

- [ ] 确认没有个人邮箱、电话等隐私信息
- [ ] 确认没有API密钥或密码
- [ ] 确认所有路径使用相对路径(不是~/Desktop/...)

---

## 🚀 上传步骤

### Step 1: 初始化Git仓库

```bash
cd ~/Desktop/xiangbiao-skill

# 初始化Git
git init

# 添加所有文件
git add .

# 查看状态
git status
```

### Step 2: 首次提交

```bash
# 提交
git commit -m "feat: 初始化项飙skill项目

- 完整的README和SKILL.md
- 6个research资料文件
- 10个对话示例
- 表达风格DNA分析
- MIT License"
```

### Step 3: 在GitHub创建仓库

1. 打开 https://github.com/new
2. 填写信息:
   - **Repository name:** `xiangbiao-skill`
   - **Description:** `项飙.skill — 在焦虑时代重建"附近"的认知框架`
   - **Public** (选择公开)
   - ❌ 不要勾选 "Initialize this repository with a README"
3. 点击 "Create repository"

### Step 4: 关联远程仓库

```bash
# 替换YOUR_USERNAME为你的GitHub用户名
git remote add origin https://github.com/YOUR_USERNAME/xiangbiao-skill.git

# 确认远程仓库
git remote -v
```

### Step 5: 推送到GitHub

```bash
# 重命名主分支为main(如果需要)
git branch -M main

# 推送
git push -u origin main
```

---

## ✨ 发布到npm (可选)

如果想让用户可以通过 `npx skills add` 安装:

### Step 1: 创建package.json

```bash
cd ~/Desktop/xiangbiao-skill

# 创建package.json
cat > package.json << 'EOF'
{
  "name": "xiangbiao-skill",
  "version": "1.0.0",
  "description": "项飙.skill — 在焦虑时代重建附近的认知框架",
  "main": "SKILL.md",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/YOUR_USERNAME/xiangbiao-skill.git"
  },
  "keywords": [
    "claude-code",
    "skill",
    "项飙",
    "xiangbiao",
    "认知框架",
    "人生困惑",
    "焦虑"
  ],
  "author": "chenyt",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/YOUR_USERNAME/xiangbiao-skill/issues"
  },
  "homepage": "https://github.com/YOUR_USERNAME/xiangbiao-skill#readme"
}
EOF
```

### Step 2: 发布到npm

```bash
# 登录npm(需要先注册npm账号)
npm login

# 发布
npm publish
```

---

## 🎯 发布后的TODO

### 1. 添加GitHub Topics

在GitHub仓库页面:
1. 点击右上角的 "⚙️ Settings"
2. 滚动到 "Topics"
3. 添加: `claude-code`, `skill`, `项飙`, `人生困惑`, `焦虑`, `认知框架`

### 2. 创建Release

```bash
# 打标签
git tag -a v1.0.0 -m "First release: 项飙skill v1.0.0"

# 推送标签
git push origin v1.0.0
```

然后在GitHub上:
1. 点击 "Releases"
2. 点击 "Create a new release"
3. 选择 `v1.0.0` 标签
4. 填写Release notes

### 3. 更新README中的链接

```bash
# 编辑README.md,替换以下内容:
# [GitHub仓库地址] → https://github.com/YOUR_USERNAME/xiangbiao-skill
# [待补充] → 实际的链接

git add README.md
git commit -m "docs: 更新GitHub链接"
git push
```

---

## 📢 推广渠道

### 1. 社交媒体
- [ ] 在Twitter/X上发布
- [ ] 在即刻APP上分享
- [ ] 在豆瓣上发布

### 2. 技术社区
- [ ] V2EX上发帖
- [ ] 知乎写专栏文章
- [ ] 少数派投稿

### 3. 相关社区
- [ ] Claude Code Discord
- [ ] AI工具社区
- [ ] 张雪峰skill的评论区

---

## 📊 监控指标

发布后可以关注:
- ⭐ GitHub Stars
- 🍴 GitHub Forks
- 📥 npm下载量
- 💬 Issues和PR数量
- 📊 用户反馈

---

## 🔧 后续维护

### 定期更新
- 每月补充新的资料(访谈、文章)
- 根据用户反馈优化对话质量
- 修复bug和错误

### 版本号规则
- `1.0.0` - 首次发布
- `1.1.0` - 新增功能(新的对话场景)
- `1.0.1` - 修复bug(对话优化、错误修正)
- `2.0.0` - 重大更新(架构变化)

---

## 🙋 常见问题

**Q: 需要先在本地测试skill吗?**  
A: 建议先手动安装到 `~/.claude/skills/` 测试几次对话,确认没问题再上传。

**Q: 上传后可以修改吗?**  
A: 可以。正常的git工作流: 修改 → commit → push

**Q: 如何处理用户的Feature Request?**  
A: 在Issues中讨论,确认后创建新分支开发,测试通过后合并到main。

**Q: 版权问题怎么处理?**  
A: 本项目仅用于教育研究,引用内容标注出处。如有版权方联系,及时处理。

---

**准备好了吗?开始上传吧!** 🚀
