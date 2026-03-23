# long-running-harness

一个基于 Anthropic《Effective harnesses for long-running agents》思路实现的长期任务编排 Skill。  
目标是让 AI 编码代理在跨多个会话/上下文窗口时，仍然能稳定、可追踪、可回归地持续推进复杂项目。

## 背景

- 参考文章：<https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
- 核心方法：双阶段代理编排
1. `Initializer`：初始化工程与长期工件
2. `Coding`：每轮只做一个功能，强制验证并可交接

## 项目特性

- 两阶段工作模式：`Initializer` / `Coding`
- 持久化工件驱动：`feature_list.json`、`init.sh`/`init.bat`、`claude-progress.txt`、git 提交历史
- 强约束增量开发：每会话仅实现 1 个 feature
- 强约束验收：优先浏览器自动化做端到端验证
- 可恢复性设计：会话开始先回归，发现回归先修复再开发

## 目录结构

```text
.agents/
  skills/
    long-running-harness/
      SKILL.md
      templates/
        feature_list.example.json
  workflows/
    long_running_task.md
```

## 快速开始

1. 将本仓库中的 `.agents` 文件夹放入你的项目根目录。
2. 在会话中引用 Skill：
```text
$long-running-harness
```
或显式引用路径：
```text
D:\demo\my-project\.agents\skills\long-running-harness\SKILL.md
```
3. 通过 workflow 启动长期任务：
```text
/start-long-task [你的任务描述]
```

## 工作流说明

### 初始化阶段（Initializer）

1. 读取需求上下文（`app_spec.txt`/README/issue/用户提示）
2. 生成完整 `feature_list.json`（全部 `passes: false`）
3. 生成 `init.bat`（Windows 优先）或 `init.sh`
4. 生成 `claude-progress.txt`
5. 生成初始化基线 commit

### 编码阶段（Coding）

1. 会话起步检查：`pwd`、`git log`、进度文件、feature 列表、运行 init 脚本
2. 先回归验证 1-2 个核心已通过功能
3. 仅实现 1 个最高优先级未通过功能
4. 端到端验证通过后再把该项标记为 `passes: true`
5. 更新进度并 commit，停止并等待下一轮

## 关键约束

- 不随意修改 `feature_list.json` 的描述/步骤/顺序
- 不在同一轮连续实现多个功能
- 不把仅后端 `curl` 或单元测试当作完整验收
- 核心流程回归失败时先修复，再进入新功能开发

## 适用场景

- 需要多天、多会话持续推进的中大型项目
- 代理容易“半途遗忘”或“一次性做太多”的任务
- 强调可追踪、可回滚、可验收的工程化协作

## 当前状态

- 已提供可直接使用的 Skill 规则与 workflow
- 已提供 `feature_list` 模板示例
- 持续迭代中，欢迎 issue/PR

## License

MIT，详见 [LICENSE](./LICENSE)。
