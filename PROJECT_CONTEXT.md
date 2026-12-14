# SkillUp Studio 项目上下文

## 项目概述

**SkillUp Studio** — 莫比乌斯环概念地图生成器。

- [meta-skill.org/studio](https://meta-skill.org/studio) — 公开 demo

用户选择数据集或输入文本，一键生成可交互的 3D 概念地图 HTML。

## 关键文件

| 文件 | 用途 |
|------|------|
| `frontend/studio/index.html` | 主页面（包含 HTML/CSS/JS 全部逻辑） |
| `frontend/studio/styles.css` | 样式文件 |
| `frontend/studio/build_mobius.js` | 概念地图 HTML 构建器：把 rings / emptiness 配置注入 `template.html`，导出 `window.MobiusBuilder`（**不是渲染引擎**） |
| `frontend/studio/template.html` | 生成产物的模板：Canvas 2D 自绘 + 透视投影渲染、UI 层、工具栏 |
| `frontend/studio/_worker.js` | **Cloudflare Pages Function（高级模式）— 路由总管**（API 代理 + 静态资源 + /studio/ 前缀处理） |
| `frontend/studio/preset-data/*.json` | 预设数据集（11 个） |
| `frontend/studio/_redirects` | 仅保留路由说明注释，当前无重定向规则 |

## 预设数据集

| 文件名 | 领域 |
|--------|------|
| AI概念图_21nodes.json | 科技 |
| 2026菲尔兹奖_14nodes.json | 数学 |
| 黄帝内经_23nodes.json | 中医 |
| 儒家心学_21nodes.json | 儒学 |
| 道德经_20nodes.json | 道学 |
| 五行养生_15nodes.json | 中医 |
| 王虹_2026菲尔兹奖_11nodes.json | 数学 |
| 邓煜_2026菲尔兹奖_11nodes.json | 数学 |
| JohnPardon_2026菲尔兹奖_10nodes.json | 数学 |
| JacobTsimerman_2026菲尔兹奖_11nodes.json | 数学 |
| BaseViewSkillUP_19nodes.json | 通用 |

## 部署命令

### meta-skill.org (Cloudflare Pages)

`_worker.js` 作为 Pages Function 随 Pages 项目一起部署，无需单独部署 Worker：

```bash
cd frontend/studio
npx wrangler pages deploy . --project-name=meta-skill-studio --branch=main --commit-dirty=true
```

部署后注意 CDN 缓存，可能需要加版本参数或手动清除缓存才能看到新效果。

## 站点架构

```
frontend/studio/  ──wrangler pages──>  Cloudflare Pages
  └── _worker.js 路由总管:
      ├── /api/*  ──代理────>  后端 API
      ├── /       ──302─────>  /studio/
      └── 其他    ──env.ASSETS──>  静态文件（去掉 /studio 前缀）
```

| 站点 | 部署 | 文本输入 | 预设数据集 | API 方式 | 路由方式 |
|------|------|:---:|:---:|------|------|
| meta-skill.org/studio/ | Cloudflare Pages | ✅ | ✅ | 代理转发 | `_worker.js` (Pages Function 高级模式) |

> **路由优先级**：`frontend/studio/` 即 Pages 输出目录，根目录存在 `_worker.js` 就进入高级模式（Advanced mode），所有请求（`/api/*`、`/`、静态资源）都由它接管。此模式下 `/functions` 目录会被整体忽略，`_redirects` 的规则也不会作用于 Functions 处理的请求；因此路由只以 `_worker.js` 为准。

## API 架构

- 文本提取: `POST /api/studio/extract`（body: `{ text: "..." }`）
- 预设数据: 前端直接加载 `preset-data/*.json` 静态文件

## 分支管理 SOP

`PROJECT_CONTEXT.md` 按分支拆分管理，`main` 分支记录前端相关任务：

| 分支 | 记录范围 | 同步方向 |
|------|----------|----------|
| `main` | 前端相关任务（页面、样式、部署、Cloudflare Pages 等） | 修改后同步到 `master` |

**同步方式**: 在 `main` 提交后，`git checkout master && git merge main`，冲突时手动整合。

---

## 已完成 — 前端 (main 分支)

### 1. Cloudflare Pages Function 请求体转发
- **根因**: `Request.body` 是 ReadableStream，`await request.text()` 消费后 body 为空，导致后端 JSON 解析失败
- **修复**: 直接透传 `request.body`，不先读取再重构
- **文件**: 当时为 `functions/api/[[path]].js`（该文件已删除，等效逻辑现由 `_worker.js` 承担）

### 2. 自由输入模式切换状态不一致
- **根因**: 切换文本/URL 输入模式时，之前的数据和生成按钮状态未复位
- **修复**: 为文本输入和 URL 输入添加互斥逻辑（输入时清空对方字段），并在模式切换时调用 `resetFreeInputInputState()` 复位标题、生成按钮和提取结果
- **文件**: `index.html`

### 3. 移除微信公众号 URL 前端输入
- 前端统一为纯文本输入，提取按钮移至文本输入区域下方，界面更简洁
- 移除 HTML 中的 URL 输入区域、`or-divider` 分隔线、`freeUrlInput` DOM 引用、事件监听、互斥逻辑、URL 提取分支
- 清理 `.url-input-row` 和 `.url-input` CSS，替换为 `.extract-btn-row`（按钮右对齐）
- 进度提示文字从"正在获取文章内容..."改为"正在提取概念..."

### 4. 按钮样式统一 + 字数上限
- **提取概念按钮** 样式统一为与"生成 HTML"一致：`width: 100%`、`padding: 16px`、`font-size: 17px`、`border-radius: 10px`、置中显示
- 文本输入增加 `maxlength="5000"`，字数统计显示 `X / 5000 字` 格式
- **文件**: `index.html`、`styles.css`

### 5. PNG 导出标题缺失 + 重影
- **根因**: `outCtx.width` 引用了不再使用的临时 canvas，应使用 `outCanvas.width`；`strokeText` 描边在主文字之上产生重影
- **修复**: `outCtx.width` → `outCanvas.width`；去掉 `strokeText` 描边，标题使用白色填充、非加粗字体
- **文件**: `index.html`、`template.html`

### 6. PNG/视频导出文件名不含标题
- **修复**: 文件名统一为 `{标题}_莫比乌斯概念地图_{日期}.{扩展名}` 格式
- **文件**: `index.html`、`template.html`

### 7. Cloudflare Worker 无法连接自定义域名 — 静态资源返回 HTML
- **根因**: 独立 Worker（`deploy/meta-skill/worker.js`）部署后无法使用 `env.ASSETS` 绑定，`/studio/` 下所有静态文件（JSON、JS、CSS）被 Cloudflare Pages SPA fallback 返回 `index.html`，导致 `MIME type ('text/html') is not executable` 错误
- **表现**: `build_mobius.js` 加载失败 → `MobiusBuilder is not defined`；JSON 数据加载失败 → 模板回退到默认唯识论数据
- **修复**: 将 Worker 迁移为 Pages Function（`_worker.js`），使用 `env.ASSETS` 直接服务 Pages 静态资源，同时处理 API 代理、根路径重定向、`/studio/` 前缀路由
- **文件**: 新增 `frontend/studio/_worker.js`；`deploy/meta-skill/worker.js` 已移除，`functions/api/[[path]].js` 已删除（见第 10 条）

### 8. 四位菲尔兹奖得主数据一致性验证
- 逐一验证 王虹、邓煜、John Pardon、Jacob Tsimerman 四个模板的 JSON 数据与生成的 HTML 中 DEFAULT_RINGS 概念标签完全一致（0 错配）
- 验证节点数、层数、在线预览 Canvas 渲染均正确

### 9. 八卦图例颜色与实际显示不一致
- **根因**: 图例中八卦区域仅显示纯文字符号，无颜色圆点；3D 节点实际使用 `ring.color`（三层颜色）渲染，不存在八卦维度的颜色体系
- **修复**: 由于八卦信息还在完善中，暂时隐藏八卦图例区域（HTML 注释）
- **文件**: `frontend/studio/template.html`

### 10. P0 路由清理：删除废弃的 functions/api 代理，统一路由口径
- **结论**: `_worker.js` 生效，`functions/api/[[path]].js` 从未生效
- **依据**: Cloudflare Pages Advanced mode 文档——输出目录存在 `_worker.js` 时，整个 `/functions` 目录（含路由与中间件）会被忽略；Redirects 文档——`_redirects` 规则不作用于 Pages Functions 处理的请求；Direct Upload 文档——`_worker.js` 在 Wrangler 与拖拽上传下均受支持
- **处理**: 删除 `frontend/studio/functions/api/[[path]].js`（及其空目录）；`_redirects` 注释、本文件与 `README.md` 的路由描述统一为 `_worker.js`
- **顺带修复**: `_worker.js` 根路径重定向由 `Response.redirect('/studio/', 302)` 改为绝对 URL，避免遵循 Fetch 规范的运行时抛 `TypeError: Invalid URL`
- **同时纠正**: `build_mobius.js` 不是 Three.js 渲染引擎，而是把 rings/emptiness 数据注入 `template.html` 的构建器；实际渲染是 `template.html` 内的 Canvas 2D 自绘 + 透视投影，全仓无 three 依赖

---

## 版本控制约定

每次提交代码前：
1. 读取 `PROJECT_CONTEXT.md`，与本地实际状态比较
2. 如有冲突（文件不存在、接口变更、架构调整等），提示用户处理
3. 无冲突则提交，并在提交后更新 `PROJECT_CONTEXT.md` 的相关条目

## 待办 / 已完成 工作流

- 新任务 → 先添加到 **待办事项** 列表
- 任务完成 → 从待办移至 **已完成** 列表，标注编号、根因、修复、文件
- 更新 `PROJECT_CONTEXT.md` 时，检查待办列表中是否有已完成的项，一并移动

## 待办

- （暂无）

## 新对话快速启动

在新对话中引用此文件即可继续开发：
> "参考 PROJECT_CONTEXT.md 继续开发 SkillUp Studio"
