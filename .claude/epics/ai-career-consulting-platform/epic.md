---
created: 2025-10-25T07:11:07Z
last_updated: 2025-10-25T07:11:07Z
version: 1.0
author: Claude Code PM System
title: AI职业咨询平台 - 技术实现Epic
status: ready
---

# AI职业咨询平台 - 技术实现Epic

## Epic概述
**Epic ID**: EPIC-2025-001
**PRD来源**: ai-career-consulting-platform
**创建时间**: 2025-10-25T07:11:07Z
**状态**: 准备分解

### 执行摘要
本Epic将AI职业咨询平台PRD转化为可操作的技术实现任务。平台利用现有的N8N部署进行后端工作流，专注于构建通过Webhook与N8N集成的Web前端。实施采用分阶段方法，从核心简历优化套件开始，然后是面试辅导，最后是效率工具套件。

### 技术架构

#### 核心技术栈
- **前端**: Next.js 15 (React 19) + TypeScript
- **样式**: Tailwind CSS + shadcn/ui 组件库
- **状态管理**: Zustand 管理客户端状态，React Query 管理服务端状态
- **后端**: N8N 工作流（现有部署）
- **集成方式**: 通过Webhook与N8N通信
- **文件存储**: AWS S3 兼容存储
- **邮件**: 通过N8N集成的现有邮件服务
- **认证**: 基于JWT的认证系统

#### 系统边界
```
┌─────────────────┐    Webhook    ┌─────────────────┐
│   Web前端       │ ◄────────────► │   N8N工作流      │
│  (Next.js应用)  │                │   (现有部署)     │
└─────────────────┘                └─────────────────┘
         │                                   │
         ▼                                   ▼
┌─────────────────┐                ┌─────────────────┐
│   文件存储      │                │   邮件服务      │
│    (AWS S3)     │                │ (via N8N)       │
└─────────────────┘                └─────────────────┘
```

### 实施阶段

#### 阶段1: 基础设施与简历优化（第1-4周）
**目标**: 交付完整的简历优化套件与N8N集成

**关键组件**:
1. **核心基础设施搭建**
   - Next.js 15 项目初始化（TypeScript配置）
   - Tailwind CSS + shadcn/ui 安装配置
   - AWS S3 存储桶配置用于文件存储
   - 与N8N的Webhook通信层

2. **简历优化套件**
   - 文件上传组件（PDF/DOCX，最大10MB）
   - AI信息提取和验证界面
   - 优化参数配置UI
   - 进度跟踪和邮件交付系统
   - 沟通记录增强功能
   - **Webhook集成**：
     - 简历解析端点：https://lt.ngrok.io/webhook/resume-see
     - 优化提交端点：https://lt.ngrok.io/webhook/520296f2-1ce9-46a9-911a-c54dae85ba00

#### 阶段2: 面试辅导（第5-7周）
**目标**: 交付完整的面试辅导系统与PPT生成

**关键组件**:
1. **面试数据收集**
   - 简历上传和解析集成
   - 面试信息收集表单
   - 多文件上传支持
   - 文本粘贴功能

2. **PPT生成系统**
   - 模板选择界面（classic/modern/creative）
   - PPT配置工作流
   - N8N集成用于PPT生成
   - 邮件交付系统
   - **Webhook集成**：
     - 信息提取端点：https://lt.ngrok.io/webhook/resume-analysis
     - PPT生成端点：https://lt.ngrok.io/webhook/enhanced-interview-ppt

#### 阶段3: 效率工具（第8-10周）
**目标**: 交付7合1效率工具套件

**关键组件**:
1. **统一工具界面**
   - 工具选择仪表板
   - 通用文件上传系统
   - 4D分析工作流集成

2. **高级功能**
   - 交互式问答系统
   - 报告生成和交付
   - 进度可视化
   - **4D分析框架**：
     - 数据分析（Data）：简历信息结构化提取
     - 诊断分析（Diagnosis）：问题识别与根源分析
     - 方向分析（Direction）：发展方向识别
     - 决策分析（Decision）：策略制定与行动建议

#### 阶段4: 集成与优化（第11-12周）
**目标**: 系统集成、测试和生产部署

**关键组件**:
1. **横切关注点**
   - 认证和用户管理
   - 错误处理和重试机制
   - 性能优化
   - SEO优化

2. **生产就绪**
   - 全面测试
   - 文档完善
   - 部署自动化
   - 监控和分析

### 任务分解结构

#### 类别1: 前端基础（任务 001-099）
- 项目设置和配置
- 组件库建立
- 路由和导航
- 状态管理设置
- UI/UX实现

