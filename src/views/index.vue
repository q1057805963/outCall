<template>
  <div class="app-container dashboard">
    <!-- 顶部欢迎区 -->
    <div class="welcome-banner">
      <div class="welcome-content">
        <h1 class="welcome-title">Welcome back 👋</h1>
        <p class="welcome-sub">达成外呼系统 · 今日数据总览</p>
      </div>
      <div class="welcome-deco"></div>
    </div>

    <!-- 核心指标卡片 -->
    <el-row :gutter="20" class="panel-group">
      <el-col :xs="12" :sm="12" :lg="6" class="card-panel-col">
        <div class="card-panel">
          <div class="card-panel-icon-wrapper icon-calls">
            <el-icon class="card-panel-icon"><User /></el-icon>
          </div>
          <div class="card-panel-description">
            <div class="card-panel-text">外呼总数</div>
            <div class="card-panel-num">102,400</div>
            <div class="card-panel-trend up">↗ 12.5%</div>
          </div>
        </div>
      </el-col>
      <el-col :xs="12" :sm="12" :lg="6" class="card-panel-col">
        <div class="card-panel">
          <div class="card-panel-icon-wrapper icon-connect">
            <el-icon class="card-panel-icon"><Headset /></el-icon>
          </div>
          <div class="card-panel-description">
            <div class="card-panel-text">接通总数</div>
            <div class="card-panel-num">81,212</div>
            <div class="card-panel-trend up">↗ 8.3%</div>
          </div>
        </div>
      </el-col>
      <el-col :xs="12" :sm="12" :lg="6" class="card-panel-col">
        <div class="card-panel">
          <div class="card-panel-icon-wrapper icon-intent">
            <el-icon class="card-panel-icon"><Money /></el-icon>
          </div>
          <div class="card-panel-description">
            <div class="card-panel-text">意向客户</div>
            <div class="card-panel-num">9,280</div>
            <div class="card-panel-trend down">↘ 2.1%</div>
          </div>
        </div>
      </el-col>
      <el-col :xs="12" :sm="12" :lg="6" class="card-panel-col">
        <div class="card-panel">
          <div class="card-panel-icon-wrapper icon-deals">
            <el-icon class="card-panel-icon"><Finished /></el-icon>
          </div>
          <div class="card-panel-description">
            <div class="card-panel-text">成单数量</div>
            <div class="card-panel-num">13,600</div>
            <div class="card-panel-trend up">↗ 15.7%</div>
          </div>
        </div>
      </el-col>
    </el-row>

    <!-- 趋势图 -->
    <div class="chart-section">
      <div ref="lineChartRef" style="height:360px;width:100%;" />
    </div>

    <!-- 三栏图表 -->
    <el-row :gutter="24">
      <el-col :xs="24" :sm="24" :lg="8">
        <div class="chart-wrapper">
          <div ref="pieChartRef" style="height:300px;width:100%;" />
        </div>
      </el-col>
      <el-col :xs="24" :sm="24" :lg="8">
        <div class="chart-wrapper">
          <div ref="barChartRef" style="height:300px;width:100%;" />
        </div>
      </el-col>
      <el-col :xs="24" :sm="24" :lg="8">
        <div class="chart-wrapper">
          <div ref="radarChartRef" style="height:300px;width:100%;" />
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts" name="Index">
import * as echarts from 'echarts';
import { User, Headset, Money, Finished } from '@element-plus/icons-vue';

const lineChartRef = ref<HTMLDivElement | null>(null);
const pieChartRef = ref<HTMLDivElement | null>(null);
const barChartRef = ref<HTMLDivElement | null>(null);
const radarChartRef = ref<HTMLDivElement | null>(null);

let lineChart: echarts.ECharts | null = null;
let pieChart: echarts.ECharts | null = null;
let barChart: echarts.ECharts | null = null;
let radarChart: echarts.ECharts | null = null;

