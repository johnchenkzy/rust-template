# Git 提交规范（Commit Convention）

本项目遵循 **Conventional Commits** 规范，用于统一提交历史、方便排查问题以及自动生成 `CHANGELOG`。

## 1. 提交格式

每次提交信息由 **Header（必填）**、**Body（可选）** 和 **Footer（可选）** 组成：

    <type>(<scope>): <subject>

    <body>

    <footer>

### 提交示例

    feat(auth): 支持 JWT 刷新令牌机制

    新增 refresh token 接口与过期自动续期拦截器，避免会话频繁中断。

    Closes #128

---

## 2. 常用 `type`（开头类型）

提交信息必须以以下标准类型之一开头：

| `type` | 说明 | 示例 |
| :--- | :--- | :--- |
| `feat` | 新增功能 | `feat(user): 添加手机号登录` |
| `fix` | 修复 Bug | `fix(order): 修复支付超时状态未更新` |
| `docs` | 仅文档变更（README、注释、接口文档等） | `docs(api): 补充分页查询参数说明` |
| `style` | 不影响代码逻辑的格式调整（空格、缩进、分号、格式化） | `style: 统一代码缩进为 2 个空格` |
| `refactor` | 代码重构（既不是新功能，也不是修 Bug） | `refactor(payment): 抽离网关签名策略` |
| `perf` | 性能优化 | `perf(query): 为订单表增加复合索引` |
| `test` | 添加或修改单元测试 / 集成测试 | `test(cart): 补充购物车数量边界用例` |
| `build` | 影响构建系统或外部依赖的变更（Maven/Gradle、npm/pnpm、Docker 等） | `build(deps): 升级 axios 至 1.7.x` |
| `ci` | 修改 CI/CD 配置或脚本（GitHub Actions、GitLab CI 等） | `ci: 增加 PR 自动运行单元测试步骤` |
| `chore` | 其他不修改 `src` 或测试文件的杂项变更 | `chore: 更新 .gitignore 忽略本地配置` |
| `revert` | 回滚之前的某次提交 | `revert: 回滚 feat(user): 添加手机号登录` |

---

## 3. `scope` 与 `subject` 编写规则

* **`scope`（影响范围，可选）**：说明本次修改涉及的模块、组件或领域，建议使用小写英文或短横线命名，如 `(auth)`、`(api)`、`(ui)`、`(core)`。若修改跨多个模块，可省略或写 `(all)`。
* **`subject`（简短描述，必填）**：
  * 使用祈使句或简明动宾短语，直接说明“做了什么”。
  * 控制在 **50 个字符** 以内，保持简洁清晰。
  * 结尾**不要**加句号（`.` 或 `。`）。
  * 避免模糊表述，如 `修改bug`、`更新代码`、`misc`、`test123`。

---

## 4. 破坏性变更（Breaking Change）

如果本次提交包含不向后兼容的接口或行为变更：

1. 在 `type` 或 `type(scope)` 后加上 `!`，例如：`feat!: 调整登录接口返回结构` 或 `refactor(api)!: 移除旧版分页字段`。
2. 在 `<footer>` 中以 `BREAKING CHANGE:` 开头说明影响范围与迁移方式：

    feat(api)!: 变更用户查询接口返回格式

    BREAKING CHANGE: `data.list` 字段更名为 `data.items`，调用方需同步更新字段映射。

---

## 5. 常见反例与修正

* ❌ `改了个bug` → ✅ `fix(login): 修复验证码过期后仍可提交的问题`
* ❌ `update readme.` → ✅ `docs: 补充本地启动与环境变量说明`
* ❌ `feat: 增加导出功能，顺便改了表头样式` → ✅ 拆分为 `feat(export): 支持导出 CSV 报表` 与 `style(table): 调整表头对齐方式`
