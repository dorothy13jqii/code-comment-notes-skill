# Code Comment Notes Skill

这个 Skill 用于为团队项目沉淀两类开发知识：一类是写在代码附近的关键代码注释，用来说明关键业务逻辑、Bug 原因、触发条件和解决方案；另一类是写入 `CODE_COMMENTS.md` 的公共说明，用来记录公共组件、公共函数、公共变量和公共配置的代码位置、用途、使用约定和维护注意事项。

它不绑定具体业务项目，也不要求只能在某一个 AI 编程平台中使用。推荐将本 Skill 用于各业务项目，让团队成员共享同一套注释与公共说明规范。

## 主要能力

### 关键代码注释

- 为关键业务规则、数据转换、异步流程、权限或显隐逻辑、边界条件、兼容处理和风险假设补充中文注释。
- 在 Bug 修复点附近说明问题原因、触发条件和解决方案，帮助后续维护者理解修复意图。

### 公共资源说明沉淀

- 判断新增或修改的组件、函数、变量、配置是否具有公共复用价值。
- 将公共内容的代码位置、用途、使用约定、注意事项和示例合并沉淀到项目根目录 `CODE_COMMENTS.md`。
- 默认不回填历史公共代码，除非开发者明确要求盘点已有公共能力。
- 禁止默认覆盖已有 `CODE_COMMENTS.md`，已有文档应读取后合并更新。

## 安装

安装到当前环境：

```powershell
npx skills add dorothy13jqii/code-comment-notes-skill
```

安装到全局环境：

```powershell
npx skills add dorothy13jqii/code-comment-notes-skill -g
```

也可以直接通过 Git 下载本仓库：

```powershell
git clone https://github.com/dorothy13jqii/code-comment-notes-skill.git
```

## 在业务项目中使用

显式提示示例：

```text
使用 $code-comment-notes-skill 开发这个需求，如果涉及公共组件、函数、变量或配置，请读取并合并更新 CODE_COMMENTS.md，不要覆盖已有内容。
```

如果业务项目还没有 `CODE_COMMENTS.md`，可以使用本仓库的 `CODE_COMMENTS.md` 作为初始模板。

如果业务项目已有 `CODE_COMMENTS.md`，不要直接覆盖；应由 AI 编程助手按照 `SKILL.md` 的规则读取现有内容，并将新增或修改的公共说明合并到合适分类或既有条目中。

## 文件说明

- `SKILL.md`：Skill 主入口，定义触发场景、关键注释规则和 `CODE_COMMENTS.md` 合并规则。
- `CODE_COMMENTS.md`：公共代码说明模板，可作为业务项目初始文档。
