---
description: "/van 阶段的环境前置检查清单。Cursor agent 在执行 /van 命令的 §4.5 前置验证清单步骤时按需加载，按任务上下文匹配触发标签子集执行。"
globs: []
alwaysApply: false
---

# `/van` 环境检查清单

> 此文件由 TASK-20260512-01 首次落地。后续任务的 reflection 派生改进建议应直接固化到本清单的对应小节，避免在 `activeContext.md` 待处理事项中长期积压。

## §1 概述

`/van` 命令在第 4.5 节「前置验证清单」中加载本文件，按当前任务的描述与涉及文件类型，匹配触发标签子集，逐项执行检查。每项检查独立产出 `[PASS] / [WARN] / [ERROR]` 之一，由 agent 汇总到初始化报告。

**设计原则：**

- **非阻断（D2 决策）**：即使 ≥1 项 ERROR，agent 仅醒目提示「建议先修复后继续」，不强制 stop /van 流程
- **按需触发（D4 决策）**：避免每次 /van 都跑完整 4 项（curl 5s 超时叠加）
- **零硬编码（D1+SR1 决策）**：禁止任何具体 LAN IP / port 出现在本文件或被调脚本

## §2 检查项总览表

| ID | 名称 | 触发标签 | 命令 | 失败级别 |
|---|---|---|---|---|
| C1 | vcpkg lock owner 健康 | `always` | inline `stat` | **ERROR** |
| C2 | DB / 外部服务可达性 | `task-tags: pg, redis, docker, integration-test` 或修改 `docker-compose*.yml` | inline `docker info` + `pg_isready` + `redis-cli ping` | **WARN** |
| C3 | CMake `BUILD_TESTS=ON` 提示 | `task-tags: c++, cmake, test, build, ctest` 或修改 `CMakeLists.txt` | inline `grep` build/CMakeCache.txt | **INFO** |
| C4 | Windows 代理 7890 可达性 | `task-tags: download, vcpkg, npm-install, fetch, network, dependency` | `bash scripts/check-windows-proxy.sh` | **WARN** |
| C5 | Cursor sandbox 约束扫描 | `always` | inline `grep` LAN IP / `powershell.exe` / `sudo` 字面量 | **WARN** |
| C6 | Memory bank 一致性 + 未提交残留 | `always` | inline `grep` activeContext.md 阶段字段 + `git status` 残留检查 | **WARN** |

## §3 各项详细规格

### C1 — vcpkg lock owner 健康

- **触发标签：** `always`
- **背景：** TASK-20260508-01 反复模式 P1 派生。vcpkg 用 sudo 误启过会让 `.vcpkg-root` 文件 owner 变成 root，后续 build 必崩。
- **命令：**

  ```bash
  if [[ -f /home/qihooz/vcpkg/.vcpkg-root ]]; then
      owner=$(stat -c '%U' /home/qihooz/vcpkg/.vcpkg-root)
      if [[ "$owner" != "$USER" && "$owner" != "$(id -un)" ]]; then
          echo "[ERROR] vcpkg lock owner=$owner, expected $USER"
          exit 2
      else
          echo "[PASS] vcpkg lock owner OK ($owner)"
      fi
  else
      echo "[WARN] vcpkg not initialized (run scripts/setup-dev.sh)"
      exit 1
  fi
  ```

- **失败级别：** **ERROR**（破坏会让后续 build 必崩）
- **修复建议：** `sudo chown -R "$USER:$USER" /home/qihooz/vcpkg`

### C2 — DB / 外部服务可达性

- **触发标签：** `task-tags: pg, redis, docker, integration-test` 或修改 `docker-compose*.yml`
- **背景：** TASK-20260507-01 反复模式 P2 派生。集成测试需要 docker / pg / redis；提前知道哪些不可达可以让 plan 阶段提前列出降级策略。
- **命令（按需逐个跑，全部超时 ≤2s）：**

  ```bash
  ok=0; warn=0
  if docker info >/dev/null 2>&1; then
      ok=$((ok+1)); echo "[PASS] docker daemon"
  else
      warn=$((warn+1)); echo "[WARN] docker daemon not reachable"
  fi
  if timeout 2 pg_isready -h 127.0.0.1 -p 5432 >/dev/null 2>&1; then
      ok=$((ok+1)); echo "[PASS] postgres :5432"
  else
      warn=$((warn+1)); echo "[WARN] postgres :5432 not reachable"
  fi
  if timeout 2 redis-cli -h 127.0.0.1 -p 6379 ping >/dev/null 2>&1; then
      ok=$((ok+1)); echo "[PASS] redis :6379"
  else
      warn=$((warn+1)); echo "[WARN] redis :6379 not reachable"
  fi
  [[ $warn -gt 0 ]] && exit 1 || exit 0
  ```