const initLineChart = () => {
  if (!lineChartRef.value) return;
  lineChart = echarts.init(lineChartRef.value);
  lineChart.setOption({
    title: { text: '近期外呼趋势', textStyle: { fontSize: 16, fontWeight: 'bold', fontFamily: 'Outfit, Noto Sans SC' } },
    tooltip: { trigger: 'axis', axisPointer: { type: 'cross', crossStyle: { color: '#10b981' } } },
    legend: { data: ['呼出量', '接通量'], top: '0', right: '0' },
    grid: { left: 10, right: 10, bottom: 20, top: 50, containLabel: true },
    xAxis: { 
      type: 'category', 
      data: ['周一', '周二', '周三', '周四', '周五', '周六', '周日'], 
      boundaryGap: false,
      axisLine: { lineStyle: { color: '#d1d5db' } },
      axisLabel: { color: '#6b7280' }
    },
    yAxis: { type: 'value', axisLine: { show: false }, axisTick: { show: false }, splitLine: { lineStyle: { color: '#f3f4f6' } } },
    series: [
      { 
        name: '呼出量', type: 'line', data: [1200, 1320, 1010, 1340, 900, 2300, 2100], 
        smooth: true, 
        animationDuration: 2800, 
        animationEasing: 'cubicInOut',
        itemStyle: { color: '#10b981' },
        lineStyle: { width: 3 },
        areaStyle: { color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [{ offset: 0, color: 'rgba(16, 185, 129, 0.25)' }, { offset: 1, color: 'rgba(16, 185, 129, 0)' }]) }
      },
      { 
        name: '接通量', type: 'line', data: [220, 182, 191, 234, 290, 330, 310], 
        smooth: true, 
        animationDuration: 2800, 
        animationEasing: 'quadraticOut',
        itemStyle: { color: '#06b6d4' },
        lineStyle: { width: 3 },
        areaStyle: { color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [{ offset: 0, color: 'rgba(6, 182, 212, 0.2)' }, { offset: 1, color: 'rgba(6, 182, 212, 0)' }]) }
      }
    ]
  });
};

const initPieChart = () => {
  if (!pieChartRef.value) return;
  pieChart = echarts.init(pieChartRef.value);
  pieChart.setOption({
    title: { text: '客户意向分类', left: 'center', textStyle: { fontSize: 15, fontWeight: 'bold', fontFamily: 'Outfit, Noto Sans SC' } },
    tooltip: { trigger: 'item', formatter: '{a} <br/>{b} : {c} ({d}%)' },
    legend: { left: 'center', bottom: '0', icon: 'circle', itemWidth: 8, itemHeight: 8 },
    series: [
      {
        name: '意向分类',
        type: 'pie',
        roseType: 'radius',
        radius: [15, 95],
        center: ['50%', '45%'],
        data: [
          { value: 320, name: 'A类意向', itemStyle: { color: '#10b981' } },
          { value: 240, name: 'B类意向', itemStyle: { color: '#06b6d4' } },
          { value: 149, name: 'C类意向', itemStyle: { color: '#f59e0b' } },
          { value: 100, name: 'D类无意向', itemStyle: { color: '#ef4444' } },
          { value: 59, name: '无效号码', itemStyle: { color: '#d1d5db' } }
        ],
        animationEasing: 'cubicInOut',
        animationDuration: 2600,
        itemStyle: { borderRadius: 6, borderColor: '#fff', borderWidth: 2 }
      }
    ]
  });
};

