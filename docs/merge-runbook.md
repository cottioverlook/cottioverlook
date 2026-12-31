# 三仓合并执行单

仅在 Silva 明确批准三仓合并后执行。仅含下表快照，不含文档分支、开封部署或账号设置。若选择先修正文案，先在独立分支复核差异，更新下表后再执行。项目先行，主页最后，避免主页先指向尚未更新的演示。

| 顺序 | 仓库 | 旧 main（回退基线） | refactor/portfolio | 领先/落后 |
|---|---|---|---|---|
| 1 | cottioverlook/me1ody-ai-search | cad1216b99fac3dfbc78bb3c1961ec4cef929420 | 0302a166fca4d1aed9ebd925071d24a7190c1f71 | 3/0 |
| 2 | cottioverlook/JavaWeb-Travel-Project | 2b22777041c0bf7eb21c44ef38600ec939917ee5 | def491db31eb5f37c37788c70b6419802f2e895f | 4/0 |
| 3 | cottioverlook/cottioverlook | 6c96db365742775ed73c93ecab652cb8f35b9923 | 3fc5310283a609b2cda14b807242b658d145bc0f | 4/0 |

## 每仓操作

1. 在对应仓库的独立干净克隆核对 origin、分支保护、CI 与自动发布集成。若会触发部署、需付费、远端已变化或工作区有修改，停止。项目先在候选版本按下节预检，通过后才更新 main。
2. 在 PowerShell 中把表内完整 SHA 分别填入变量。每仓单独执行，禁止强推。若保护规则要求 PR，走审核流程，保留源分支并在合并前重新确认 SHA。

```powershell
$old = '<旧 main 完整 SHA>'
$new = '<候选完整 SHA>'
git fetch origin
if ($LASTEXITCODE -ne 0) { throw 'fetch failed' }
if ((git rev-parse origin/main) -ne $old -or (git rev-parse origin/refactor/portfolio) -ne $new) { throw 'head changed' }
git merge-base --is-ancestor $old $new
if ($LASTEXITCODE -ne 0) { throw 'not fast-forward' }
git diff --stat $old $new
```

3. 确认差异与预检后执行。保留 refactor/portfolio 和本地旧提交引用。

```powershell
git branch "backup/main-$old" $old
if ($LASTEXITCODE -ne 0) { throw 'backup failed' }
git push origin "${new}:refs/heads/main"
if ($LASTEXITCODE -ne 0) { throw 'push failed' }
git fetch origin
if ($LASTEXITCODE -ne 0 -or (git rev-parse origin/main) -ne $new -or (git rev-parse origin/refactor/portfolio) -ne $new) { throw 'verify remote' }
git switch --detach $new
```

4. 合并后按下列步骤复测，检查本次 SHA 的 CI。任一失败先停止后续仓库，保留日志。以下命令均从对应仓库根目录开始，每条失败即停。

## 1 · AI Search

按 README 使用独立虚拟环境与临时 SQLite 库。仅启用 Demo 和 hash，禁用真实服务密钥。先安装开发依赖。

```powershell
cd backend
.\venv\Scripts\python.exe -m pytest -q
.\venv\Scripts\python.exe scripts\evaluate_demo.py
.\venv\Scripts\python.exe -m compileall -q app scripts
cd ..\frontend
npm ci
npm run build
```

- [ ] 按 README 分终端启动 8000 和 5173，检查 /api/health、/api/ready。提问 RAG 示例，核对两条来源、引用、审计及私有历史隔离。确认 Demo 提示与截图一致。

## 2 · JavaWeb Travel

仅用独立空 MySQL 演示库和临时凭据，按 README 配好种子与模拟支付，禁止使用业务库。先备份演示库，启动初始化可能刷新数据。

```powershell
cd ctrip_backend_0.1
.\mvnw.cmd test
cd ..\ctrip-clone
npm ci
npm run build
```

- [ ] 按 README 启动后端和 Vite。用不同酒店订单验证待付取消、模拟付款后退款、重复取消拒绝，刷新后核对状态。
- [ ] 按 tests/tickets.cjs 文件头准备 playwright-core、EXE、VITE_PORT、FLIGHT_DATE 和 TRAIN_DATE，在 ctrip-clone 执行 `node tests/tickets.cjs`。日期来自演示库，核对机票和火车票、同源模拟支付回跳。不得进入真实支付。

## 3 · 个人主页

- [ ] 执行 `git diff --check $old $new`，检查 README、横幅和两份文档的差异。
- [ ] 从 GitHub 个人页用未登录窗口核对横幅、两个项目卡片、技能分组。桌面和手机宽度各看深浅主题，逐一打开 9 个链接。核对项目 README 的流程图与 5 张截图。

## 回滚

- [ ] 停止后续仓库。跨仓联动时先回退主页，再按相反顺序处理受影响的项目。记录故障、旧 SHA 和实际合入 SHA；不删除分支，不重置远程 main。
- [ ] 快进合并后从最新 origin/main 建回退分支。用 `git log --oneline --first-parent "$old..$new"` 核对范围，确认线性且没有合并提交后执行下列命令。遇冲突停止并用 `git revert --abort` 撤销进行中的回退，单独审查。若通过 PR squash，仅 revert 实际 squash 提交；双亲合并先核实第一父提交再用 `git revert -m 1 <合并提交>`。
```powershell
git fetch origin
git switch -c "revert/portfolio-$new" origin/main
git revert --no-commit "$old..$new"
git diff --cached --stat
git commit -m "Revert portfolio changes after verification failure"
```
- [ ] 复测后推送回退分支，通过 PR 审核，保留后续无关提交。代码回退不会恢复数据库。隔离库如需还原，先留存当前副本再按备份验证。
