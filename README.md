# Loong Superbank

融合 [Superpowers](https://github.com/obra/superpowers) 技能驱动方法论与 [Cursor Memory Bank](https://github.com/vanzan01/cursor-memory-bank) 持久化记忆管理的 Cursor 智能开发工作流系统。

## 设计理念

本系统取两个项目之长：

| 来源 | 贡献 |
|------|------|
| **Superpowers** | 技能驱动架构、头脑风暴/苏格拉底式设计、TDD（RED-GREEN-REFACTOR）、系统化调试、子代理驱动开发、代码审查工作流、完成验证、Git 分支管理 |
| **Memory Bank** | 持久化记忆（跨会话上下文）、复杂度级别系统（Level 1-4）、Cursor 命令集成、渐进式文档、任务状态跟踪、产品/技术/架构上下文 |

### 核心原则

1. **测试驱动开发** — 先写测试，始终如此
2. **系统化优于临时化** — 流程优于猜测
3. **复杂度缩减** — 简洁是首要目标
4. **证据优于断言** — 验证后再声明成功
5. **持久化记忆** — 跨会话保持项目上下文
6. **渐进式文档** — 文档复杂度匹配任务复杂度

## 快速开始

### 安装

将本仓库的 `.cursor/` 目录和 `memory-bank/` 目录复制到你的 Cursor 项目根目录下。

### 使用方式

在 Cursor Agent 聊天中输入 `/` 查看可用命令：

1. **`/van`** — 初始化项目，检测环境，确定任务复杂度
2. **`/plan`** — 头脑风暴 + 创建实现计划
3. **`/creative`** — 结构化设计探索
4. **`/build`** — TDD 驱动的系统化实现
5. **`/debug`** — 四阶段根因调试
6. **`/reflect`** — 结构化回顾反思
7. **`/archive`** — 归档文档和经验教训

### 基本工作流

```
/van 添加用户认证功能
```

系统会自动：
1. 检测项目环境和技术栈
2. 确定任务复杂度（Level 1-4）
3. 推荐合适的工作流路径

**按复杂度路由：**

| 级别 | 场景 | 工作流 |
|------|------|--------|
| Level 1 | 快速 Bug 修复 | `/van` → `/build` → `/reflect` → `/archive` |
| Level 2 | 简单增强 | `/van` → `/plan` → `/build` → `/reflect` → `/archive` |
| Level 3 | 中等功能 | `/van` → `/plan` → `/creative` → `/build` → `/reflect` → `/archive` |
| Level 4 | 复杂系统 | `/van` → `/plan` → `/creative` → `/build` → `/reflect` → `/archive` |

## 项目结构

```
.cursor/
├── commands/                   # Cursor 命令
│   ├── van.md                  # 初始化与入口
│   ├── plan.md                 # 任务规划
│   ├── creative.md             # 创意设计
│   ├── build.md                # 构建实现
│   ├── debug.md                # 系统化调试
│   ├── reflect.md              # 回顾反思
│   └── archive.md              # 归档文档
├── rules/                      # Cursor 规则
│   ├── main.mdc                # 主规则入口
│   ├── skills/                 # 技能规则（源自 Superpowers）
│   │   ├── brainstorming.mdc   # 头脑风暴
│   │   ├── writing-plans.mdc   # 编写计划
│   │   ├── test-driven-development.mdc  # TDD
│   │   ├── systematic-debugging.mdc     # 系统化调试
│   │   ├── verification.mdc    # 完成验证
│   │   ├── code-review.mdc     # 代码审查
│   │   ├── git-workflow.mdc    # Git 分支管理
│   │   ├── subagent-development.mdc     # 子代理开发
│   │   └── security.mdc       # 安全
│   └── workflow/               # 工作流规则（源自 Memory Bank）
│       ├── complexity-levels.mdc  # 复杂度级别
│       └── memory-bank-paths.mdc  # Memory Bank 路径
memory-bank/                    # 持久化记忆（源自 Memory Bank）
├── tasks.md                    # 任务跟踪（唯一真相来源）
├── activeContext.md             # 当前上下文
├── progress.md                 # 实现进度
├── projectbrief.md             # 项目简介
├── techContext.md               # 技术上下文
├── systemPatterns.md            # 系统模式
├── productContext.md            # 产品上下文
├── creative/                   # 设计决策文档
├── reflection/                 # 回顾文档
└── archive/                    # 归档文档
docs/                           # 文档（规格和计划）
├── specs/                      # 设计规格文档
└── plans/                      # 实现计划文档
```

## 技能系统详解

### 头脑风暴（Brainstorming）

源自 Superpowers，在写代码之前通过苏格拉底式对话细化需求：

- 一次一个问题，不淹没用户
- 提出 2-3 种方案并附权衡分析
- 按部分展示设计，逐步获得批准
- **YAGNI** — 移除不必要的功能

### 测试驱动开发（TDD）

严格遵循 RED-GREEN-REFACTOR 循环：

1. **RED** — 写失败测试
2. **验证 RED** — 确认测试因正确原因失败
3. **GREEN** — 写最少代码使测试通过
4. **验证 GREEN** — 确认测试通过
5. **REFACTOR** — 清理代码，保持测试绿色

> 铁律：没有失败的测试，就不能写生产代码。

### 系统化调试（Systematic Debugging）

四阶段根因分析：

1. **根因调查** — 读错误、重现、追踪数据流
2. **模式分析** — 找工作示例、对比差异
3. **假设测试** — 形成假设、最小变更测试
4. **实现修复** — TDD 修复、验证

> 铁律：没有根因调查，就不能提出修复方案。

### 完成验证（Verification）

在声称任何工作完成之前：

1. 运行验证命令
2. 阅读完整输出
3. 用证据支持声明

> 铁律：没有新鲜的验证证据，就不能声称完成。

## Memory Bank 系统

跨会话保持项目上下文，每个命令都会读取和更新 Memory Bank 文件：

- **tasks.md** — 任务跟踪的唯一真相来源
- **activeContext.md** — 当前开发阶段焦点
- **progress.md** — 实现状态跟踪
- **projectbrief.md** — 项目基础信息

## 致谢

- [Superpowers](https://github.com/obra/superpowers) by Jesse Vincent — 技能驱动的软件开发方法论
- [Cursor Memory Bank](https://github.com/vanzan01/cursor-memory-bank) by vanzan01 — 持久化记忆和结构化工作流

## 许可证

MIT License