const initBarChart = () => {
  if (!barChartRef.value) return;
  barChart = echarts.init(barChartRef.value);
  barChart.setOption({
    title: { text: '坐席拨打排行', left: 'center', textStyle: { fontSize: 15, fontWeight: 'bold', fontFamily: 'Outfit, Noto Sans SC' } },
    tooltip: { trigger: 'axis', axisPointer: { type: 'shadow' } },
    grid: { top: 50, left: '2%', right: '2%', bottom: '8%', containLabel: true },
    xAxis: { type: 'category', data: ['张三', '李四', '王五', '赵六', '钱七'], axisTick: { alignWithLabel: true }, axisLine: { lineStyle: { color: '#d1d5db' } }, axisLabel: { color: '#6b7280' } },
    yAxis: { type: 'value', axisLine: { show: false }, axisTick: { show: false }, splitLine: { lineStyle: { color: '#f3f4f6' } } },
    series: [{
      name: '拨打数量',
      type: 'bar',
      barWidth: '40%',
      data: [790, 520, 2000, 3340, 3900],
      itemStyle: { 
        color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [{ offset: 0, color: '#10b981' }, { offset: 1, color: '#06b6d4' }]),
        borderRadius: [6, 6, 0, 0] 
      } as any,
      animationDuration: 3000
    }]
  });
};

const initRadarChart = () => {
  if (!radarChartRef.value) return;
  radarChart = echarts.init(radarChartRef.value);
  radarChart.setOption({
    title: { text: '坐席综合能力', left: 'center', textStyle: { fontSize: 15, fontWeight: 'bold', fontFamily: 'Outfit, Noto Sans SC' } },
    tooltip: {},
    legend: { left: 'center', bottom: '0', data: ['张三', '团队平均'], icon: 'circle', itemWidth: 8, itemHeight: 8 },
    radar: {
      radius: '60%',
      center: ['50%', '50%'],
      indicator: [
        { name: '业务能力', max: 100 },
        { name: '沟通技巧', max: 100 },
        { name: '工作态度', max: 100 },
        { name: '积极性', max: 100 },
        { name: '客户满意度', max: 100 },
        { name: '意向转化率', max: 100 }
      ],
      axisName: { color: '#6b7280', fontSize: 11 },
      splitArea: { areaStyle: { color: ['rgba(16, 185, 129, 0.02)', 'rgba(16, 185, 129, 0.04)'] } }
    },
    series: [{
      name: '能力指标',
      type: 'radar',
      data: [
        { value: [85, 90, 80, 88, 92, 85], name: '张三', itemStyle: { color: '#10b981' }, areaStyle: { color: 'rgba(16, 185, 129, 0.25)' }, lineStyle: { width: 2 } },
        { value: [75, 80, 85, 80, 78, 70], name: '团队平均', itemStyle: { color: '#06b6d4' }, areaStyle: { color: 'rgba(6, 182, 212, 0.2)' }, lineStyle: { width: 2 } }
      ],
      animationDuration: 3000
    }]
  });
};

const resizeCharts = () => {
  lineChart?.resize();
  pieChart?.resize();
  barChart?.resize();
  radarChart?.resize();
};

onMounted(() => {
  nextTick(() => {
    initLineChart();
    initPieChart();
    initBarChart();
    initRadarChart();
    window.addEventListener('resize', resizeCharts);
  });
});

onBeforeUnmount(() => {
  window.removeEventListener('resize', resizeCharts);
  lineChart?.dispose();
  pieChart?.dispose();
  barChart?.dispose();
  radarChart?.dispose();
});
</script>

