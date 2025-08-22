<template>
  <div class="gantt-container">
    <div class="gantt-wrap">
      <!-- 左侧任务名列，支持垂直滚动 -->
      <div class="rows-col" ref="rowsColRef" @scroll="syncScroll('rows')">
        <div class="row-label-header" :style="{ height: axisHeight + 'px' }">
          装备名称
        </div>
        <div
            v-for="(row, idx) in rows"
            :key="idx"
            class="row-label"
            :style="{ height: rowHeight + 'px', marginBottom: rowSpacing + 'px' }"
        >
          {{ idx + 1 }}. {{ row.label }}
        </div>
      </div>

      <!-- 右侧任务和时间轴列 -->
      <div class="canvas-col" ref="canvasColRef" @scroll="syncScroll('canvas')" @wheel="onWheel">
        <!-- 时间轴，sticky固定顶部 -->
        <div class="time-axis" ref="timeAxisRef" :style="{ height: axisHeight + 'px' }">
          <div class="axis-inner" :style="{ width: totalWidth + 'px' }">
            <div
                v-for="s in filteredSecondsRange"
                :key="s"
                class="hours-tick"
                :style="{ left: s * pxPerSecond + 'px' }"
            >
              <div
                  class="tick-line"
                  :style="{ height: s % tickStep === 0 ? '18px' : '10px', 'border-left': '1px solid rgba(0,0,0,0.08)' }"
              ></div>
              <div v-if="s % tickStep === 0" class="tick-label">{{ formatTime(s) }}</div>
            </div>
          </div>
        </div>

        <!-- 任务行容器，支持垂直滚动 -->
        <div class="lanes" :style="{ height: totalLanesHeight + 'px', position: 'relative' }">
          <div
              v-for="(row, rowIndex) in rows"
              :key="rowIndex"
              class="lane"
              :style="{ height: rowHeight + 'px', marginBottom: rowSpacing + 'px', position: 'relative' }"
          >
            <div
                class="seg"
                v-for="(seg, segIndex) in row.segments"
                :key="segIndex"
                :data-color="seg.color || 'blue'"
                :style="{
                  left: seg.start * pxPerSecond + 'px',
                  width: Math.max(6, seg.duration * pxPerSecond - 2) + 'px',
                  height: rowHeight - 12 + 'px',
                  position: 'absolute',
                  borderRadius: '6px',
                  padding: '6px 8px',
                  color: '#fff',
                  fontSize: '13px',
                  cursor: 'default',
                  overflow: 'hidden',
                  whiteSpace: 'nowrap',
                  textOverflow: 'ellipsis'
                }"
                @mouseenter="showTooltip(row.label, seg, rowIndex, segIndex, $event)"
                @mousemove="moveTooltip($event)"
                @mouseleave="hideTooltip"
            >
              {{ seg.label }}
            </div>
          </div>
        </div>

        <div
            class="now-line"
            v-if="showNowLine"
            :style="{ left: nowLineLeft + 'px', top: '0', bottom: '0', width: '2px', background: 'rgba(255,0,0,0.7)', position: 'absolute', zIndex: 4 }"
        ></div>
      </div>
    </div>

    <div
        v-show="tooltip.visible"
        class="tooltip"
        :style="{ top: tooltip.top + 'px', left: tooltip.left + 'px' }"
    >
      <div class="tooltip-title">任务详情</div>
      <ul class="tooltip-content">
        <li><span class="tooltip-label">任务名：</span>{{ tooltip.data.taskName }}</li>
        <li><span class="tooltip-label">任务段：</span>{{ tooltip.data.segmentLabel }}</li>
        <li><span class="tooltip-label">起始时间：</span>{{ formatTime(tooltip.data.startTime) }}</li>
        <li><span class="tooltip-label">结束时间：</span>{{ formatTime(tooltip.data.endTime) }}</li>
        <li><span class="tooltip-label">持续时长：</span>{{ formatTime(tooltip.data.duration) }}</li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import {ref, reactive, computed, onMounted} from 'vue';
import dayjs from "dayjs";

// 生成模拟数据
function generateMockData(numRows = 25) {
  const colors = ['blue', 'green', 'purple', 'gray'];
  const taskNames = ['传感器', '控制器', '执行器', '处理器', '模块', '设备', '系统'];
  const segmentLabels = ['初始化', '测试', '运行', '维护', '校准', '数据采集', '分析'];

  const rows = [];
  for (let i = 0; i < numRows; i++) {
    const numSegments = Math.floor(Math.random() * 3) + 1; // 每行1-3个时间段
    const segments = [];
    let lastEnd = 0;

    for (let j = 0; j < numSegments; j++) {
      const start = lastEnd + Math.floor(Math.random() * 36000); // 随机间隙（秒）
      const duration = Math.floor(Math.random() * 7200) + 7200; // 2-22小时（秒）
      segments.push({
        start,
        duration,
        label: segmentLabels[Math.floor(Math.random() * segmentLabels.length)],
        color: colors[Math.floor(Math.random() * colors.length)]
      });
      lastEnd = start + duration;
    }

    rows.push({
      label: `${taskNames[Math.floor(Math.random() * taskNames.length)]} ${i + 1}`,
      segments
    });
  }
  console.log("rows", rows)
  return rows;
}

