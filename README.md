# AI 数据中心电源产业链图谱

可视化跟踪 **4 类电源**（燃气轮机 / 燃气往复机 / SOFC / 柴油发电机）从 AI 算力到底层零部件的产业传导链。

## 🔗 在线访问

→ **<https://chunlinguo.github.io/gas-turbine-value-chain/>**

> 在 GitHub Pages 启用后生效（仓库 Settings → Pages → Source: `main` 分支 / root 目录）

## 📊 内容概览

- **4 类电源全景**：技术原理、单机功率、启动速度、部署周期、数据中心角色
- **45 家公司**：22 家 A 股 + 9 家海外巨头 + 14 家未上市/特殊主体
- **每个子页**：双向 mind map（左 = 上游零部件 → 中 = 整机 OEM → 右 = 下游应用）
- **7 维详细对比表** + 全链条 Sankey 总览

## 🗂 文件结构

```
.
├── index.html              # 入口（4 KPI / 4 卡片 / 7 维对比 / Sankey）
├── gas_turbine.html        # 燃气轮机产业链
├── reciprocating.html      # 燃气往复机产业链
├── sofc.html               # SOFC 产业链
└── diesel.html             # 柴油发电机产业链
```

## 🛠 技术栈

- 纯静态 HTML + ECharts 5.5（CDN 加载，需联网）
- 无构建步骤 · 双击 `index.html` 即可在浏览器打开
- 设计 token 体系：emerald / blue / violet / amber 4 色 × 5 阶 + 9 阶 slate gray

## 📚 数据口径

- 公司数据：公司公告、Wind / iFind、第三方公开研究
- 4 类电源对比：基于公开行业研究整理
- 更新日期：2026-04

## 📝 操作

- **拖动**：mind map 区域空白处 mousedown + drag，整图平移
- **缩放**：mindmap 区滚轮（也可用右上角 +/− 按钮）
- **重置视图**：右上角 ↻ 按钮
- **节点点击**：节点 → 右侧公司面板显示详情
- **筛选**：顶部 chip（环节 / 国别 / 是否上市）三态切换

---

© 2026 · 仅供研究参考
