# GanttChart 组件

一个基于 **Vue 3 + SCSS** 实现的简易甘特图（Gantt Chart）组件，支持任务分段显示、时间刻度轴、缩放、滚动同步以及悬浮提示。

## ✨ 功能特性

* 📌 **任务行展示**：左侧为任务（装备/工序等）列表，右侧为时间轴和任务段。
* 🕒 **时间轴刻度**：支持动态计算刻度间隔，随着缩放自适应显示（1h/6h/12h/24h）。
* 🔍 **缩放功能**：支持按钮缩放和鼠标 `Ctrl + 滚轮` 缩放。
* ↔️ **滚动同步**：左侧任务列与右侧任务内容纵向滚动保持同步。
* 📊 **任务分段**：每行支持多个任务段（初始化、运行、维护…），自动计算起止时间和宽度。
* 📍 **当前时间线**：可选择是否显示“现在时间”红线。
* 💡 **悬浮提示**：悬停任务块展示详细信息（任务名、起止时间、时长等）。
* 🎨 **可定制样式**：支持任务块颜色、时间轴样式等自定义。

---

## 🖼️ 组件结构

```
GanttChart
├── 左侧任务名列 (rows-col)
│   └── 装备/任务列表
├── 右侧时间轴 + 任务列 (canvas-col)
│   ├── 时间轴 (time-axis)
│   ├── 任务行容器 (lanes)
│   │   └── 任务分段块 (seg)
│   └── 当前时间线 (now-line, 可选)
└── 悬浮提示框 (tooltip)
```

---

## ⚙️ Props & 配置

当前示例数据使用 `generateMockData()` 自动生成。实际使用时可替换为后端数据。

| 参数            | 类型           | 默认值       | 说明               |
| ------------- | ------------ | --------- | ---------------- |
| `rows`        | `Array<Row>` | 自动生成      | 任务行数据（包含任务名、任务段） |
| `rowHeight`   | `Number`     | `40`      | 每行高度             |
| `rowSpacing`  | `Number`     | `0`       | 行间距              |
| `axisHeight`  | `Number`     | `40`      | 时间轴高度            |
| `pxPerSecond` | `Number`     | `80/3600` | 时间缩放比例（像素/秒）     |
| `minPx`       | `Number`     | `5`       | 最小缩放像素（/小时）      |
| `maxPx`       | `Number`     | `200`     | 最大缩放像素（/小时）      |
| `showNowLine` | `Boolean`    | `false`   | 是否显示当前时间线        |

---

## 📊 数据结构

### Row 数据结构

```ts
interface Row {
  label: string;       // 任务名，例如 "传感器 1"
  segments: Segment[]; // 任务分段
}
```

### Segment 数据结构

```ts
interface Segment {
  start: number;     // 起始时间（秒）
  duration: number;  // 持续时长（秒）
  label: string;     // 分段名称，例如 "初始化"
  color?: string;    // 任务颜色（blue/green/purple/gray）
}
```

---

## 📌 方法说明

| 方法                                | 说明                |
| --------------------------------- | ----------------- |
| `zoomIn()`                        | 放大（增加时间轴缩放比例）     |
| `zoomOut()`                       | 缩小（减少时间轴缩放比例）     |
| `setScale(newPx)`                 | 设置缩放比例            |
| `fitToData()`                     | 自适应数据宽度，自动缩放到合适比例 |
| `syncScroll(from)`                | 左右两侧纵向滚动同步        |
| `showTooltip()` / `hideTooltip()` | 显示/隐藏悬浮提示         |
| `formatTime(seconds)`             | 格式化秒数为 `HH:mm:ss` |

---

## 📋 使用示例

```vue
<template>
  <div style="height: 600px; width: 100%;">
    <GanttChart />
  </div>
</template>

<script setup>
import GanttChart from './GanttChart.vue'
</script>
```

---

## 🎨 样式定制

* 支持通过 `data-color` 设置任务块颜色：

  ```scss
  .seg[data-color='blue']   { background: #3b82f6; }
  .seg[data-color='green']  { background: #10b981; }
  .seg[data-color='purple'] { background: #8b5cf6; }
  .seg[data-color='gray']   { background: #6b7280; }
  ```

* 时间轴、任务列、提示框均可通过 SCSS 变量修改主题风格：

  ```scss
  $color-bg: #061c2f;
  $color-text: #b7e9fc;
  $color-border: rgba(17, 137, 213, 0.83);
  $color-tooltip: #6db4ce;
  ```