- **失败级别：** **WARN**（缺失只影响集成测试，不影响 build）
- **修复建议：** `docker compose -f docker-compose.test.yml up -d`

### C3 — CMake `BUILD_TESTS=ON` 提示

- **触发标签：** `task-tags: c++, cmake, test, build, ctest` 或修改 `CMakeLists.txt`
- **背景：** TASK-20260510-01 第 3 次出现的反复问题。新增 test target 后如果 build 目录是用 `-DBUILD_TESTS=OFF`（或未设）配的，新测试不会被 ctest 看到。
- **命令：**

  ```bash
  for d in build build-cp-on build-cp-pg; do
      cache="$d/CMakeCache.txt"
      if [[ -f "$cache" ]]; then
          if grep -q '^BUILD_TESTS:BOOL=ON' "$cache"; then
              echo "[PASS] $d BUILD_TESTS=ON"
          else
              echo "[INFO] $d BUILD_TESTS not ON; new test targets won't appear in ctest"
              echo "       fix: cmake -B $d -DBUILD_TESTS=ON"
          fi
      fi
  done
  exit 0
  ```

- **失败级别：** **INFO**（提示性，绝不阻断）
- **修复建议：** `cmake -B build -DBUILD_TESTS=ON`（或运行 `scripts/setup-dev.sh`）

### C4 — Windows 代理 7890 可达性

- **触发标签：** `task-tags: download, vcpkg, npm-install, fetch, network, dependency`
- **背景：** WSL2 内访问 Windows 主机代理（典型 LAN IP，端口 7890）。IP 可能漂移（笔记本切换网络），故脚本必须支持 env var 覆盖 + PowerShell 自动发现回落。
- **命令：**

  ```bash
  bash scripts/check-windows-proxy.sh           # 默认模式（sandbox-safe）
  bash scripts/check-windows-proxy.sh --full    # 深度模式（host shell）
  ```

- **失败级别：** **WARN**（缺失 → 外网下载慢，但 system proxy 仍可用）
- **修复建议：**
  1. 在 host shell 跑 `bash scripts/check-windows-proxy.sh --full` 自动发现 IP
  2. 持久化到 shell rc：`export WINDOWS_PROXY_HOST=<your_lan_proxy_host>:7890`
  3. **绝不**把具体 IP 写入受版本控制的文件（SR1）

### C5 — Cursor sandbox 约束扫描

- **触发标签：** `always`
- **背景：** TASK-20260512-01 SR1 + 反复模式派生。Cursor sandbox 5 维约束（C-S1 LAN 拦截 / C-S2 powershell.exe 不可用 / C-S3 sudo 拒绝 / C-S4 LAN 直连 / C-S5 受版本控制文件不得含具体 IP）。本检查在 /van 阶段提前提示开发者：本次任务计划改动的文件中是否含有违反约束的字面量。
- **命令：**

  ```bash
  warn=0
  # 1. 工作区扫描 — LAN IP 字面量
  if grep -rEnl '192\.168\.[0-9]+\.[0-9]+' \
        .cursor scripts tests/scripts tests/rules \
        2>/dev/null | grep -v '/archive/' | grep -v '/reflection/' | head -1; then
      warn=$((warn+1))
      echo "[WARN] LAN IP literal found in version-controlled files (SR1)"
  fi
  # 2. powershell.exe 调用（C-S2 sandbox 互操作失败）
  if grep -rEn 'powershell\.exe' .cursor scripts 2>/dev/null | head -1; then
      warn=$((warn+1))
      echo "[WARN] powershell.exe call found; sandbox互操作会失败 (C-S2)"
  fi
  # 3. sudo 调用（C-S3）
  if grep -rEn '(^|\s)sudo\s+' .cursor scripts 2>/dev/null \
        | grep -v 'modeline' | grep -v '#' | head -1; then
      warn=$((warn+1))
      echo "[WARN] sudo call found; sandbox 会被拒绝 (C-S3)"
  fi
  [[ $warn -gt 0 ]] && exit 1 || { echo "[PASS] sandbox constraints clean"; exit 0; }
  ```