// 初始化数据
const rows = reactive(generateMockData());

const pxPerSecond = ref(80 / 3600); // 每秒的像素数
const minPx = 5;
const maxPx = 200;
const maxSeconds = ref(2000 * 3600); // 最大秒数
const rowHeight = ref(40);
const rowSpacing = ref(0); // 行间距
const axisHeight = ref(40); // 时间轴高度

const tooltip = reactive({
  visible: false,
  data: {
    taskName: '',
    segmentLabel: '',
    rowIndex: 0,
    segmentIndex: 0,
    color: '',
    startTime: 0,
    endTime: 0,
    duration: 0
  },
  top: 0,
  left: 0,
});

const rowsColRef = ref(null);
const canvasColRef = ref(null);

// 计算总宽度
const totalWidth = computed(() => {
  const needed = calcMaxNeededSeconds();
  const seconds = Math.min(Math.max(needed, 24 * 3600), maxSeconds.value);
  return Math.ceil(seconds * pxPerSecond.value);
});

// 计算所需秒数
const neededSeconds = computed(() => {
  return calcMaxNeededSeconds();
});

// 动态时间轴刻度范围
const filteredSecondsRange = computed(() => {
  const seconds = Math.min(Math.max(neededSeconds.value, 24 * 3600), maxSeconds.value);
  const step = tickStep.value; // 使用动态步长
  return Array.from({length: Math.ceil(seconds / step) + 1}, (_, i) => i * step);
});

// 动态计算时间轴刻度间隔
const tickStep = computed(() => {
  const pxPerHour = pxPerSecond.value * 3600; // 转换回每小时像素用于判断
  if (pxPerHour < 10) return 24 * 3600; // 每小时像素小于10时，每24小时显示一个刻度
  if (pxPerHour < 20) return 12 * 3600; // 每小时像素小于20时，每12小时显示一个刻度
  if (pxPerHour < 40) return 6 * 3600;  // 每小时像素小于40时，每6小时显示一个刻度
  return 3600; // 默认每小时显示一个刻度
});

// 计算总行高
const totalLanesHeight = computed(() => {
  return rows.length * (rowHeight.value + rowSpacing.value);
});

const showNowLine = ref(false);
const nowLineLeft = ref(0);

// 计算最大所需秒数
function calcMaxNeededSeconds() {
  let mx = 0;
  rows.forEach(r => r.segments.forEach(s => {
    mx = Math.max(mx, s.start + s.duration);
  }));
  return Math.max(mx + 36000, 24 * 3600); // 添加10小时的缓冲
}

// 渲染图表
function renderChart() {
  pxPerSecond.value = Math.min(Math.max(pxPerSecond.value, minPx / 3600), maxPx / 3600);
}

// 放大
function zoomIn() {
  setScale(pxPerSecond.value * 1.25);
}

// 缩小
function zoomOut() {
  setScale(pxPerSecond.value / 1.25);
}

// 设置缩放比例
function setScale(newPx) {
  pxPerSecond.value = Math.min(Math.max(newPx, minPx / 3600), maxPx / 3600);
}

// 缩放输入变化
function onScaleInputChange() {
  setScale(pxPerSecond.value);
}

// 适应数据
function fitToData() {
  const needed = calcMaxNeededSeconds();
  if (!canvasColRef.value) return;
  const viewW = canvasColRef.value.clientWidth - 80;
  const targetPx = Math.max(10 / 3600, Math.min(150 / 3600, viewW / needed));
  setScale(targetPx);
}

// 显示工具提示
function showTooltip(rowLabel, seg, rowIndex, segIndex, event) {
  tooltip.visible = true;
  tooltip.data = {
    taskName: rowLabel,
    segmentLabel: seg.label,
    rowIndex: rowIndex + 1,
    segmentIndex: segIndex + 1,
    color: seg.color || 'blue',
    startTime: seg.start,
    endTime: seg.start + seg.duration,
    duration: seg.duration
  };
  moveTooltip(event);
}

// 移动工具提示
function moveTooltip(event) {
  tooltip.left = event.clientX - 255;
  tooltip.top = event.clientY - 90;
}

// 隐藏工具提示
function hideTooltip() {
  tooltip.visible = false;
}

// 鼠标滚轮缩放
function onWheel(event) {
  if (event.ctrlKey) {
    event.preventDefault();
    const delta = event.deltaY > 0 ? -1 : 1;
    const zoomFactor = delta > 0 ? 1.1 : 0.9;
    setScale(pxPerSecond.value * zoomFactor);
  }
}

