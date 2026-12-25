# 逐题交卷回执

先更新考试服务，再更新考生端。以下接口都以 `/api/campaigns/{cid}` 为前缀。

考生端带 `X-Session-Token` 请求 `GET /sessions/{sid}/receipt`。主库按批次、会话和凭证校验，响应禁止缓存。以下为两题中仅第二题正式收件的例子。

```json
{"campaign_id":"demo","session_id":"demo_session","status":"uploaded","received_slots":[1]}
```

题号从 0 开始。只有批次、会话匹配，状态为 `uploaded` 且包含本题号时，才能结束本题补传。旧整卷清洗件记为 `-1`。LAN 标记不推断已收题号，混合链路需另行验收。回执证明主库登记过该题，不校验本地与远端文件是否逐字节相同。

- `draft` 和 `voided` 的题号列表均为空。前者保留材料等待补传，后者明确作废。查不到会话、凭证失败、网络失败均不能据此判定作废。
- 热备查询回执返回 503。原有考生登录接口 `GET /exam/my_sessions` 仅在主库给每条记录增补 `received_slots`。缺少此字段时不能按整卷状态推断逐题收件。
- `POST /sessions` 携带 `X-Submission-Receipt: 1` 时主库 200 返回上例字段及旧版 `id`。旧调用保留原响应并增补 `received_slots`。409 的 `detail.code=already_uploaded` 附带同一回执，检查范围仍限于回执中的题号。其他 409 通过 GET 查询实际状态。
- 热备 POST 返回 202、`status=pending_sync`、`campaign_id`、`session_id` 和 `slot`。保留材料，重启后继续查询主库，直至对应题号收件或明确作废。

回归用例见 [主库与热备测试](../server/tests/test_m21_staging.py) 和 [逐题测试](../server/tests/test_m18_slot_upload.py)。运行前用隔离副本和新的 `ALE_THIC_DATA_DIR`，测试会创建和清理副本内的 `tests/test.db`。
