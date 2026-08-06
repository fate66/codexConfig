# TypeScript 项目开发规则

本文件适合放入 TypeScript 项目或子目录并命名为 `AGENTS.md`，用于补充 Codex 全局规则。项目已有更具体的规范时，优先遵循项目现状。

## 类型定义

- 优先使用 `interface` 定义对象类型，使用 `type` 定义联合类型或类型别名。
- 类和接口使用 PascalCase（如 `UserInfo`、`ApiResponse`）。
- 避免使用 `any`；确需使用时，必须添加注释说明理由。
- 公共 API、导出函数和复杂函数必须显式标注参数类型与返回值类型。
- 为 `ref`、`reactive` 等响应式数据提供明确类型。
- 使用泛型时提供清晰的类型参数。
- 枚举值使用 PascalCase 命名。
- 类型断言使用 `as` 关键字，避免使用尖括号语法。
- 在 `<script>` 中，`interface` 和 `type` 声明统一放在 `import` 区域下方、业务代码上方。
