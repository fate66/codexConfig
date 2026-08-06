# Vue 项目开发规则

本文件适合放入 Vue 3 项目或子目录并命名为 `AGENTS.md`，用于补充 Codex 全局规则。项目已有更具体的规范时，优先遵循项目现状。

## Vue 与组件开发

- 使用 Composition API。
- Vue 单文件组件内部顺序统一为 template -> script -> style。
- `v-model` 双向绑定组件优先使用 `defineModel`。
- props 使用 `withDefaults` + `defineProps`，并提供明确的类型定义。
- emits 使用 `defineEmits`，并提供明确的事件类型定义。
- props 和 emits 在定义及模板中均使用 camelCase。
- 组件命名使用 PascalCase（如 `CgInput`），组件文件名与组件名称保持一致（如 `CgInput.vue`）。
- 组件遵循单一职责、可复用和可维护原则。
- 可复用组件放在 `components` 目录，相关组件可放在同一子目录。
- 复用逻辑优先放在 `composables` 目录。
- 父子组件使用 props + emits 通信；非父子组件使用 provide/inject 或状态管理。
- 避免在模板中编写复杂计算。
