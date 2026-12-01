# 模拟回执丢失 / 超时退款的 curl 请求集

假设服务运行在 http://localhost:8000。

## 0. 健康检查与铸币

```bash
curl -s localhost:8000/health
curl -s -X POST localhost:8000/chains/chain-a/faucet \
  -H 'Content-Type: application/json' \
  -d '{"account":"alice","amount":1000}'
```

## 1. 去程发单：chain-a 锁定 100 TKA

```bash
curl -s -X POST localhost:8000/chains/chain-a/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","receiver":"bob","amount":100,
       "dest_chain":"chain-b","deadline_block":50}'
# 记下返回的 order_id，例如 ord-xxxx，导出为 shell 变量：
OID=ord-xxxx
```

## 2. 收款链收单：chain-b 铸造 100 TKB

```bash
curl -s -X POST localhost:8000/chains/chain-b/receive \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID\",\"sender\":\"alice\",\"receiver\":\"bob\",
       \"src_chain\":\"chain-a\",\"amount\":100,\"deadline_block\":50}"
curl -s localhost:8000/chains/chain-b/accounts/bob   # => 100
```

## 3. ★ 模拟回执丢失：不调用 /receipts，两链照常推进并继续发单 ★

```bash
curl -s -X POST 'localhost:8000/chains/chain-a/blocks/advance?steps=7'
curl -s -X POST 'localhost:8000/chains/chain-b/blocks/advance?steps=9'

# 期间再发一单，证明业务不中断
curl -s -X POST localhost:8000/chains/chain-a/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","receiver":"bob","amount":20,
       "dest_chain":"chain-b","deadline_block":80}'
```

## 4. 补送迟到的回执，再重送一次（第二次只返回 duplicate）

```bash
curl -s -X POST localhost:8000/chains/chain-a/receipts \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID\",\"dest_chain\":\"chain-b\",\"status\":\"delivered\"}"

curl -s -X POST localhost:8000/chains/chain-a/receipts \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID\",\"dest_chain\":\"chain-b\",\"status\":\"delivered\"}"
# => {"status":"duplicate","already_recorded":true,...}
```

## 5. 到账后兑回：chain-b 销毁 TKB，chain-a 解锁 TKA

```bash
curl -s -X POST localhost:8000/chains/chain-b/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"bob","receiver":"alice","amount":100,
       "dest_chain":"chain-a","deadline_block":90}'   # action=burned
# 用返回的新 order_id 在 chain-a 收单 => action=unlocked
```

## 6. 超时退款全流程（收单消息丢失场景）

```bash
# 6.1 发单锁定 55 TKA
RESP=$(curl -s -X POST localhost:8000/chains/chain-a/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","receiver":"carol","amount":55,
       "dest_chain":"chain-b","deadline_block":30}')
OID2=$(echo "$RESP" | python3 -c 'import sys,json;print(json.load(sys.stdin)["order_id"])')

# 6.2 收款链登记截止块（收单请求永远丢失时仍能开证明）
curl -s -X POST localhost:8000/chains/chain-b/orders/register \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID2\",\"deadline_block\":30}"

# 6.3 截止块之前开证明 -> 409 deadline_not_reached；无证明退款 -> 422
curl -s -X POST localhost:8000/chains/chain-b/attestations/non-arrival \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID2\",\"dest_chain\":\"chain-b\"}"
curl -s -X POST localhost:8000/chains/chain-a/refunds \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID2\",\"non_arrival_proof\":{}}"

# 6.4 推进 chain-b 越过截止块，出具未到账证明
curl -s -X POST 'localhost:8000/chains/chain-b/blocks/advance?steps=40'
PROOF=$(curl -s -X POST localhost:8000/chains/chain-b/attestations/non-arrival \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID2\",\"dest_chain\":\"chain-b\"}")

# 6.5 凭证明在 chain-a 退款；重放只返回 duplicate，不会二次入账
curl -s -X POST localhost:8000/chains/chain-a/refunds \
  -H 'Content-Type: application/json' \
  -d "$(python3 -c "import json,sys;print(json.dumps({'order_id':'$OID2','non_arrival_proof':json.loads(sys.argv[1])}))" "$PROOF")"
curl -s localhost:8000/chains/chain-a/accounts/alice
```

## 7. 查两端余额、单据进度与守恒审计

```bash
curl -s localhost:8000/chains/chain-a/audit
curl -s localhost:8000/chains/chain-b/audit
curl -s localhost:8000/chains/chain-a/orders/$OID
curl -s localhost:8000/chains/chain-b/orders/$OID
```

