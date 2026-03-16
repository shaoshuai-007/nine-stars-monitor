# 九星监控系统 (Nine Stars Monitor)

> 九星智囊团 - 定时任务、产出质量、团队效率监控

## 功能特性

### 📊 监控维度

| 维度 | 指标 | 说明 |
|------|------|------|
| **定时任务** | 成功率、失败率、执行时长 | Cron任务执行状态监控 |
| **产出质量** | 文档数量、质量评分 | Agent产出物质量评估 |
| **团队效率** | 响应时间、完成率 | 团队协作效率统计 |

### 🔔 告警机制

- 任务失败告警
- 质量下降告警
- 效率异常告警

### 📈 监控面板

- 实时任务状态
- 历史趋势分析
- 自动生成报告

## 项目结构

```
nine-stars-monitor/
├── scripts/
│   ├── challenge_enhancement.py      # 质疑增强模块
│   └── meeting_minutes_generator.py  # 会议纪要生成
├── config/
│   └── monitor_config.yaml           # 监控配置
└── reports/
    └── daily_report.md               # 日报模板
```

## 快速开始

```bash
# 安装依赖
pip install flask requests

# 运行监控
python scripts/meeting_minutes_generator.py
```

## 监控指标

### 定时任务监控

- 执行次数统计
- 成功率计算
- 平均执行时长
- 失败原因分析

### 产出质量监控

- 文档数量统计
- 质量评分趋势
- Agent产出排行
- 问题清单追踪

### 团队效率监控

- 响应时间统计
- 任务完成率
- 协作频次分析
- 瓶颈识别

## 与其他系统集成

| 系统 | 集成方式 |
|------|---------|
| collaboration-dashboard | API对接 |
| compass-engine | 文件监控 |
| QQ Bot | 消息推送 |

## 许可证

MIT License

---

**九星璀璨，智领未来！** ✨
