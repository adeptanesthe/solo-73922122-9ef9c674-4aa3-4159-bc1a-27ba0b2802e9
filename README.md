# 双链单桥离线 API（FastAPI + 双 SQLite 合成账本）

一个进程内托管两条相互独立的合成链（`chain-a` 原币 TKA / `chain-b` 映射币 TKB），
每条链各有一个 SQLite 账本文件。跨链消息（收单、回执）全部通过 HTTP 显式中继，
因此**消息丢失不会卡住任何一条链**：两边都能继续发单、推进块高，消息随时可以
补送，且所有中继接口幂等、状态持久化、重启后可恢复。

## 业务规则

| 方向 | 发款侧动作 | 收款侧动作 |
| --- | --- | --- |
| chain-a → chain-b（去程） | **锁定**原币 TKA | **铸造**等量映射币 TKB |
| chain-b → chain-a（回程） | **销毁**映射币 TKB | **解锁**等量原币 TKA |

- 金额必须是**正整数**（`StrictInt`，拒绝 0、负数、小数、数字字符串）。
- 每单携带收款链 `deadline_block`：收款链当前块高 > 截止块时，**首次收款被拒绝**
  （不铸造/不解锁）；块高恰好等于截止块仍可收款。
- 到账资产立即可用于下一笔发单（收到的 TKB 可直接烧掉发起回程）。
- 回执丢失：两链仍可各自发单、推进块高；回执可延迟补送。
- 超时退款：发款侧必须先拿到收款链在截止块之后出具的**未到账证明**，
  验证通过后才退回锁定资产；无证明或篡改证明一律拒绝。
  - 收款链只对**实际到账**（`delivered`）的单拒绝开证；超时**拒收记录**
    不影响开证（资金本就未到账）。
  - 证明开出后，迟到的收单补到仍被拒，**原证明继续有效**。
  - **拒收回执与未到账证明都是有效退币凭据**：先处理的一条决定单据终态
    （`rejected` 或 `refunded`），同一笔款只退一次；后到的有效请求按原接口
    格式返回 `already_refunded` 应答（HTTP 200），不重复入账，服务重启后
    补送行为相同（含旧 SQLite 卷中已退的单，无需收款链重出凭据）。
- 重放保护：`dedup_events` 表按 `(链, 事件类型, 单号)` 去重，收单/回执/退款
  重送只入账一次，重启后依然有效。

## 订单状态机

发款侧 outbox：`locked → completed`（送达回执）/ `rejected`（拒收回执，资产退回）
/ `refunded`（凭未到账证明退款）。退币竞速时先办的一条决定终态，后到的一条
返回 `already_refunded` 应答且不改变终态。
收款侧 inbox：`delivered` 或 `rejected`（终态，只记一次）。

## 启动（Docker Compose）

```bash
docker compose up --build
# 服务: http://localhost:8000  文档: http://localhost:8000/docs
# SQLite 数据保存在命名卷 bridge-data -> 容器内 /data
```

本地（无 Docker）：

```bash
pip install -r requirements.txt
BRIDGE_DATA_DIR=./data uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## API 一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/health` | 两链信息与当前块高 |
| POST | `/chains/{chain}/faucet` | 测试铸币（仅 chain-a 原币） |
| GET | `/chains/{chain}/accounts/{account}` | 查余额 |
| POST | `/chains/{chain}/blocks/advance?steps=n` | 推进该链块高（两链独立） |
| POST | `/chains/{chain}/orders` | 发单（锁定原币 / 销毁映射币），201 |
| POST | `/chains/{chain}/receive` | 中继首次收单（铸映射币 / 解锁原币，幂等） |
| POST | `/chains/{chain}/receipts` | 中继回执（幂等） |
| POST | `/chains/{chain}/orders/register` | 向收款链登记单号截止块（消息全丢时用于开证明） |
| POST | `/chains/{chain}/attestations/non-arrival` | 收款链过截止块后出具未到账证明 |
| POST | `/chains/{chain}/refunds` | 发款侧凭证明退款（幂等） |
| GET | `/chains/{chain}/orders` / `/orders/{id}` | 单据列表/进度 |
| GET | `/chains/{chain}/audit` | 账本守恒自检 |

## 模拟回执丢失的请求

完整可运行脚本：`scripts/demo_lost_receipt.py`（先启动服务再运行）：

```bash
python scripts/demo_lost_receipt.py
```

手工 curl 版本见 `scripts/lost_receipt.http.md`。核心手法：正常发单+收单后
**故意不发回执**，继续推进两链块高并发送新单，最后补送回执并再重送一次，
观察第二次返回 `duplicate`、余额不发生变化。文档第 8 节另附**两种退币顺序**
（拒收回执先退 / 证明先退）的完整 curl 演示。

## 测试

```bash
pip install pytest httpx
python -m pytest -v
```

21 个用例覆盖：去程锁定/铸造、回程销毁/解锁、到账即可用、往返兑回守恒、
截止块边界、超时拒收、回执丢失下两链独立推进、收单/回执/退款幂等、
未到账证明的拒绝/出具/防伪、拒收记录不影响开证、证明开出后迟到收单被拒
原证明仍可用、两种退币顺序（回执先/证明先）的 `already_refunded` 应答与
单次退币、正整数校验、双端单据查询、重启后补送恢复（含已退款单的迟到
回执与重复退款请求）。