#### 类别2: 简历优化套件（任务 100-199）
- 文件上传和处理
- 表单验证和管理
- N8N Webhook集成
- 进度跟踪
- 邮件通知系统
- **技术实现重点**：
  - FileReader API Base64转换
  - localStorage数据持久化（resumeOptimizerUnifiedData）
  - 数据映射和验证规则
  - 错误处理和重试机制

#### 类别3: 面试辅导（任务 200-299）
- 面试数据收集
- 模板管理
- PPT生成工作流
- 多文件处理
- 内容预览系统
- **技术实现重点**：
  - 面试官类型管理（HR/DIRECTOR/VICE_PRESIDENT/PRESIDENT）
  - 状态管理（currentStep、isLoading、processingStatus）
  - 指数退避重试（2秒、4秒、6秒）
  - AbortController取消支持
  - localStorage数据持久化（interviewCoachingData）

#### 类别4: 效率工具（任务 300-399）
- 7合1工具界面
- 4D分析集成
- 问答系统
- 报告生成
- 高级配置
- **七大工具实现**：
  - 职业规划工具
  - 职场咨询工具
  - 求职咨询工具
  - 技能与发展规划工具
  - 行业及市场洞察工具
  - 职场心理工具
  - 定制化服务工具

#### 类别5: 集成与基础设施（任务 400-499）
- 认证系统
- 文件存储优化
- Webhook可靠性
- 错误处理
- 性能优化
- **N8N集成要求**：
  - Base64文件编码传输
  - HTTP POST请求处理
  - 异步处理和进度跟踪
  - 数据格式映射和转换

#### 类别6: 测试与质量（任务 500-599）
- 单元测试
- 集成测试
- E2E测试
- 性能测试
- 安全测试

#### 类别7: 部署与运维（任务 600-699）
- CI/CD流水线
- 环境配置
- 监控设置
- 文档编写
- 培训材料

### 技术决策

#### 1. 框架选择
- **Next.js 15**: 性能、App Router和服务端能力
- **React 19**: 包括并发渲染在内的最新功能
- **TypeScript**: 复杂状态管理的类型安全
- **Tailwind CSS**: 快速UI开发和一致设计

#### 2. 状态管理策略
- **Zustand**: 轻量级状态管理用于UI状态
- **React Query**: 服务端状态管理和缓存
- **LocalStorage**: 会话期间表单数据持久化
- **URL State**: 某些工作流的可分享状态

#### 3. 文件处理方法
- **客户端上传**: 使用预签名URL直传到S3
- **验证**: 客户端和服务端双重验证
- **进度跟踪**: WebSocket或轮询更新
- **错误处理**: 指数退避重试机制
- **编码格式**: Base64编码通过Webhook传输

#### 4. N8N集成模式
```typescript
// Webhook通信模式
interface N8NWebhook {
  endpoint: string;
  method: 'POST';
  payload: {
    action: string;
    timestamp: string;
    file?: {
      name: string;
      size: number;
      type: string;
      data: string; // Base64编码
    };
    files?: Array<{
      name: string;
      size: number;
      type: string;
      data: string; // Base64编码
    }>;
    // 其他业务数据
  };
}
```

#### 5. 数据验证规则
```typescript
const validationRules = {
  name: (value: string) => {
    if (!value.trim()) return '请输入姓名';
    if (value.length < 2) return '姓名至少需要2个字符';
    if (value.length > 50) return '姓名不能超过50个字符';
    return null;
  },
  email: (value: string) => {
    if (!value.trim()) return '请输入邮箱地址';
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(value)) return '请输入有效的邮箱地址';
    return null;
  },
  targetPosition: (value: string) => {
    if (!value.trim()) return '请输入目标职位';
    if (value.length < 2) return '职位名称至少需要2个字符';
    return null;
  }
};
```

#### 6. 组件架构
```
src/
├── app/                    # Next.js App Router
├── components/            # 可复用UI组件
│   ├── ui/               # shadcn/ui基础组件
│   ├── forms/            # 表单组件
│   ├── upload/           # 文件上传组件
│   └── workflow/         # 工作流特定组件
├── lib/                  # 工具和配置
│   ├── webhook/          # N8N Webhook服务
│   ├── validation/       # 验证规则
│   └── storage/          # LocalStorage管理
├── hooks/                # 自定义React hooks
├── stores/               # Zustand存储
├── types/                # TypeScript类型定义
└── utils/                # 辅助函数
```

### 关键依赖

#### 核心依赖
```json
{
  "next": "^15.0.0",
  "react": "^19.0.0",
  "react-dom": "^19.0.0",
  "typescript": "^5.0.0",
  "@types/node": "^22.0.0",
  "tailwindcss": "^3.4.0"
}
```

