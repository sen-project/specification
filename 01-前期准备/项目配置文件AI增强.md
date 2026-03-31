# 项目配置文件 AI 增强指南

## 核心作用
让项目原有配置文件适配 AI 开发，AI 能快速识别配置逻辑，无需反复解读全量配置。仅在原有文件基础上新增内容，不修改原有配置。

---

## 各文件 AI 增强要求

### 1. package.json

**新增 `aiConfig` 自定义字段**

```json
{
  "aiConfig": {
    "coreScriptDesc": {
      "vibe:lint": "ESLint+TS编译校验，AI生成代码后必须先执行",
      "vibe:format": "Prettier格式化，校验不通过时执行此命令修复",
      "dev": "开发环境启动，AI可自行运行调试代码"
    },
    "depRule": "第三方依赖仅允许更新patch版本（如1.6.0→1.6.1），大版本更新需人工确认",
    "buildErrorHandle": "npm run build失败时，优先检查TS类型错误和ESLint错误"
  }
}
```

**字段说明**
| 字段 | 说明 |
|------|------|
| `coreScriptDesc` | 核心脚本描述，帮助 AI 理解每个脚本的用途 |
| `depRule` | 依赖更新规则，防止 AI 随意升级依赖版本 |
| `buildErrorHandle` | 构建错误处理指引，提升 AI 排查效率 |

---

### 2. tsconfig.json

**关键配置项添加单行注释说明**

```json
{
  "compilerOptions": {
    "baseUrl": "./src", // 基础路径，AI导入模块需基于此，禁止使用../../多层相对路径
    "paths": { "@/*": ["*"] }, // 别名配置，AI需使用@/components/xxx导入，禁止直接写src/xxx
    "strict": true, // 严格模式，AI必须编写符合TS严格类型规范的代码
    "noEmit": true // 仅做类型检查，不生成输出文件
  }
}
```

**注释规范**
- 仅对关键配置项添加注释
- 注释需明确告知 AI 的使用约束（禁止/必须）
- 示例格式：`// 配置说明，AI行为约束`

---

### 3. .eslintrc.js

**新增 `ai-rules` 规则组**

```javascript
module.exports = {
  rules: {
    // 原有规则保留
    
    // AI专属强制规则
    "no-var": "error", // 禁止使用var，必须使用const/let
    "@typescript-eslint/no-unused-vars": "error", // 禁止未使用的变量
    "@typescript-eslint/explicit-function-return-type": "error", // 函数必须声明返回值类型
    "@typescript-eslint/no-explicit-any": "error", // 禁止使用any类型
    "prefer-const": "error" // 优先使用const声明
  }
}
```

**规则设计原则**
- 强制最佳实践，减少 AI 生成低质量代码
- 类型安全优先，严格限制 any 使用
- 变量声明规范，避免 var 带来的作用域问题

---

### 4. .prettierrc

**首行添加 AI 使用说明**

```javascript
// 项目统一格式化规则，AI生成代码后必须执行prettier --write 文件名
module.exports = {
  semi: true,
  singleQuote: true,
  trailingComma: 'es5',
  printWidth: 100
}
```

---

### 5. .gitignore

**补充 AI 工具缓存项**

```
# AI工具缓存
.claude-cache
.cursor-state
ai-temp/

# AI生成的临时文件
*.ai.tmp
```

---

## AI 使用配置文件的强制规则

1. **禁止修改**根目录配置文件（package.json/tsconfig.json/.eslintrc.js）
2. **禁止新增**未在 `aiConfig.depRule` 中允许的依赖
3. 代码生成后**必须执行** `npm run vibe:check` 进行基础校验
4. 导入模块**必须使用**配置的别名（如 `@/`），禁止多层相对路径

---

## 配置文件检查清单

在项目 AI 开发前，人工需确认：

- [ ] package.json 已添加 `aiConfig` 字段
- [ ] tsconfig.json 关键配置项已添加注释
- [ ] .eslintrc.js 已添加 `ai-rules` 规则组
- [ ] .prettierrc 首行已添加 AI 使用说明
- [ ] .gitignore 已补充 AI 工具缓存项