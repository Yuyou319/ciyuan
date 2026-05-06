# CodeBuddy Project

这是一个使用 CodeBuddy IDE 管理的项目。

## Git 工作流程

### 日常开发
```bash
# 1. 查看修改状态
git status

# 2. 添加文件到暂存区
git add .              # 添加所有修改
git add filename       # 添加单个文件

# 3. 创建提交
git commit -m "描述信息"

# 4. 推送到 GitHub
git push origin main
```

### 版本回滚方法

**方法1：查看提交历史**
```bash
git log --oneline
```

**方法2：回滚到指定版本**
```bash
# 查看某个提交的内容
git show <commit-hash>

# 回滚到某个提交（保留修改）
git reset --soft <commit-hash>

# 回滚到某个提交（丢弃修改）
git reset --hard <commit-hash>
```

**方法3：从 GitHub 恢复**
```bash
# 克隆仓库到新位置
git clone https://github.com/你的用户名/仓库名.git

# 或者强制拉取覆盖本地
git fetch origin
git reset --hard origin/main
```

## 文件说明

- `.codebuddy/` - CodeBuddy 配置目录
- `.git/` - Git 仓库数据
