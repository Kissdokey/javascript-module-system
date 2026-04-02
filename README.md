# JavaScript 模块化体系（Module System）

> 所有模块相关概念都在回答同一个问题：**一段 JavaScript 代码，如何被拆分、被找到、被加载、被运行？**

```
  编写 ──→ 构建 ──→ 分发 ──→ 消费
  Write    Build    Publish   Consume
```

---

## 一、两大模块规范：CommonJS vs ES Modules

### CommonJS (CJS)

Node.js 最早采用的模块规范，**运行时**加载。

```javascript
// 导出
module.exports = { foo: 1 };
// 或
exports.foo = 1;

// 导入
const { foo } = require('./module');
```

特点：

- **同步加载**，适合服务端（文件在本地磁盘，读取快）
- **运行时**才知道导入了什么，无法做静态分析
- **值的拷贝**：导入的是导出值的副本，后续原模块修改不会影响已导入的值
- Node.js 默认使用这种规范

### ES Modules (ESM)

ECMAScript 官方标准，**编译时**静态分析。

```javascript
// 导出
export const foo = 1;
export default function bar() {}

// 导入
import { foo } from './module';
import bar from './module';
```

特点：

- **异步加载**，适合浏览器（网络请求需要异步）
- **编译时**就能确定依赖关系，支持 **Tree Shaking**（摇掉未使用代码）
- **值的引用（live binding）**：导入的是导出值的动态绑定，原模块修改会实时反映
- 现代浏览器和 Node.js（12.x+）都已原生支持

---

## 二、其他模块格式

| 格式     | 全称                                      | 使用场景                                           |
| -------- | ----------------------------------------- | -------------------------------------------------- |
| **CJS**  | CommonJS                                  | Node.js 服务端                                     |
| **ESM**  | ES Modules                                | 现代浏览器、现代 Node.js                           |
| **UMD**  | Universal Module Definition               | 兼容 CJS + AMD + 全局变量，通用但体积大            |
| **IIFE** | Immediately Invoked Function Expression   | 直接 `<script>` 标签引入，挂载到 `window`          |
| **AMD**  | Asynchronous Module Definition            | 早期浏览器异步加载（RequireJS），现已基本淘汰       |

打包工具（Vite/Rollup/Webpack）可以把源码打包成以上任意格式。

---

## 三、`package.json` 中的关键字段

### `"type"` 字段

告诉 **Node.js** 如何解释 `.js` 文件：

```json
{ "type": "module" }    // .js 文件按 ESM 解析
{ "type": "commonjs" }  // .js 文件按 CJS 解析（默认值）
```

如果不写 `"type"`，默认就是 `"commonjs"`。

**强制覆盖**：不管 `type` 怎么设，文件扩展名可以强制指定：

- `.mjs` → 永远按 ESM 解析
- `.cjs` → 永远按 CJS 解析
- `.js` → 取决于最近的 `package.json` 的 `type` 字段

### `"main"` 字段

包的**主入口**，最传统的字段：

```json
{ "main": "dist/index.cjs.js" }
```

当别人 `require('your-package')` 或 `import 'your-package'` 时，就找这个文件。主要用于 CJS 环境。

### `"module"` 字段

**非官方**但被打包工具（Webpack/Rollup/Vite）广泛识别的字段，指向 **ESM 格式**的入口：

```json
{
  "main": "dist/index.cjs.js",
  "module": "dist/index.esm.js"
}
```

打包工具看到 `module` 字段会优先使用它（因为 ESM 可以做 Tree Shaking）。

### `"exports"` 字段（条件导出）

Node.js 12.11+ 引入的**现代方式**，功能最强大，优先级最高（高于 `main` 和 `module`）：

```json
{
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "types": "./dist/index.d.ts"
    },
    "./utils": {
      "import": "./dist/utils.mjs",
      "require": "./dist/utils.cjs"
    }
  }
}
```

