# AI 工具规则文件规范

## 核心作用
为 AI 工具（Claude Code / Cursor 等）提供统一的技术栈约束和编码规范，确保团队使用 AI 生成代码的一致性和质量。

---

## 1. 项目核心技术栈

### 前端框架（必选其一）
| 框架 | 推荐版本 | 适用场景 |
|------|----------|----------|
| React | 18.2.0+ | 中大型项目、需要复杂状态管理 |
| Vue | 3.4.0+ | 快速开发、渐进式项目 |

### 构建工具（必选其一）
| 工具 | 推荐版本 | 特点 |
|------|----------|------|
| Vite | 5.0.0+ | 开发体验好、构建速度快 |
| Webpack | 5.89.0+ | 生态成熟、配置灵活 |

### TypeScript（必选）
- **要求**：TypeScript 5.0+
- **推荐版本**：5.3.0+
- **配置建议**：开启 `strict: true` 严格模式

### UI 组件库（按项目选择）
| 组件库 | 推荐版本 | 适用框架 |
|--------|----------|----------|
| antd | 5.12.0+ | React |
| Mantine | 7.2.0+ | React |
| Element Plus | 2.4.0+ | Vue3 |
| Arco Design | 2.50.0+ | React/Vue |

### 状态管理（按需选择）
| 方案 | 推荐版本 | 适用框架 |
|------|----------|----------|
| Zustand | 4.4.0+ | React |
| Jotai | 2.5.0+ | React |
| Pinia | 2.1.0+ | Vue3 |
| Redux Toolkit | 2.0.0+ | React |

### 其他核心依赖
| 类别 | 库 | 推荐版本 |
|------|-----|----------|
| HTTP 请求 | axios | 1.6.0+ |
| 路由 | react-router-dom / vue-router | 6.x / 4.x |
| 工具库 | lodash | 4.17.0+ |
| 日期处理 | dayjs | 1.11.0+ |
| CSS 预处理器 | sass | 1.69.0+ |

> **注意**：以上为推荐版本，实际项目需根据项目需求和技术债务情况选择。技术栈一旦确定，需同步更新本文件，确保 AI 生成代码与项目技术栈一致。

---

## 2. 编码强制规范

### 2.1 模块化
- **强制使用**：ESModule（import/export）
- **禁止使用**：CommonJS（require）

### 2.2 命名规范
| 类型 | 规范 | 示例 |
|------|------|------|
| 组件 | 大驼峰（PascalCase） | `UserProfile.tsx`、`DataTable.vue` |
| 函数/变量 | 小驼峰（camelCase） | `getUserData()`、`userName` |
| 常量 | 全大写下划线分隔（SCREAMING_SNAKE_CASE） | `MAX_RETRY_COUNT`、`API_BASE_URL` |
| 类型/接口 | 大驼峰（PascalCase） | `UserType`、`ApiResponse` |

### 2.3 TypeScript 要求
- **所有函数**必须添加入参/返回值类型注解
- **无返回值函数**标注 `void`
- **禁止使用** `any` 类型
- **组件必须**做 Props 类型校验

**示例**
```typescript
// ✅ 正确
function getUserById(id: string): Promise<UserType> {
  return fetch(`/api/users/${id}`).then(res => res.json());
}

// ❌ 错误
function getUserById(id: any) {
  return fetch(`/api/users/${id}`).then(res => res.json());
}
```

### 2.4 注释要求
- **核心逻辑**必须添加中文注释
- **禁止添加**无意义注释（如"创建变量a"、"定义函数f"）
- **复杂算法**需添加步骤说明

**示例**
```typescript
// ✅ 正确：核心逻辑注释
// 使用防抖优化性能，避免用户频繁输入导致过多请求
const debouncedSearch = debounce((keyword: string) => {
  searchUsers(keyword);
}, 300);

// ❌ 错误：无意义注释
const a = 1; // 创建变量a
```

### 2.5 其他规范
- **禁止使用** `var`，优先使用 `const`，变量需修改时使用 `let`
- **优先使用**箭头函数，保持 `this` 指向一致性
- **组件必须**做 Props 校验和默认值处理

---

## 3. 项目目录约定

### 基础目录结构
```
src/
├── components/          # 公共组件（可复用组件）
│   ├── common/          # 通用组件（Button、Input、Modal等）
│   └── business/        # 业务组件（特定业务场景）
├── views/               # 页面组件（路由对应页面）
│   ├── Home/
│   │   ├── Home.tsx
│   │   └── Home.less
│   └── User/
├── api/                 # 接口请求层
│   ├── user.api.ts
│   └── product.api.ts
├── utils/               # 工具函数
│   ├── format/          # 格式化工具
│   ├── validate/        # 校验工具
│   └── common/          # 通用工具
├── types/               # TypeScript 类型定义
│   ├── user.types.ts
│   └── api.types.ts
├── stores/              # 状态管理（Zustand/Pinia/Redux）
├── hooks/               # 自定义 Hooks
├── constants/           # 常量定义
├── styles/              # 全局样式
│   ├── variables.less   # 样式变量
│   └── global.less      # 全局样式
└── assets/              # 静态资源
    ├── images/
    └── fonts/
```

