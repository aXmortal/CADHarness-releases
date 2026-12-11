# 插件展览馆索引（GitHub 版）

2026-12-11 起，展览馆索引从公司内网共享盘迁到**本仓库**：

```text
market/hall/
  index.json                 # cadh-market/1 索引（默认空索引）
  bundles/<pkg>-<ver>.zip    # 插件包（cadh hall publish 写入）
  skills/<name>-<ver>.zip    # 技能包
  docs/<name>.md             # 详情页正文（可选）
  icons/<name>.<ext>         # 图标（可选）
```

## 发布流程

```powershell
# 1) 打包（或直接用目录）
.\.venv\Scripts\python.exe tools\cadh.py hall pack skills\repair-quilt --category repair

# 2) 写进仓库索引（默认目标就是 market/hall）
.\.venv\Scripts\python.exe tools\cadh.py hall publish skills\repair-quilt --category repair

# 3) 审核（可选）
.\.venv\Scripts\python.exe tools\cadh.py hall review repair-quilt@0.1.0 --by lead --note "结构/权限检查通过"

# 4) 提交源码仓（发行包快照）+ 同步到公开资产仓（在线渠道）
git add market/hall && git commit -m "hall: publish repair-quilt 0.1.0" && git push
powershell -ExecutionPolicy Bypass -File tools\hall_sync_github.ps1
```

在线渠道地址（客户端默认）：

```text
https://raw.githubusercontent.com/aXmortal/CADHarness-releases/main/hall/index.json
```

## 客户端怎么读到它

- 开发机：`shell` 从仓库根启动，插件默认读 `market/hall/index.json`。
- 打包版：`packaging/build.ps1` 把整个 `market/` 复制进 `packaging/dist/CADHarness/`，
  安装后同样按相对路径读取。
- 需要临时换源（例如本地测试另一份索引）时设 `CADH_HALL_INDEX=<绝对路径>`。

私有仓库不提供匿名 `raw.githubusercontent.com` 访问，所以不再让客户端实时拉
GitHub 索引；索引随发行包快照更新。将来若要「不发版也能更新插件」，再补
HTTPS 索引 + 令牌（见 `docs/PLAN-ONLINE-CHANNELS.md`）。