根据**消费者的使用方式**自动选择正确的格式：

- `import pkg from 'your-package'` → 走 `import` 条件 → ESM
- `const pkg = require('your-package')` → 走 `require` 条件 → CJS

---

## 四、模块解析（Module Resolution）

> 当你写 `import x from 'foo'` 时，`'foo'` 到底对应磁盘上的哪个文件？

### Node.js 的解析策略

```javascript
import { bar } from './utils';
//                    ↑ 相对路径

import express from 'express';
//                   ↑ 裸模块名（bare specifier）
```

**相对路径**（`./`、`../`）：从当前文件位置出发查找。

**裸模块名**：沿目录树**逐级向上**查找 `node_modules`：

```
当前目录/node_modules/express
父目录/node_modules/express
爷爷目录/node_modules/express
... 直到根目录
```

找到 `express` 文件夹后，读取它的 `package.json`，按优先级取入口：

`exports` > `module`（打包工具）> `main` > `index.js`

### TypeScript 的 `module` 和 `moduleResolution`（深入理解）

这两个 `tsconfig.json` 配置名字相似，但解决的是**完全不同的两个问题**：

- **`module`** = "TS 编译器，请把我的 import/export **翻译**成什么？"（**输出问题**）
- **`moduleResolution`** = "TS 编译器，你按照谁的规矩去**找**模块文件？"（**查找问题**）

#### `module`：编译产物的模块语法

你写的是 TypeScript，最终要编译成 JavaScript。`module` 决定编译产物里的模块语法用哪种风格。

假设源码是：

```typescript
import { foo } from './utils';
```

不同 `module` 设置的编译结果：

**`"module": "commonjs"`** → 翻译成 require：

```javascript
const utils_1 = require("./utils");
```

**`"module": "esnext"`** → 原封不动保留：

```javascript
import { foo } from './utils';
```

**`"module": "node16"`** → 看情况自动决定：

- 文件是 `.mts` 或 `package.json` 里 `type: "module"` → 保留 `import`
- 文件是 `.cts` 或 `package.json` 里 `type: "commonjs"` → 变成 `require`

#### `moduleResolution`：查找模块的策略

当你写了 `import { foo } from 'lodash'`，TypeScript 需要知道 `'lodash'` 对应的**类型声明文件**在哪里，才能做类型检查。`moduleResolution` 告诉 TS 按照谁的规则去找。

**`"moduleResolution": "node"`**（经典模式）：

模拟老版本 Node.js 的查找方式：

```
import { foo } from 'lodash'

查找顺序：
1. ./node_modules/lodash.ts
2. ./node_modules/lodash/index.ts
3. ./node_modules/lodash/package.json → 读 "main" 字段
4. ../node_modules/lodash/...
5. ../../node_modules/lodash/...
```

问题：**不认识 `package.json` 的 `exports` 字段**，有些现代包的子路径导入会报错。

**`"moduleResolution": "node16"` / `"nodenext"`**：

模拟 Node.js 16+ 的查找方式：

```
查找顺序：
1. ./node_modules/lodash/package.json → 优先读 "exports" 字段
2. 如果没有 exports，再 fallback 到 "main"
```

额外要求：**相对路径导入必须写扩展名**：

```typescript
import { foo } from './utils.js';   // ✅ 必须写 .js
import { foo } from './utils';      // ❌ 报错！
```

**`"moduleResolution": "bundler"`**：

模拟 Vite/Webpack 等打包工具的查找方式：

```
查找顺序：
1. ./node_modules/lodash/package.json → 优先读 "exports" 字段 ✅
2. 如果没有 exports，再 fallback 到 "main"
```

但**相对路径不用写扩展名**（打包工具会自动补全）：

```typescript
import { foo } from './utils';      // ✅ 可以不写扩展名
import { foo } from './utils.js';   // ✅ 写了也行
```

#### 对比总结

