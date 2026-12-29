【p18897 [客户代发] B5 重构迁移·Django + Postgres·困难·#09884】solver workspace / 2026-12-30（v4）

# grantbook —— 社区基金会捐赠与拨款台账（重构迁移题）· 做题者工作区

这是 ClawHunt 任务 #18897 的**做题者初始工作区**（干净版本）：`TASK.md`（唯一契约）+ 半成品
Django 项目 + 旧 SQLite 现场 + 只读判分器 + 离线依赖。参考解、规避样本和判分证据**不在本仓库**
（它们属于单独的 solution 包，只提供给买家/审核方，不会发给做题者）。

全部数据为合成（SEED=20261225），代码为原创，许可见 `LICENSE`（MIT）。

> v4（订单消息 #6182）：基线共享 `ledger/util.py` 的 `iso_z` / `local_period` / `local_date_str`
> 与 CSV「发生日期」已改为显式四位年份格式化（跨平台；`0001-01-01T00:00:00Z` 不会写成
> `1-01-01T00:00:00Z`），`verifier/test_07_bounds.py` 的 e4 增加年 1 CSV 日期四位断言；
> 用例仍为 7 文件 32 例。契约见 `TASK.md` §3/§4/§8。

## 你拿到什么

```
TASK.md                 做题者契约（11 节：环境/模型/HTTP 契约/校验幂等关账/迁移/性能/判分/基线缺陷/边界/来源）
LICENSE                 MIT 全文
manage.py               Django 入口
grantbook/              项目配置（settings/urls/wsgi；JSON 400/404/500 处理器）
ledger/                 目标应用：models（含 0002 迁移）、views、services、importer、middleware、util、
                        management command migrate_legacy
legacy/                 旧 SQLite 生成器 seed_legacy.py（SEED=20261225）+ 旧单体 legacy_site/（只读对照）
verifier/               只读判分器：run.sh / harness.py / conftest.py / 7 个测试文件（32 例）
vendor/wheels/          12 个离线 wheel（Python 3.13 win_amd64）+ licenses/ 随附许可文件
requirements.txt        Django 5.1.15 / psycopg[binary] 3.3.11 / tzdata 2026.6 / pytest 9.2.0
```

`ledger/views.py`、`ledger/services.py`、`ledger/importer.py` 是带 D1–D8 缺陷的半成品（见 `TASK.md` §9）；
把它们修好并按 `TASK.md` §4/§5 补齐极值契约，让 `verifier/` 的 32 例全部通过。
`verifier/` 与 `legacy/` 是只读判分资产，请勿修改。

## 环境

| 组件 | 版本 |
|---|---|
| Python | 3.13.14（`vendor/wheels` 按 cp313 win_amd64 准备） |
| Django | 5.1.15 |
| psycopg | 3.3.11（psycopg[binary]） |
| pytest | 9.2.0 |
| tzdata | 2026.6 |
| PostgreSQL | 17.6 @ `127.0.0.1:5433`，库 `grantbook`（本地开发口令 `clawhunt123`，非真实凭证） |

- **Python 3.13.x**：全新克隆可完全离线安装依赖：
  `python -m pip install --no-index --find-links vendor/wheels -r requirements.txt`
  （实测 rc=0，导入 Django 5.1.15 / psycopg 3.3.11 / pytest 9.2.0 成功）。
- **其它 Python 版本**（本机 `python` 为 3.10.11 时）：`psycopg_binary` wheel 是 cp313，离线安装不匹配，
  `verifier/run.sh` 会自动回退在线 `pip install -r requirements.txt`（需联网）。
- 唯一服务依赖是 PostgreSQL 17.6 在 5433 端口；不需要 Redis、消息队列或前端。

## 跑判分

- 入口：`verifier/run.sh`（bash；没有可用 `.venv` 时自动建环境并安装依赖，见上）。
- 也可直接用已有虚拟环境：

```
python -m pytest verifier/test_01_migration.py verifier/test_02_contract.py \
  verifier/test_03_business.py verifier/test_04_concurrency.py \
  verifier/test_05_perf.py verifier/test_06_guards.py verifier/test_07_bounds.py \
  -v -p no:cacheprovider
```

- `verifier/harness.py` 每次会话自动：重建 `grantbook` 库 → 运行 `legacy/seed_legacy.py` →
  `manage.py migrate --noinput` → `manage.py migrate_legacy` → 起 8228（并发用例再起 8229）→
  跑 7 个文件 32 例 → 停服。
- 32 个用例的覆盖与每个用例可单独运行的性质见 `TASK.md` §8；基线预期有红（见 `TASK.md` §9 的 D1–D8）。

## 版本与可复现性

- `TASK.md` 是唯一契约；判分完全由 `verifier/` 决定，不读仓库外的任何东西（除本地 PostgreSQL）。
- 全部数据合成，无真实个人/客户/凭证；旧库由 `legacy/seed_legacy.py` 确定性重建。
- 许可：`LICENSE`（MIT）。依赖的许可摘要见 `vendor/wheels/README.md`，全文在 `vendor/wheels/licenses/`。
