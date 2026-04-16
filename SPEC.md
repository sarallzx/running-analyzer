# 跑步数据分析师 - 技术规格

## 1. Concept & Vision

一款极简风格的跑步数据分析工具，专为女性跑者设计。用户粘贴Apple Watch的文字记录，系统自动解析数据、对照标准区间、生成个性化训练建议。无数据存储，每次分析都是独立的会话。

设计灵感来源于 NOBL.io — 极简复古风，大量留白，黑白灰主色调，强调内容本身。

## 2. Design Language

### 美学方向
- 极简复古风 (Minimalist Retro)
- 参考：NOBL.io — 干净、专业、大量留白

### 配色方案
| 用途 | 色值 | 说明 |
|------|------|------|
| 背景 | `#FAFAFA` | 温暖白 |
| 主文字 | `#1A1A1A` | 近黑 |
| 次要文字 | `#666666` | 中灰 |
| 边框/分割线 | `#E5E5E5` | 浅灰 |
| 强调色 | `#2D2D2D` | 深炭灰 |
| 成功色 | `#22C55E` | 绿色 |
| 警告色 | `#F59E0B` | 橙黄 |
| 错误色 | `#EF4444` | 红色 |

### 字体
- 标题：`"Inter", "SF Pro Display", -apple-system, sans-serif`
- 正文：`"Inter", "SF Pro Text", -apple-system, sans-serif`
- 字重：400 (正文), 500 (次要), 600 (标题), 700 (强调)

### 间距系统
- 基础单位：8px
- 大量留白：section间距 48-64px
- 卡片内边距：24-32px
- 元素间距：16-24px

### 动效
- 过渡：200-300ms ease-out
- 结果展示：淡入 + 轻微上移
- 按钮悬停：轻微变深

## 3. 布局与结构

```
┌─────────────────────────────────────────────┐
│                   标题区                      │
│              🏃‍♀️ 跑步数据分析师               │
│           粘贴数据 · 分析 · 获取建议           │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │         数据输入区域                  │    │
│  │  (大文本框，粘贴Apple Watch记录)      │    │
│  └─────────────────────────────────────┘    │
│                                             │
│            [ 开始分析 ]                      │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │         解析结果展示                  │    │
│  │  (表格形式，每个指标的数值和等级)       │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │         训练建议                      │    │
│  │  (分点列出，待提升项 + 具体建议)        │    │
│  └─────────────────────────────────────┘    │
│                                             │
├─────────────────────────────────────────────┤
│                   页脚                       │
│         数据仅供参考 · 建议结合身体感受         │
└─────────────────────────────────────────────┘
```

## 4. 功能与交互

### 核心流程
1. 用户粘贴文字记录到输入框
2. 点击"开始分析"
3. 系统解析数据字段
4. 对照女性标准区间
5. 生成训练建议
6. 展示结果（无刷新）

### 支持解析的字段

| 字段 | 匹配关键词 | 单位 | 示例 |
|------|-----------|------|------|
| 步频 | 步频, cadence, 步/分, spm | SPM | 步频: 175 SPM |
| 垂直振幅 | 垂直振幅, 垂直幅度, 振幅, vertical oscillation | cm | 垂直振幅: 8.5 cm |
| 触地时间 | 触地时间, ground contact | ms | 触地时间: 240 ms |
| 步幅 | 步幅, stride length | m | 步幅: 1.0 m |
| 配速 | 配速, pace | min/km | 配速: 5'30" |
| 平均心率 | 心率, 平均心率, heart rate | bpm | 心率: 145 bpm |
| 平均功率 | 功率, power | w/kg | 功率: 3.2 w/kg |
| 动态千卡 | 千卡, kcal, 热量 | kcal | 动态千卡: 320 kcal |

### 交互状态
- **空状态**：提示文字 "粘贴你的跑步数据..."
- **加载中**：按钮显示 "分析中..."，禁用点击
- **成功**：展示解析结果和建议
- **无数据**：提示 "未识别到跑步数据，请检查格式"

### 错误处理
- 字段为空：显示 "未检测到 [字段名]"
- 格式错误：跳过该字段，继续解析其他
- 完全无法解析：提示错误 + 示例格式

## 5. 组件清单

### 输入框 (TextArea)
- 高度：200px
- 边框：1px solid #E5E5E5
- 圆角：8px
- placeholder：粘贴Apple Watch跑步数据文字...

### 分析按钮 (Button)
- 背景：#2D2D2D
- 文字：白色，居中
- 圆角：8px
- hover：#1A1A1A
- disabled：opacity 0.5