// 同步滚动
let isSyncingScroll = false;

function syncScroll(from) {
  if (isSyncingScroll) return;
  isSyncingScroll = true;
  try {
    if (from === 'rows' && canvasColRef.value && rowsColRef.value) {
      canvasColRef.value.scrollTop = rowsColRef.value.scrollTop;
    } else if (from === 'canvas' && canvasColRef.value && rowsColRef.value) {
      rowsColRef.value.scrollTop = canvasColRef.value.scrollTop;
    }
  } finally {
    isSyncingScroll = false;
  }
}

function formatTime(totalSeconds) {
  const hours = Math.floor(totalSeconds / 3600);
  const minutes = Math.floor((totalSeconds % 3600) / 60);
  const seconds = totalSeconds % 60;
  return `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
}

// 初始化
onMounted(() => {
  renderChart();
  window.addEventListener('resize', renderChart);
});
</script>
<style lang="scss" scoped>

// === 公共变量 ===
$font-main: Arial, "宋体", sans-serif;
$font-ui: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
$color-bg: #061c2f;
$color-text: #b7e9fc;
$color-border: rgba(17, 137, 213, 0.83);
$color-tooltip: #6db4ce;

// 任务块颜色
$seg-blue: #3b82f6;
$seg-green: #10b981;
$seg-purple: #8b5cf6;
$seg-gray: #6b7280;

.gantt-container {
  font-family: $font-main;
  height: 100%;
  display: flex;
  flex-direction: column;
  margin: 0;
  overflow: hidden; // 防止容器溢出
  background: $color-bg;
}

// === 布局区 ===
.gantt-wrap {
  flex: 1;
  display: flex;
  overflow: hidden;
  height: calc(100% - 48px); // 精确匹配工具栏高度
}

.rows-col {
  width: 220px;
  flex-shrink: 0;
  overflow-y: hidden; // 隐藏左侧滚动条，依赖右侧滚动
  box-sizing: border-box;

  .row-label:last-child {
    border-bottom: 1px solid $color-border;
  }
}

.canvas-col {
  flex: 1;
  position: relative;
  overflow-y: scroll; // 始终显示纵向滚动条
  overflow-x: auto;
  user-select: none;
  box-sizing: border-box;
}

// === 行标题 ===
.row-label,
.row-label-header {
  display: flex;
  align-items: center;
  padding: 0 8px;
  font-size: 16px;
  line-height: 52px;
  color: $color-text;
  user-select: none;
  width: 100%;
  border: 1px solid $color-border;
  box-sizing: border-box;
}

.row-label {
  border-bottom: none;
  margin-top: -1px;
}

.row-label-header {
  position: sticky;
  top: 0;
  background: $color-bg;
  z-index: 2;
}

// === 时间轴 ===
.time-axis {
  position: sticky;
  top: 0;
  z-index: 5;
  border-bottom: 1px solid rgba(17, 137, 213, 0.83);
  width: 100%;
  color: $color-text;
  background: $color-bg;
  margin-top: -1px;
}

.axis-inner {
  position: relative;
  height: 100%;
}

.hours-tick {
  position: absolute;
  top: 0;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.tick-line {
  border-left: 1px solid rgba(0, 0, 0, 0.08);
}

.tick-label {
  font-size: 12px;
  padding-top: 2px;
  white-space: nowrap;
}

// === 任务区 ===
.lanes {
  position: relative;
  width: 100%;
}

.lane {
  display: flex;
  align-items: center;
  width: 100%;
  box-sizing: border-box;
}

// 任务颜色
.seg {
  &[data-color='blue'] {
    background: $seg-blue;
  }

  &[data-color='green'] {
    background: $seg-green;
  }

  &[data-color='purple'] {
    background: $seg-purple;
  }

  &[data-color='gray'] {
    background: $seg-gray;
  }
}

// 当前时间线
.now-line {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 2px;
  background: rgba(255, 0, 0, 0.7);
  z-index: 4;
}

// === 提示框 ===
.tooltip {
  position: fixed;
  min-width: 200px;
  max-width: 300px;
  padding: 12px;
  border-radius: 8px;
  background-color: rgba(2, 48, 89, 0.9) !important;
  color: $color-tooltip;
  font-family: $font-ui;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 100;

  &::before {
    content: '';
    position: absolute;
    top: -6px;
    left: 12px;
    border: 6px solid transparent;
  }
}

.tooltip-title {
  font-size: 16px;
  font-weight: 600;
  color: $color-tooltip;
  margin-bottom: 8px;
  padding-bottom: 4px;
}

.tooltip-content {
  list-style: none;
  padding: 0;
  margin: 0;

  li {
    font-size: 12px;
    color: $color-tooltip;
    margin-bottom: 4px;
    display: flex;
    justify-content: space-between;
  }
}

.tooltip-label {
  font-weight: 500;
  margin-right: 8px;
  color: $color-tooltip;
}
</style>

