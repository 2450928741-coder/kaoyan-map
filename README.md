# 🎓 考研择校可视化平台

> 纯前端单页面考研择校决策工具，基于 ECharts 中国地图，内置 130 所高校完整报考数据。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen)](https://2450928741-coder.github.io/kaoyan-map/)

## ✨ 功能特性

- 🗺️ **2D 中国地图可视化** — 省份高亮、院校密度热力分层、悬浮弹窗
- 📊 **智能三档匹配** — 冲刺/稳妥/保底自动分层，基于录取均分差值算法
- 🔍 **14大学科门类全覆盖** — 200+ 专业方向，学硕/专硕完整分类
- 🏫 **130 所高校数据** — 涵盖 985/211/双一流/普通院校，A/B区/港澳台
- 📋 **院校详情面板** — 复试线、报录比、一志愿录取、参考书目等完整数据
- 🎯 **多维度筛选** — 省份、学位类型、专业代码、院校层次、院校类型、学科树
- 📱 **响应式设计** — 适配桌面端，拖拽调节面板宽度
- 🚀 **零后端依赖** — 单 HTML 文件即可运行，数据内置无需联网

## 🚀 快速开始

### 在线使用
访问 [GitHub Pages](https://2450928741-coder.github.io/kaoyan-map/)

### 本地运行
```bash
git clone https://github.com/2450928741-coder/kaoyan-map.git
cd kaoyan-map
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 📖 使用指南

### 基础筛选
1. 左侧面板选择意向省份、专业代码、学位类型
2. 输入预估总分及单科分数
3. 点击「开始匹配筛选」

### 地图交互
- 🖱️ 滚轮缩放 | 拖拽平移 | 点击省份查看学校
- 悬浮省份弹出院校列表详情
- 右上角勾选框控制冲/稳/保省份显隐

### 结果解读
| 档位 | 颜色 | 含义 |
|------|------|------|
| 🔴 冲刺 | 红色 | 录取均分高于你 5-15 分 |
| 🟡 稳妥 | 黄色 | 录取均分与你 ±5 分 |
| 🟢 保底 | 绿色 | 录取均分低于你 5 分+ |

## 🏗️ 技术栈

- **ECharts 5** — 地图渲染引擎
- **Vanilla JavaScript** — 零框架依赖
- **CSS3** — 渐变、毛玻璃、过渡动画
- **GeoJSON** — 中国地图边界数据 (DataV)

## 📁 项目结构

```
kaoyan-map/
├── index.html      # 主应用文件（HTML+CSS+JS 全部内联）
├── china.json      # 中国地图 GeoJSON 数据
├── README.md       # 项目说明
└── LICENSE         # MIT 许可证
```

## 📊 数据说明

内置数据为**模拟数据**（2024-2026），包含：
- 复试分数线
- 录取均分
- 招生人数 / 报考人数
- 报录比
- 一志愿录取人数 / 总录取人数
- 一志愿复录比 / 一志愿最低分
- 复试参考书目

> ⚠️ 数据仅供参考择校思路，实际报考请以**中国研究生招生信息网（研招网）** 和各校官网为准。

## 🤝 贡献指南

欢迎贡献！你可以：

1. **完善数据** — 补充更多院校、更新分数线、修正专业代码
2. **新增功能** — 院校对比、分数线趋势图、调剂信息
3. **美化 UI** — 优化配色、交互动效、移动端适配
4. **修复 Bug** — 提交 Issue 或 PR

### 开发流程
```bash
# Fork 本仓库
# Clone 你的 Fork
git clone https://github.com/你的用户名/kaoyan-map.git

# 创建特性分支
git checkout -b feature/your-feature

# 修改 index.html
# 本地测试：python -m http.server 8080

# 提交 PR
git add -A && git commit -m "feat: 你的功能描述"
git push origin feature/your-feature
```

### 数据格式
在 `index.html` 中搜索 `var U=`，仿照 `M()` 函数格式添加院校：

```javascript
M(新ID,'学校名称','省份','城市',[lng,lat],'A区','理工类',['985','211'],[
  {c:'081200',n:'计算机科学与技术',t:'学硕',y:G(350,10,30,400)}
])
```

- `G(base, variance, enrollment, applicants)` 生成 2024-2026 三年数据
- `c` 专业代码，`n` 专业名称，`t` 学硕/专硕

## 📝 待办事项

- [ ] 院校对比功能
- [ ] 分数线趋势折线图
- [ ] 移动端适配
- [ ] 调剂信息模块
- [ ] 数据导出 PDF
- [ ] 收藏院校列表持久化

## 📄 许可证

[MIT License](LICENSE) © 2025

---

⭐ 如果这个项目对你有帮助，请给个 Star！
