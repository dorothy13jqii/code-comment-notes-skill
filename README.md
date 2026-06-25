# Code Comment Notes Skill

这个 Skill 用于帮助开发者和 AI 编程助手在日常开发、Bug 修复、重构、公共能力抽取时补充有价值的代码注释，并将公共组件、公共函数、公共变量、公共配置的用途、使用约定和注意事项合并沉淀到项目根目录 `CODE_COMMENTS.md`。

它不绑定具体业务项目，也不要求只能在某一个 AI 编程平台中使用。推荐将本 Skill 下载后用于各业务项目，让团队成员共享同一套注释与公共说明规范。

## 主要能力

- 为关键业务规则、数据转换、异步流程、权限或显隐逻辑、边界条件、兼容处理和风险假设补充中文注释。
- 在 Bug 修复点附近说明问题原因、触发条件和解决方案，帮助后续维护者理解修复意图。
- 判断新增或修改的组件、函数、变量、配置是否具有公共复用价值。
- 将公共内容的用途、文件路径、使用约定、注意事项和示例合并沉淀到项目根目录 `CODE_COMMENTS.md`。
- 默认不回填历史公共代码，除非开发者明确要求盘点已有公共能力。
- 禁止默认覆盖已有 `CODE_COMMENTS.md`，已有文档应读取后合并更新。

## 下载方式

发布到 GitHub 后，可使用以下命令下载：

```powershell
npx skills add <github-owner>/code-comment-notes-skill
```

其中 `<github-owner>` 替换为实际 GitHub 账号或组织名。

也可以直接通过 Git 下载本仓库：

```powershell
git clone https://github.com/<github-owner>/code-comment-notes-skill.git
```

## 在业务项目中使用

显式提示示例：

```text
使用 $code-comment-notes-skill 开发这个需求，如果涉及公共组件、函数、变量或配置，请读取并合并更新 CODE_COMMENTS.md，不要覆盖已有内容。
```

如果业务项目还没有 `CODE_COMMENTS.md`，可以使用本仓库的 `CODE_COMMENTS.md` 作为初始模板。

如果业务项目已有 `CODE_COMMENTS.md`，不要直接覆盖；应由 AI 编程助手按照 `SKILL.md` 的规则读取现有内容，并将新增或修改的公共说明合并到合适分类或既有条目中。

## 发布到 GitHub

1. 在 GitHub 网页创建公开仓库：`code-comment-notes-skill`。
2. 在本地配置 remote。
3. 提交并推送本目录内容。
4. 通知团队使用 `npx skills add <github-owner>/code-comment-notes-skill` 或 `git clone` 下载。