### 目录命名规范
| 类型 | 规范 | 示例 |
|------|------|------|
| 组件目录 | 大驼峰 | `UserProfile/` |
| 工具文件 | 小驼峰 | `formatDate.ts` |
| 类型文件 | 小写+类型后缀 | `user.types.ts` |
| 接口文件 | 小写+api后缀 | `user.api.ts` |

### 样式规范
- **优先使用**：模块化样式（CSS Modules / Styled Components）
- **次选方案**：CSS-in-JS 方案（如 emotion、styled-components）
- **按需使用**：内联样式配合 style 属性（仅用于简单样式）
- **全局样式**：仅用于全局 CSS 变量和基础样式重置

---

## 4. AI 编程专属约束

### 4.1 禁止修改配置文件
以下配置文件**禁止 AI 直接修改**，如需变更必须人工操作：
- `package.json`（依赖安装、脚本配置）
- `tsconfig.json`（TypeScript 编译配置）
- `.eslintrc.js` / `.eslintrc.json`（代码规范配置）
- `.prettierrc` / `.prettierrc.json`（代码格式化配置）
- `vite.config.ts` / `webpack.config.js`（构建配置）
- `.env` / `.env.local`（环境变量配置）

### 4.2 依赖使用限制
- **禁止新增**未在「技术栈」中列出的第三方依赖
- 如需新增依赖，必须**先人工确认**再安装
- AI 提醒人工的标准格式：
  ```
  ⚠️ 检测到需要新增依赖：[依赖名称]
  用途：[功能描述]
  推荐版本：[版本号]
  是否确认安装？（请人工确认后手动添加到 package.json）
  ```

### 4.3 开发范围约束
- 生成代码时**仅聚焦当前子任务**
- **禁止触碰**其他模块的已完成代码
- 如需引用其他模块，使用已有接口，不修改内部实现
- 跨模块调用需遵循已有接口契约，禁止自行扩展接口参数

### 4.4 类型安全强制要求
- 代码生成后需**自动补充必要的 TS 类型**
- 确保无红色类型报错
- 所有函数参数和返回值必须有类型标注
- **禁止使用** `any`、`unknown` 以外的隐式类型
- 组件 Props 必须显式定义类型

### 4.5 代码质量要求
- 所有函数必须添加中文注释
- 复杂业务逻辑需添加步骤说明注释
- 组件文件需包含简要功能说明
- 禁止生成冗余代码（如未使用的导入、未使用的变量）

### 4.6 文件创建规范
- 创建新文件前需确认目录结构符合约定
- 组件文件需包含对应的类型定义文件（如 `*.types.ts`）
- 入口文件需统一导出（如 `index.ts`）
- 文件命名遵循目录命名规范

---

## 5. 规则文件使用流程

### 阶段 1：项目初始化
1. 创建本文件（`ai工具规则文件规范.md`）
2. 根据项目实际技术栈填充「1.项目核心技术栈」
3. 将本文件路径提供给 AI，作为编码约束依据

### 阶段 2：开发执行
1. AI 生成代码前，会优先读取本文件
2. 严格按照技术栈和编码规范生成代码
3. 生成后自动执行 `npm run vibe:check` 校验

### 阶段 3：规则更新
- 技术栈变更时，第一时间更新本文件
- 规范调整时，同步更新对应章节
- 团队讨论后统一更新，避免个人随意修改

---

## 6. AI 工具配置建议

### Claude Code / Cursor 配置
在项目根目录创建 `.clauderules` 或 `.cursorrules` 文件：

```
## 技术栈
- 框架：React 18
- 构建工具：Vite 5
- 类型：TypeScript 5.3
- UI 库：antd 5

## 编码规范
- 严格遵循 ./vibe-coding/01-前期准备/ai工具规则文件规范.md
- 生成代码后执行 npm run vibe:check
- 禁止修改根目录配置文件
- 所有函数必须标注类型
```

---

## 7. 常见问题

### Q1：AI 提示需要新增依赖，如何处理？
**A**：先人工评估必要性，确认后手动在 package.json 中添加版本号，然后运行 `npm install`。禁止让 AI 直接运行 `npm install xxx`。

### Q2：AI 生成的代码类型报错怎么办？
**A**：让 AI 补充类型定义，确保无 `any` 类型。如问题复杂，可要求 AI 先输出类型定义文件，再完善组件代码。

### Q3：如何确保团队使用统一规范？
**A**：将本文件纳入 Git 管理，团队成员共享。在 `.gitignore` 中排除个人 AI 工具配置，但保留共享规则文件。

### Q4：AI 生成代码后需要格式化吗？
**A**：是的，必须执行 `npm run vibe:check` 进行基础校验，包括 ESLint 检查和 Prettier 格式化。

### Q5：AI 不理解项目技术栈怎么办？
**A**：提供完整的技术栈说明，包括框架版本、构建工具、UI 组件库等。必要时可直接提供 `package.json` 内容让 AI 参考。

### Q6：AI 生成代码超出当前任务范围怎么办？
**A**：人工审核时发现此类问题，应立即指出并要求 AI 回退相关代码。只保留当前任务范围内的代码。