| 值                    | 特点                                  | 适用场景               |
| --------------------- | ------------------------------------- | ---------------------- |
| `node`                | 经典 Node 解析，不认识 `exports` 字段 | 旧项目                 |
| `node16` / `nodenext` | 识别 `exports`，要求写扩展名          | 纯 Node.js 项目        |
| `bundler`             | 识别 `exports`，不要求写扩展名        | Vite/Webpack 前端项目  |

#### 推荐搭配

| 项目类型              | `module`     | `moduleResolution` | 原因                                    |
| --------------------- | ------------ | ------------------ | --------------------------------------- |
| Vite / Webpack 前端   | `"esnext"`   | `"bundler"`        | 打包工具处理模块，TS 只做类型检查       |
| 纯 Node.js (ESM)      | `"node16"`   | `"node16"`         | 和 Node.js 运行时行为一致               |
| 旧 Node.js 项目       | `"commonjs"` | `"node"`           | 兼容老项目                              |

#### 类比理解

把 TypeScript 想象成一个**翻译官**：

- **`module`** = 翻译官，你要把我的话翻译成**英语**（CJS）还是**法语**（ESM）？
- **`moduleResolution`** = 翻译官，当我说"那个人"的时候，你按什么规则去**找到那个人是谁**？

两个问题互不干扰，但搭配不当会出问题。比如 `module: "esnext"` + `moduleResolution: "node"`，相当于"翻译成法语，但按英语的规矩去理解人名"——能用，但可能漏掉一些现代特性（比如 `exports` 字段）。

---

## 五、打包工具的输出格式配置

以 Vite（底层 Rollup）为例：

```typescript
// vite.config.ts — 库模式
export default defineConfig({
  build: {
    lib: {
      entry: 'src/index.ts',
      formats: ['es', 'cjs', 'umd', 'iife'],
    }
  }
})
```

| 输出格式 | 文件扩展名     | 谁来消费                                         |
| -------- | -------------- | ------------------------------------------------ |
| `es`     | `.mjs` / `.js` | 现代打包工具 / 浏览器 `<script type="module">`    |
| `cjs`    | `.cjs` / `.js` | Node.js `require()`                              |
| `umd`    | `.umd.js`      | 都能用（CDN / Node / AMD）                       |
| `iife`   | `.global.js`   | 直接 `<script>` 标签                             |

---

## 六、全景图

```
                    JavaScript 模块化体系
                           │
        ┌──────────┬───────┴───────┬──────────┐
        ▼          ▼               ▼          ▼
      编写        构建             分发        消费
   ┌───────┐  ┌────────┐   ┌───────────┐  ┌────────────┐
   │ESM/CJS│  │Vite    │   │package.json│  │模块解析     │
   │TS 的   │  │Rollup  │   │ main      │  │node_modules│
   │module  │  │Webpack │   │ module    │  │moduleRes.  │
   │配置    │  │esbuild │   │ exports   │  │import maps │
   │       │  │输出格式  │   │ type      │  │            │
   └───────┘  └────────┘   └───────────┘  └────────────┘
```

所有概念都属于 **编写、构建、分发、消费** 四个阶段之一。遇到新名词时，先把它往这四个格子里放，就不会迷路。

---

## 七、实际建议

1. **前端项目（Vite/Webpack）**：源码用 ESM，`tsconfig` 设 `module: "esnext"` + `moduleResolution: "bundler"`，打包工具会处理一切。

2. **发布 npm 库**：同时输出 ESM 和 CJS 两种格式，用 `exports` 字段做条件导出，兼容所有消费者。

3. **纯 Node.js 项目**：在 `package.json` 设 `"type": "module"` 全面拥抱 ESM，或者保持默认的 CJS。

4. **遇到 `ERR_REQUIRE_ESM` 错误**：说明你在 CJS 环境 `require()` 了一个纯 ESM 的包，要么改用 `import()`（动态导入），要么找该包的 CJS 版本。
