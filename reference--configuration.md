# Configuration

## Environment variables

### Required (basic operation)

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key (default provider) |

### Optional integrations

| Variable | Description |
|---|---|
| `FLEET_PI_CHAT_DATABASE_URL` | Neon Postgres URL for session mirroring |
| `BETTER_AUTH_SECRET` | Auth secret for multi-user deployments |
| `FLEET_PI_AUTH_DATABASE_URL` | Auth database URL |
| `DAYTONA_API_KEY` | Daytona API key for sandbox provisioning |
| `DAYTONA_TARGET` | Daytona target region |
| `DAYTONA_API_URL` | Daytona API endpoint |
| `AWS_REGION` | AWS region for Bedrock (default: us-east-1) |
| `FLEET_PI_RUNTIME_TTL_MS` | Pi runtime TTL in milliseconds (default: 600000) |

### Vercel deployment

| Variable | Description |
|---|---|
| `VERCEL` | Set to "1" on Vercel |
| `BETTER_AUTH_URL` | Deployment URL |
| `BETTER_AUTH_TRUSTED_ORIGINS` | Allowed CORS origins |
| `FLEET_PI_DEPLOYMENT_TRUST_ZONE` | Controls auth enforcement |

## Pi settings

Settings are persisted in `.pi/settings.json` and editable through the Settings dialog in the UI. Supported overrides include:

- Default provider, model, and thinking level
- `enabledModels` for model allowlisting
- Compaction and retry settings
- Steering and follow-up mode
- Resource paths and skill slash commands