### 结果卡片 (ResultCard)
- 背景：白色
- 边框：1px solid #E5E5E5
- 圆角：12px
- 内边距：24px

### 数据行 (DataRow)
- 左侧：指标名称
- 中间：数值 + 单位
- 右侧：等级标签（优秀/良好/中等/待提升）

### 等级标签 (Badge)
| 等级 | 背景色 | 文字色 |
|------|--------|--------|
| 精英 | #22C55E | white |
| 优秀 | #22C55E | white |
| 良好 | #84CC16 | #1A1A1A |
| 中等 | #F59E0B | #1A1A1A |
| 待提升 | #EF4444 | white |

### 建议列表 (SuggestionList)
- 无序列表
- 每个建议带序号
- 重点建议加粗

## 6. 技术方案

### 架构
- 纯前端（Single HTML File）
- 无需后端
- 无数据存储
- 无需登录

### 技术栈
- HTML5
- CSS3 (内联)
- Vanilla JavaScript
- 无外部依赖（除字体）

### 数据解析
- 正则表达式匹配字段
- 支持多种格式容错
- 本地标准区间数据（内嵌）

### 女性跑步数据标准区间

```javascript
const STANDARDS = {
  cadence: {
    name: '步频',
    unit: 'SPM',
    levels: [
      { max: 165, label: '待提升', color: 'red' },
      { max: 175, label: '中等', color: 'yellow' },
      { max: 185, label: '良好', color: 'lime' },
      { max: Infinity, label: '优秀', color: 'green' }
    ]
  },
  verticalOscillation: {
    name: '垂直振幅',
    unit: 'cm',
    levels: [
      { max: 4, label: '优秀', color: 'green' },
      { max: 6, label: '良好', color: 'lime' },
      { max: 8, label: '中等', color: 'yellow' },
      { max: Infinity, label: '待提升', color: 'red' }
    ]
  },
  groundContact: {
    name: '触地时间',
    unit: 'ms',
    levels: [
      { max: 200, label: '优秀', color: 'green' },
      { max: 240, label: '良好', color: 'lime' },
      { max: 280, label: '中等', color: 'yellow' },
      { max: Infinity, label: '待提升', color: 'red' }
    ]
  },
  strideLength: {
    name: '步幅',
    unit: 'm',
    levels: [
      { max: 0.7, label: '待提升', color: 'red' },
      { max: 0.9, label: '中等', color: 'yellow' },
      { max: 1.1, label: '良好', color: 'lime' },
      { max: Infinity, label: '优秀', color: 'green' }
    ]
  },
  pace: {
    name: '配速',
    unit: 'min/km',
    levels: [
      { max: 5.0, label: '优秀', color: 'green' },
      { max: 6.0, label: '良好', color: 'lime' },
      { max: 7.0, label: '中等', color: 'yellow' },
      { max: Infinity, label: '待提升', color: 'red' }
    ]
  },
  heartRate: {
    name: '平均心率',
    unit: 'bpm',
    levels: [
      { min: 120, max: 140, label: '良好 (Z2)', color: 'lime' },
      { min: 140, max: 160, label: '中等 (Z3)', color: 'yellow' },
      { min: 160, max: 180, label: '较高 (Z4)', color: 'orange' }
    ]
  }
};
```

## 7. 训练建议生成规则

### 优先级排序
1. 最差指标优先
2. 关联指标一起建议
3. 提供具体可执行建议

### 建议模板
```javascript
const SUGGESTIONS = {
  cadence: {
    low: [
      '步频偏低，建议通过节拍器训练逐步提升',
      '尝试将步频提高5-10 SPM，观察身体适应情况',
      '可以多进行小步快频的训练，如跑步机设定较高速度'
    ]
  },
  verticalOscillation: {
    high: [
      '垂直振幅偏高，说明弹跳较大，能量效率较低',
      '建议加强核心力量训练，保持身体稳定',
      '尝试缩短步幅，保持更平稳的跑步姿态'
    ]
  },
  // ... 更多字段建议
};
```

## 8. 文件结构

```
running-analyzer/
├── SPEC.md          # 本规格文档
├── index.html       # 完整网页（HTML + CSS + JS）
└── README.md        # 使用说明（可选）
```

## 9. 发布方式

- 直接打开 index.html 即可使用
- 可保存到本地离线使用
- 可部署到任意静态托管服务（GitHub Pages, Vercel等）
