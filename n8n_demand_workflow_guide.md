# n8n 工作流导入说明与测试 Payload

对应工作流文件：`n8n_demand_workflow.json`

## 一、 流程说明
```text
表单Webhook接收 (POST /webhook/car-camping-demand)
  → 标准化与去重 (按 contact + model + intent 去重，持久化在 workflow staticData)
  → 仅保留新需求 (过滤 duplicate / invalid)
  → 分类与生成回复草稿 (车载/露营 × C端/小批量定制/代理商，并强制 approved=false)
  → 人工确认开关 (IF approved === true)
      ├── false (默认) → 待人工确认草稿（拦截，不自动外发）
      └── true         → 发送回复（占位节点，正式上线后再替换为真实通知/邮件节点）
```

## 二、 导入 n8n 步骤
1. 打开你的 `InstaBox standard` 或 `Oracle oci-openbot` 上的 n8n 后台。
2. 点击右上角 **Workflows → Create Workflow**。
3. 在画布右上角菜单点击 **... → Import from File**，选择 `n8n_demand_workflow.json`。
4. 点开 **表单Webhook接收** 节点，复制 **Test URL**（调试用）或 **Production URL**（正式用）。
5. 点击 **Test workflow**，用下面的测试 Payload 发一次 `POST` 请求即可看到完整输出。
6. 确认无误后，再将 **发送回复（占位）** 节点替换为你实际要用的邮件/飞书/企业微信/Telegram 发送节点。

## 三、 测试 Payload（JSON）

```json
{
  "contact": "example_user@example.com",
  "model": "特斯拉 Model Y 2025 扶手箱",
  "pain_point": "夏天暴晒容易变形，急刹车水杯架会响",
  "intent": "想了解小批量定制 MOQ 报价",
  "qty": 50
}
```

### curl 测试命令示例（把 URL 换成你自己的 n8n Test URL）
```bash
curl -X POST "https://你的n8n域名/webhook-test/car-camping-demand" \
  -H "Content-Type: application/json" \
  -d '{
    "contact": "example_user@example.com",
    "model": "特斯拉 Model Y 2025 扶手箱",
    "pain_point": "夏天暴晒容易变形，急刹车水杯架会响",
    "intent": "想了解小批量定制 MOQ 报价",
    "qty": 50
  }'
```

### 预期结果
* **第 1 次请求**：`status` 为 `new`、`category` 为 `车载拓展配件`、`track` 为 `小批量定制报价`、`approved` 为 `false`，最终停在 **待人工确认草稿**（不会自动发送）。
* **连续发第 2 次相同请求**：`status` 为 `duplicate`，被 **仅保留新需求** 节点过滤。
