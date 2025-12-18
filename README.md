# AI Life Coach Agent MVP

基于 LangChain.js + LangGraph.js 构建的 AI 生活教练 Agent。

## 技术栈

- **框架**: LangChain.js, LangGraph.js
- **后端**: Node.js, Express.js
- **数据库**: PostgreSQL
- **AI**: OpenAI API
- **日志**: Pino

## 项目结构

```
ai-life-coach-agent/
├── backend/
│   ├── src/
│   │   ├── agent/          # Agent 核心
│   │   │   ├── state.js     # 状态定义
│   │   │   ├── graph.js     # LangGraph 定义
│   │   │   └── tools/       # 工具函数
│   │   ├── routes/          # API 路由
│   │   ├── services/        # 业务服务
│   │   └── db/             # 数据库连接
│   └── package.json
├── database/
│   └── migrations/         # 数据库迁移
└── scripts/                # 工具脚本
```

## 开发阶段

- [x] Phase 0: 项目初始化
- [ ] Phase 1: 数据库设置
- [ ] Phase 2: Agent 框架
- [ ] Phase 3: 工具系统
- [ ] Phase 4: API 层
- [ ] Phase 5: 观测与复盘
- [ ] Phase 6: 完善与测试

## 快速开始

\`\`\`bash
# 安装依赖
cd backend && npm install

# 配置环境变量
cp .env.example .env

# 启动服务
npm run dev
\`\`\`
```

## 📚 参考资源
- [LangChain.js 文档](https://js.langchain.com/)
- [LangGraph.js 文档](https://langchain-ai.github.io/langgraphjs/)

