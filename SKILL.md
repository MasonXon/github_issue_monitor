# GitHub Issue 清理助手

清理 GitHub Issue 中指定用户的 AI 模板评论。

## 任务描述

根据对话历史，本 skill 用于清理 GitHub Issue 中的重复/模板评论，规则如下：

1. **目标状态**：Open 状态的 Issue（已关闭的 Issue 也需要清理 AI 评论）
2. **目标用户**：MasonXon（需删除该用户的重复评论）
3. **删除内容**：包含模板内容的评论：
   ```
   "感谢您的回复！如果您遇到了安装或部署方面的问题..."
   ```
4. **保留内容**：其他用户的评论不要动
5. **回复原则**：回复内容要结合实际场景，不能直接堆砌文档；如果无法解决问题，不要盲目回复

## 使用方法

### 前置准备

1. 配置 GitHub Token：
   ```bash
   export GITHUB_TOKEN="ghp_xxx"  # 通过 csghub-cli credentials resolve github 获取
   export GITHUB_USERNAME="your_username"
   ```

2. 安装依赖：
   ```bash
   pip install requests PyGithub
   ```

### 执行清理

```bash
cd /root/workspace/github-issue-cleaner
python clean_issues.py --repo owner/repo --user MasonXon --dry-run
```

参数说明：
- `--repo`: 仓库路径 (owner/repo)
- `--user`: 要清理评论的目标用户名
- `--template`: 要删除的模板内容（可选，默认使用内置模板）
- `--dry-run`: 预览模式，不实际删除

### 示例

```bash
# 预览要删除的评论
python clean_issues.py --repo OpenCSGs/csghub --user MasonXon --dry-run

# 实际执行清理
python clean_issues.py --repo OpenCSGs/csghub --user MasonXon
```

## 注意事项

- 建议先用 `--dry-run` 预览，确认无误后再执行删除
- 删除操作不可逆，请谨慎操作
- 确保 GitHub Token 有足够的权限（需要 repo 级别的访问权限）
