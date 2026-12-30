# 协作与入库规则（CONTRIBUTING）

> 目标：多人同时改一个仓库时，**不让任何人的改动被覆盖、被冲掉**。
> 做法很简单：**main 只放稳定版本，所有改动走分支 + PR，先拉后改、小步提交。**

## 三条底线（记住这三条就不会出大事）

1. **不直接推 `main`**：每次改动都开自己的分支，提 PR 合并。
2. **改之前先同步**：`git pull origin main`，别在旧代码上改完再硬推。
3. **不 force push、不用网页整包上传**：禁止 `git push --force`；不要用网页 "Add files via upload" 传整个文件夹或 zip——那是覆盖别人改动的头号原因。

---

## 标准流程（每次改东西都照这个来）

```bash
# 1. 先同步最新 main
git checkout main
git pull origin main

# 2. 开一个自己的分支（按主题命名，别用 main）
git checkout -b feature/yang-add-chapter3

# 3. 改文件…… 改完后提交（提交信息见下方规范）
git add <改动的文件>
git commit -m "feat: 新增第三章内容"

# 4. 推自己的分支（不是 main）
git push origin feature/yang-add-chapter3

# 5. 在 GitHub 上点 “Compare & pull request” 提 PR
#    → 写清改了什么 → 等至少 1 人 review → 合并（Squash merge）
# 6. 合并后，本地切回 main 拉一次最新
git checkout main && git pull origin main
```

## 分支命名

| 类型 | 命名 | 例子 |
|---|---|---|
| 新内容/新功能 | `feature/<你的名字>/<主题>` | `feature/yang/chapter3` |
| 修 bug | `fix/<主题>` | `fix/table-layout` |
| 文档 | `docs/<主题>` | `docs/update-contributing` |

## 提交信息（commit message）

格式：`类型: 一句话说明`

- 类型：`feat`（新增）、`fix`（修正）、`docs`（文档）、`style`（样式/排版）、`refactor`（重构）
- 例子：`feat: 新增 AI 洞察第三章`、`fix: 修正表格错位`、`docs: 补充使用说明`
- 一次提交只做一件事，别把 10 个文件的修改塞进一个 "update" 提交

## PR 合并前检查清单

- [ ] 已 `git pull origin main` 同步过最新代码
- [ ] 只改了这次要改的文件，没有顺手改无关文件
- [ ] 没有提交 `.env`、密钥、密码、账号 cookie
- [ ] 没有提交 `.venv/`、`__pycache__/`、`.DS_Store`、`node_modules/` 这类垃圾
- [ ] 在本地打开检查过效果
- [ ] PR 描述里写了：改了什么、影响了哪些文件

## 防止重复覆盖的硬性约定

1. **同一个人在改同一个文件前，先在群里说一声**（比如“我在改报告第三章”），避免两人同时动同一段。
2. **一次 PR 只做一件事**，改动越小越好合并；大改拆成多个 PR。
3. **改之前永远先 pull**；本地落后远端时不要 push，Git 会拦你，别用 force 绕过。
4. **冲突在本地解决**：见下方“冲突了怎么办”，解决完再推，不要强推。
5. **不要用网页上传覆盖文件**：网页端 "Add files via upload" 同名文件会直接覆盖，且不产生分支记录。
6. **敏感信息不入库**：`.env`、密钥、token、内部账号一律不进仓库（公开仓库谁都能看）。

## 冲突了怎么办

```bash
# 在你自己分支上，把最新 main 合进来
git fetch origin
git rebase origin/main
# 有冲突时：打开冲突文件 → 改到正确 → git add <文件> → git rebase --continue
# rebase 完成后推分支（你自己的分支可以 safe force，但 main 绝对不行）
git push origin feature/xxx --force-with-lease
```

如果改的是同一段内容、拿不准该保留谁的版本：**在群里问一下**，不要凭感觉直接覆盖。

## 建议仓库 owner 开启的保护（一次性设置）

> 只有仓库 owner（`SevenLee716`）能改，在仓库页面操作：

**Settings → Branches → Add branch protection rule**，分支名填 `main`：

- [x] Require a pull request before merging
  - [x] Require approvals：1（如果团队 ≥ 2 人；单人作业时可以不勾）
- [x] Do not allow force pushes
- [x] Require linear history（可选）
- [ ] 不要勾 “Lock branch”（会变成只读）

设置完后，**任何人都不能直接往 main 推**，只能通过 PR 合并——这一步是把上面的规则从“自觉”变成“强制”。

## 附：新成员加入步骤

1. 接受仓库 owner 发来的 collaborator 邀请（7 天内有效）
2. 克隆仓库：`git clone https://github.com/SevenLee716/semir-ai-report.git`
3. 配置 git 身份：`git config user.name 你的GitHub用户名`、`git config user.email 你的邮箱`
4. 按上面的“标准流程”开始改
