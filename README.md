# AI 数据中心电源产业链图谱 - 单文件版（P6.2 视觉打磨版）

生成时间：2026-04-28 09:59:45
来源：燃机产业图谱/_工作区/过程/build_standalone.py

## 用法

1. **双击打开**：直接双击 `index.html`（推荐 Chrome / Edge / Firefox）
2. **网络要求**：需联网（ECharts 走 jsdelivr CDN）
3. **mind map 操作**：拖动空白处可平移整张图，滚轮缩放，右上角 toolbar 重置

## 目录结构

```
dist/
├── index.html              # 入口（4 KPI / 4 卡片 / 7 维对比表 / Sankey）
├── gas_turbine.html        # 燃机产业链
├── reciprocating.html      # 燃气往复机产业链
├── sofc.html               # SOFC 产业链
└── diesel.html             # 柴油发电机产业链
```

## 分发建议

- **微信/邮件**：把整个 dist/ 文件夹打包 zip 发对方
- **GitHub Pages**：见 项目根目录 DEPLOY.md

## 数据口径

- 公司清单：45 家（22 家 A 股 + 7 家 IFind 高频补充 + 海外巨头/未上市占位 16 家）
- 核心数据点：40 项（含来源 URL，可点击）
- 4 类电源 value_chain JSON：双向树（上游/下游/中心）
- 设计：design tokens v2.0（emerald/blue/violet/amber 4 色 × 5 阶 + 9 阶 slate gray）

更详细见仓库 PROGRESS.md / CLAUDE.md / EDIT_GUIDE.md。