## 8. 超时退币的两种顺序（拒收回执 / 未到账证明，先到先生效）

同一笔款只退一次：先办的一条决定单据终态，后到的一条按原接口格式
返回 `already_refunded`，不会二次入账。

### 8a. 顺序一：拒收回执先退（终态 rejected）

```bash
# 发单锁定 60 TKA，截止块 60
RESP=$(curl -s -X POST localhost:8000/chains/chain-a/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","receiver":"dave","amount":60,
       "dest_chain":"chain-b","deadline_block":60}')
OID3=$(echo "$RESP" | python3 -c 'import sys,json;print(json.load(sys.stdin)["order_id"])')

# 收款链越过截止块后才收到单 -> 拒收，不铸币
curl -s -X POST 'localhost:8000/chains/chain-b/blocks/advance?steps=61'
curl -s -X POST localhost:8000/chains/chain-b/receive \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID3\",\"sender\":\"alice\",\"receiver\":\"dave\",
       \"src_chain\":\"chain-a\",\"amount\":60,\"deadline_block\":60}"
# => {"status":"rejected","action":"rejected_past_deadline",...}

# 拒收回执先送回发款链 -> 退币，终态 rejected
curl -s -X POST localhost:8000/chains/chain-a/receipts \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID3\",\"dest_chain\":\"chain-b\",\"status\":\"rejected\"}"
# => {"receipt_status":"rejected","order_status":"rejected",...}

# 拒收记录不影响开证：收款链照常出具未到账证明
PROOF3=$(curl -s -X POST localhost:8000/chains/chain-b/attestations/non-arrival \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID3\",\"dest_chain\":\"chain-b\"}")

# 后到的有效退款请求：按原接口格式告知款已退，不重复入账
curl -s -X POST localhost:8000/chains/chain-a/refunds \
  -H 'Content-Type: application/json' \
  -d "$(python3 -c "import json,sys;print(json.dumps({'order_id':'$OID3','non_arrival_proof':json.loads(sys.argv[1])}))" "$PROOF3")"
# => {"status":"already_refunded","order_status":"rejected","refunded_amount":60,...}
```

### 8b. 顺序二：证明先退（终态 refunded）

```bash
# 发单锁定 70 TKA，截止块 70，并先在收款链登记截止块
RESP=$(curl -s -X POST localhost:8000/chains/chain-a/orders \
  -H 'Content-Type: application/json' \
  -d '{"sender":"alice","receiver":"erin","amount":70,
       "dest_chain":"chain-b","deadline_block":70}')
OID4=$(echo "$RESP" | python3 -c 'import sys,json;print(json.load(sys.stdin)["order_id"])')
curl -s -X POST localhost:8000/chains/chain-b/orders/register \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID4\",\"deadline_block\":70}"

# 越过截止块后开未到账证明，凭证明先退币 -> 终态 refunded
curl -s -X POST 'localhost:8000/chains/chain-b/blocks/advance?steps=71'
PROOF4=$(curl -s -X POST localhost:8000/chains/chain-b/attestations/non-arrival \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID4\",\"dest_chain\":\"chain-b\"}")
curl -s -X POST localhost:8000/chains/chain-a/refunds \
  -H 'Content-Type: application/json' \
  -d "$(python3 -c "import json,sys;print(json.dumps({'order_id':'$OID4','non_arrival_proof':json.loads(sys.argv[1])}))" "$PROOF4")"
# => {"status":"refunded","refunded_amount":70,...}

# 迟到的收单补到仍被拒（原证明依然有效，上面已用它完成退款）
curl -s -X POST localhost:8000/chains/chain-b/receive \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID4\",\"sender\":\"alice\",\"receiver\":\"erin\",
       \"src_chain\":\"chain-a\",\"amount\":70,\"deadline_block\":70}"
# => {"status":"rejected",...}

# 后到的拒收回执：按原接口格式告知款已退，不重复入账
curl -s -X POST localhost:8000/chains/chain-a/receipts \
  -H 'Content-Type: application/json' \
  -d "{\"order_id\":\"$OID4\",\"dest_chain\":\"chain-b\",\"status\":\"rejected\"}"
# => {"receipt_status":"rejected","order_status":"refunded","already_refunded":true,...}
```

以上补送在服务重启（SQLite 卷保留）后行为相同；旧卷中已退的单
重送回执/退款请求也得到同样的应答，无需收款链重出凭据。