<style scoped lang="scss">
.dashboard {
  padding: 24px 28px;
  background-color: var(--page-bg, #f8fafb);
  min-height: calc(100vh - 84px);

  // ── 欢迎横幅 ──
  .welcome-banner {
    position: relative;
    background: linear-gradient(135deg, #10b981, #06b6d4);
    border-radius: var(--dc-radius-lg, 16px);
    padding: 28px 32px;
    margin-bottom: 24px;
    overflow: hidden;
    color: #fff;

    .welcome-content {
      position: relative;
      z-index: 1;
    }

    .welcome-title {
      font-family: 'Outfit', 'Noto Sans SC', sans-serif;
      font-size: 24px;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin: 0 0 4px;
    }

    .welcome-sub {
      font-size: 14px;
      opacity: 0.85;
      margin: 0;
      font-weight: 400;
    }

    .welcome-deco {
      position: absolute;
      top: -40px;
      right: -20px;
      width: 200px;
      height: 200px;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 50%;

      &::after {
        content: '';
        position: absolute;
        top: 30px;
        right: -40px;
        width: 160px;
        height: 160px;
        background: rgba(255, 255, 255, 0.05);
        border-radius: 50%;
      }
    }
  }

  // ── 指标卡片组 ──
  .panel-group {
    margin-bottom: 24px;

    .card-panel-col {
      margin-bottom: 20px;
    }

    .card-panel {
      height: 120px;
      cursor: pointer;
      position: relative;
      overflow: hidden;
      background: var(--el-bg-color-overlay, #fff);
      border: 1px solid rgba(16, 185, 129, 0.06);
      box-shadow: var(--dc-shadow-sm);
      border-radius: var(--dc-radius-md, 12px);
      display: flex;
      justify-content: space-between;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

      &:hover {
        transform: translateY(-4px);
        box-shadow: var(--dc-shadow-lg);
        border-color: rgba(16, 185, 129, 0.12);
        
        .card-panel-icon-wrapper {
          color: #fff !important;
        }

        .icon-calls { background: linear-gradient(135deg, #10b981, #059669); }
        .icon-connect { background: linear-gradient(135deg, #06b6d4, #0891b2); }
        .icon-intent { background: linear-gradient(135deg, #f59e0b, #d97706); }
        .icon-deals { background: linear-gradient(135deg, #8b5cf6, #7c3aed); }
      }

      .icon-calls { color: #10b981; }
      .icon-connect { color: #06b6d4; }
      .icon-intent { color: #f59e0b; }
      .icon-deals { color: #8b5cf6; }

      .card-panel-icon-wrapper {
        margin: 18px 0 0 18px;
        padding: 14px;
        transition: all 0.35s ease-out;
        border-radius: var(--dc-radius-sm, 8px);
        display: flex;
        align-items: center;
        justify-content: center;
      }

      .card-panel-icon {
        font-size: 42px;
      }

      .card-panel-description {
        margin: 20px 24px 20px 0;
        text-align: right;

        .card-panel-text {
          line-height: 18px;
          color: var(--el-text-color-secondary, #9ca3af);
          font-size: 13px;
          margin-bottom: 8px;
          font-weight: 500;
        }

        .card-panel-num {
          font-size: 26px;
          font-weight: 700;
          color: var(--el-text-color-primary);
          font-family: 'Outfit', 'Noto Sans SC', sans-serif;
          letter-spacing: -0.02em;
        }

        .card-panel-trend {
          font-size: 12px;
          font-weight: 600;
          margin-top: 4px;
          
          &.up { color: #10b981; }
          &.down { color: #ef4444; }
        }
      }
    }
  }

  // ── 趋势图容器 ──
  .chart-section {
    background: var(--el-bg-color-overlay, #fff);
    padding: 20px 20px 8px;
    margin-bottom: 24px;
    border-radius: var(--dc-radius-md, 12px);
    border: 1px solid rgba(16, 185, 129, 0.06);
    box-shadow: var(--dc-shadow-sm);
    transition: all 0.3s ease;

    &:hover {
      box-shadow: var(--dc-shadow-md);
    }
  }

  // ── 通用图表容器 ──
  .chart-wrapper {
    background: var(--el-bg-color-overlay, #fff);
    padding: 20px 16px 16px;
    margin-bottom: 24px;
    border-radius: var(--dc-radius-md, 12px);
    border: 1px solid rgba(16, 185, 129, 0.06);
    box-shadow: var(--dc-shadow-sm);
    transition: all 0.3s ease;
    
    &:hover {
      box-shadow: var(--dc-shadow-md);
    }
  }
}
</style>