- **失败级别：** **WARN**（违反约束在 build 阶段才会暴露问题，但 plan 期改正成本最低）
- **修复建议：**
  1. LAN IP → 用 `<your_lan_proxy_host>` 等占位符 + 文档说明从 env 读取
  2. `powershell.exe` 调用 → 拆到 `--full` 模式由 host shell 执行（参见 `scripts/check-windows-proxy.sh` 双模式）
  3. `sudo` 调用 → 同上拆到 host shell

### C6 — Memory bank 一致性 + 未提交残留

- **触发标签：** `always`
- **背景：** 多次任务发现 `/van` 启动时仍有上一任务的 reflection / archive 文档未 commit（`/reflect` 或 `/archive` 阶段写盘但忘记 `chore(workflow): commit residual artifacts`）→ 新任务的 commit 历史会污染。同时 `activeContext.md` 阶段字段如果未由上一任务的 `/archive` 重置为「空闲」，本任务的状态机会错乱。
- **命令：**

  ```bash
  warn=0
  # 1. activeContext 阶段字段一致性
  if [[ -f memory-bank/activeContext.md ]]; then
      stage=$(grep -E '^\*\*当前阶段：\*\*' memory-bank/activeContext.md | head -1 \
              | sed 's/.*当前阶段：\*\*\s*//' | tr -d ' \n')
      case "$stage" in
          空闲|初始化|规划中|设计中|构建中|回顾中|归档中) ;;
          *) warn=$((warn+1)); echo "[WARN] activeContext stage='$stage' (unknown)" ;;
      esac
  else
      warn=$((warn+1)); echo "[WARN] memory-bank/activeContext.md missing"
  fi
  # 2. 未提交的 reflection / archive 文档（上一任务 /archive 漏 commit）
  residual=$(git status --porcelain 2>/dev/null \
      | grep -E '^\?\?|^ M' \
      | grep -E 'memory-bank/(reflection|archive)/' || true)
  if [[ -n "$residual" ]]; then
      warn=$((warn+1))
      echo "[WARN] residual untracked workflow artifacts:"
      echo "$residual" | head -3
      echo "       (run: chore(workflow): commit residual artifacts from previous task)"
  fi
  [[ $warn -gt 0 ]] && exit 1 || { echo "[PASS] memory bank consistent + no residuals"; exit 0; }
  ```

- **失败级别：** **WARN**（不阻断启动，但提醒开发者上一任务可能未完成）
- **修复建议：**
  1. activeContext 阶段未知 → 检查上一任务是否漏 `/archive`；手动改回 `空闲`
  2. 残留 reflection / archive → `git add` + `git commit -m 'chore(workflow): commit residual artifacts from previous task'`

## §4 汇总报告格式

Cursor agent 在 §4.5 步骤完成所有触发项后，按下面格式合并到初始化报告：

```markdown
**环境检查（按 `.cursor/rules/workflow/van.md`）：**
- ✅ PASS：C1 vcpkg lock owner / C3 BUILD_TESTS=ON
- ⚠️ WARN：C4 Windows 代理 7890 不可达
- ❌ ERROR：（无）
```

≥1 项 ERROR 时，agent 应在报告显著位置追加：

> **建议先修复 ERROR 项后再继续。** 你也可以选择忽略并直接 `/plan`。

## §5 扩展指南

添加新检查项时遵循：

1. 在 §2 总览表追加一行：ID（按字母数字递增）/ 名称 / 触发标签 / 命令 / 失败级别
2. 在 §3 加详细规格小节（4 元组完整：触发标签 + 命令 + 失败级别 + 修复建议）
3. 失败级别选择：
   - **ERROR**：当此问题不修复，后续 /build 阶段会**必然**失败（如工具链权限错配）
   - **WARN**：影响开发体验或集成测试，但不阻断核心流程
   - **INFO**：纯提示，无任何阻断
4. 触发标签命名遵循 `task-tags: a, b, c` 格式（小写、英文、逗号分隔）
5. 不论级别，命令本身必须 ≤5s（用 `timeout` / `--max-time` 强制）
6. 命令中**绝不**出现具体 IP / 端口字面量（SR1），用 `<placeholder>` 占位
7. 添加后跑 `bash tests/rules/test-workflow-van-md.sh` 形式校验
