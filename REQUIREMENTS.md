# JARVIS Dashboard - Avengers Style

## 概念
Iron Man JARVIS风格的实时监控面板，深蓝色科技感UI，全息风格动画。

## 技术栈
- 纯前端：HTML + CSS + JavaScript（单文件index.html，方便部署）
- 不需要后端，数据通过JSON文件/API拉取
- 响应式设计，优先适配10寸平板横屏

## UI风格
- **主色调**：深蓝/青色 (#0a1628, #00d4ff, #1a3a5c)
- **字体**：等宽科技字体（Orbitron / Share Tech Mono）
- **动画**：扫描线、脉冲光环、数据流动效果
- **布局**：六宫格/卡片式，中间大圆形主指标

## 模块（6个面板）

### 1. 💰 Deposit Monitor（中央大圆）
- 当前总额（大字）
- 今日入金变化（+/-）
- 脉冲动画圆环

### 2. 📊 GGB Financial（左上）
- 本月入金/出金/支出
- 入-出-支 = 结果
- 迷你折线图（最近7天入金趋势）

### 3. 📋 Master List（右上）
- Personal任务置顶
- 各公司任务数量统计
- 🔴🟡⚪ 状态指示灯

### 4. ⏰ Cron Status（左下）
- 所有cron任务列表
- ✅/❌ 最近执行状态
- 下次执行倒计时

### 5. 📧 Email（右下）
- 未读邮件数
- 最新邮件标题预览

### 6. 🕐 Clock + Info（底部横条）
- 东京时间（大字）
- 日期
- 系统状态指示灯

## 音效
- 页面加载：JARVIS启动音（科幻开机声）
- 数据刷新：轻微滴答声
- 异常警报：警报蜂鸣
- 新邮件：通知音
- 点击交互：按钮音效
- 音效用Web Audio API合成，不依赖外部文件

## 交互
- 点击面板可展开详情
- 自动每60秒刷新数据
- 警报时面板边框变红+闪烁
- 支持暗色/亮色切换（默认暗色）

## 数据源（先用Mock，后期接真实API）
- deposit_data.json
- ggb_data.json  
- master_list.json
- cron_status.json
- email_status.json

## 文件结构
jarvis-dashboard/
├── index.html          # 主文件（全部内联）
├── data/               # Mock数据
│   ├── deposit.json
│   ├── ggb.json
│   ├── tasks.json
│   ├── crons.json
│   └── emails.json
└── REQUIREMENTS.md
