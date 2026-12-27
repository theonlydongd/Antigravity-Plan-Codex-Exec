# neon-plan-codex-exec

[English](./README.md) | **简体中文**

一个用于编排 **架构师 → 编码实现 → 独立审查** 工作流的 Agent Skill：由 **Antigravity (Neon)** 负责方案规划与代码审计，调度 **OpenAI Codex CLI** 执行代码实现，并在完成后对变更进行独立审查与验证。

---

## 角色分工与工作流

- **Antigravity (Neon)** — **架构师 & 审查者（Architect & Reviewer）**：仅以只读方式探查代码库，输出可执行方案，等待用户确认后调度 Codex，最后独立审查 `git diff` 并复核测试/构建结果。除非用户明确要求，否则不直接手动修改源码。
- **Codex CLI** — **编码实现者（Implementer）**：在非交互模式下（`codex exec --sandbox workspace-write`）严格按照已批准的方案与范围约束编写代码。

```mermaid
flowchart LR
    P1["阶段 1：仅做规划\n(Neon - 只读探查)"] --> Gate{"用户确认"}
    Gate -->|批准| P2["阶段 2：派发实现\n(codex exec)"]
    P2 --> P3["阶段 3：独立审查\n(Neon - git diff & 核验)"]
    P3 -->|通过| P5["阶段 5：最终报告"]
    P3 -->|失败 / 存在缺陷\n(最多自动重试 1 次)| P4["阶段 4：定向修复\n(codex exec)"]
    P4 --> P3
```

### 五个执行阶段

1. **阶段 1：仅做规划（不改代码，不调用 Codex）**
   - 使用只读工具检查相关文件与仓库结构。
   - 输出清晰、可执行的方案，包含：**目标文件（Target Files）**、**实现规格（Implementation Spec）**、**验证命令（Verification Commands）** 与 **3–5 条审查清单（Review Checklist）**。
   - **暂停并等待用户明确确认**，未获批准前不调用 `codex`。
2. **阶段 2：派发给 Codex CLI**
   - 在仓库根目录以非交互模式运行 `codex exec --sandbox workspace-write`，传入已批准的方案及严格范围约束（仅修改目标文件、不重构无关代码、编辑后运行验证命令）。
   - 捕获退出码、stdout 与 stderr。
3. **阶段 3：独立审查与审计（Antigravity / Neon）**
   - 检查 `git status`、`git diff` 以及新增的未跟踪文件。
   - 对照审查清单核验：**改动范围（Scope）**、**正确性与边界条件（Correctness & Edge Cases）**、**代码质量与安全性（Code Quality & Security）**。
   - 必要时亲自重跑验证命令（测试 / lint / 构建）以确认真实通过状态。
4. **阶段 4：失败时自动重试一次**
   - 若 Codex 非零退出、验证失败或阶段 3 审计发现明确缺陷，Neon 会定位根因并发送定向修复指令，**最多自动重试一次**，随后重新执行阶段 3 审计。
   - **硬性上限**：绝不自动重试超过 1 次；若重试后仍失败，则停止并向用户汇报确切错误信息。
5. **阶段 5：最终报告**
   - 输出简洁总结：**变更文件（`git diff --stat`）**、**审计结论（`PASS` / `NEEDS ATTENTION`）**、**验证输出** 与 **后续建议**。

---

## 环境前提

- **Antigravity**（CLI 或 Desktop），并使用 Gemini Neon 模型
- 已安装并完成认证的 **OpenAI Codex CLI**（`codex exec --help` 可正常运行）
- **Git** 仓库工作区（用于 `git status` / `git diff` 独立审计）

---

## 安装方式

将本仓库克隆到 Antigravity 的全局 skills 目录：

```bash
git clone https://github.com/theonlydongd/Antigravity-Plan-Codex-Exec.git \
  ~/.gemini/config/skills/neon-plan-codex-exec
```

或仅复制 `SKILL.md` 文件：

```bash
mkdir -p ~/.gemini/config/skills/neon-plan-codex-exec
cp SKILL.md ~/.gemini/config/skills/neon-plan-codex-exec/SKILL.md
```

---

## 使用示例

在 Antigravity 中直接触发该工作流，例如：

> “使用 `neon-plan-codex-exec` 给 `/api/login` 接口加上限流中间件：先出方案，确认后让 Codex 实现，最后帮我 review diff。”

Antigravity 将按顺序完成：
1. 输出规划方案并暂停等待您的确认；
2. 确认后调用 `codex exec` 执行编码；
3. 独立审计代码变更（如有问题最多自动重试修复 1 次），并输出最终报告。

---

## 注意事项

- 若您本地安装的 Codex CLI 版本对 sandbox/自动模式的参数略有差异，请参考 `codex exec --help` 调整命令参数。
- 本 skill 刻意将“规划/审计”与“编码实现”职责分离，以减少盲改并确保每次改动都经过独立验证。

## 开源协议

[MIT](./LICENSE)