#### UI与状态管理
```json
{
  "@radix-ui/react-*": "latest",
  "class-variance-authority": "^0.7.0",
  "clsx": "^2.0.0",
  "tailwind-merge": "^2.0.0",
  "zustand": "^5.0.0",
  "@tanstack/react-query": "^5.0.0"
}
```

#### 文件处理与表单
```json
{
  "react-dropzone": "^14.2.0",
  "react-hook-form": "^7.48.0",
  "zod": "^3.22.0",
  "@hookform/resolvers": "^3.3.0",
  "mammoth": "^1.7.0",
  "pdf-parse": "^1.1.1"
}
```

#### 开发工具
```json
{
  "@next/eslint-config-next": "^15.0.0",
  "prettier": "^3.0.0",
  "eslint": "^8.0.0",
  "@typescript-eslint/eslint-plugin": "^6.0.0"
}
```

### Webhook端点配置

#### 简历优化套件
1. **简历解析**: `https://lt.ngrok.io/webhook/resume-see`
2. **优化提交**: `https://lt.ngrok.io/webhook/520296f2-1ce9-46a9-911a-c54dae85ba00`

#### 面试辅导平台
1. **信息提取**: `https://lt.ngrok.io/webhook/resume-analysis`
2. **PPT生成**: `https://lt.ngrok.io/webhook/enhanced-interview-ppt`

### 成功指标

#### 技术指标
- **页面加载时间**: 所有页面< 2秒
- **文件上传速度**: 10MB文件< 5秒
- **API响应时间**: webhook响应< 500ms
- **错误率**: 所有操作< 1%
- **正常运行时间**: > 99.9%

#### 用户体验指标
- **任务完成率**: 所有工作流> 95%
- **流失率**: 多步骤流程< 10%
- **用户满意度**: > 4.5/5评分
- **支持请求**: < 5%的用户需要支持

### 风险缓解

#### 技术风险
1. **N8N集成失败**
   - 缓解: 实施重试机制和备用选项
   - 监控: webhook端点的健康检查
   - 降级: N8N返回空响应时使用智能提取的模拟数据

2. **文件上传问题**
   - 缓解: 多种上传方式，清晰的错误消息
   - 备份: 替代文件传输方法
   - 限制: 最大10MB，支持PDF/DOCX/TXT/PNG/JPG

3. **性能瓶颈**
   - 缓解: 懒加载、代码分割、CDN使用
   - 监控: 实时性能跟踪
   - 优化: Base64编码优化，分块上传

#### 运营风险
1. **N8N服务停机**
   - 缓解: 队列系统用于延迟处理
   - 沟通: 向用户提供清晰的状态消息
   - 超时: 设置合理的请求超时时间

2. **文件存储限制**
   - 缓解: 自动清理、压缩
   - 监控: 使用跟踪和警报
   - 扩展: 支持多种存储后端

### 下一步行动

1. **立即行动**
   - 建立项目仓库并初始化结构
   - 配置开发环境
   - 确认N8N webhook端点可用性
   - 创建设计系统和组件库

2. **第1周优先事项**
   - 实现核心布局和导航
   - 创建文件上传组件（支持拖拽）
   - 设置表单验证框架
   - 建立webhook通信层（axios封装）

3. **关键路径项目**
   - N8N webhook集成（所有功能都需要）
   - 文件上传和处理（所有工作流的核心）
   - 进度跟踪系统（用户体验关键）
   - 数据持久化（localStorage管理）

### 特殊实现要求

#### 数据持久化
- 简历优化：使用键名 'resumeOptimizerUnifiedData'
- 面试辅导：使用键名 'interviewCoachingData'
- 保存内容：当前步骤、文件数据、解析数据、配置数据
- 清除时机：提交成功后或用户主动重置

#### 用户体验优化
- 4步流程指示器（面试辅导）
- 实时进度反馈弹窗
- 自动保存提示
- 友好的错误消息（包含解决方案）
- 页面刷新数据恢复

#### 性能优化
- 懒加载路由组件
- 图片压缩和优化
- Webhook请求去重
- 响应数据缓存

### 依赖关系

#### 外部依赖
- 配置好工作流的N8N部署
- 用于文件存储的AWS S3存储桶
- 邮件服务提供商（通过N8N）
- 域名和SSL证书

#### 内部依赖
- 设计系统完成
- 组件库设置
- API集成模式
- 测试框架设置
- Webhook服务封装

---
*本Epic作为AI职业咨询平台的主技术实施计划。所有任务应参考此Epic以获得上下文和一致性。特别注意N8N Webhook集成的技术实现细节和数据处理逻辑。*