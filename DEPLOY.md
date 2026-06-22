# Vercel 上线说明

## 需要配置的环境变量

在 Vercel Project Settings -> Environment Variables 中添加：

```text
OPENAI_API_KEY=你的 OpenAI key
OPENAI_MODEL=gpt-4.1-mini
APP_PASSWORD=页面访问密码
API_TOKEN=外部系统调用 token
```

## 部署路径

1. 将当前项目推送到 GitHub 私有仓库。
2. 在 Vercel Dashboard 中 Import Project。
3. Framework Preset 选择 Other 或 Vercel 自动识别即可。
4. 设置上面的环境变量。
5. 部署 Preview。
6. 测试页面和 API。
7. 确认无误后 Promote to Production。

## 线上接口

- `GET /api/health`：健康检查，不需要密码。
- `GET /api/town-overview`：全镇概况，需要 `APP_PASSWORD`。
- `GET /api/residents`：居民列表，需要 `APP_PASSWORD`。
- `GET /api/residents/:id`：居民详情，需要 `APP_PASSWORD`。
- `POST /api/ask-resident`：单聊，需要 `APP_PASSWORD`。
- `POST /api/ask-town`：群聊，需要 `APP_PASSWORD`。
- `POST /api/brain/:resident_id`：外部系统调用居民大脑，需要 `API_TOKEN`。

## 外部调用示例

```bash
curl -X POST "https://your-project.vercel.app/api/brain/bushra_hot_60_pro" \
  -H "content-type: application/json" \
  -H "authorization: Bearer $API_TOKEN" \
  -d '{
    "question": "HOT 70 Pro 涨价 5000 PKR，她还会买吗？",
    "context": "可选业务上下文",
    "output_language": "zh"
  }'
```

默认响应不会返回分析过程。只有请求中传入 `"debug": true` 时，才会返回 `hidden_diagnostics`。

## 本地检查

```bash
npm run check
vercel dev
```

如果没有配置 `OPENAI_API_KEY`，问答接口会返回需要配置线上模型，不会生成本地规则化回答。
