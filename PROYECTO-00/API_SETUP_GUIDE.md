# API Credentials Setup Guide

### [2025-09-07] API-driven Workflow Patch
- Used n8n API to patch validation logic and fix webhook response.
- Environment is now stable for further CRM automation.

## 0. n8n API Setup and Usage

### Generate n8n API Key:
1. Open n8n at http://localhost:5678
2. Click your user profile (top right)
3. Go to "Settings" → "API Keys"
4. Click "Create API Key"
5. Copy the generated key (starts with `eyJ...`)

### n8n API Authentication:
All n8n API requests require the `X-N8N-API-KEY` header:
```bash
curl -H "X-N8N-API-KEY: your_api_key_here" "http://localhost:5678/api/v1/workflows"
```

### Common n8n API Operations:

#### List All Workflows:
```bash
curl -s -H "X-N8N-API-KEY: your_key" "http://localhost:5678/api/v1/workflows"
```

#### Get Specific Workflow:
```bash
curl -s -H "X-N8N-API-KEY: your_key" "http://localhost:5678/api/v1/workflows/WORKFLOW_ID"
```

#### Update Workflow (Patch Logic):
```bash
curl -X PUT "http://localhost:5678/api/v1/workflows/WORKFLOW_ID" \
  -H "Content-Type: application/json" \
  -H "X-N8N-API-KEY: your_key" \
  --data-binary @workflow.json
```

#### Test Webhook Directly:
```bash
curl -v -X POST "http://localhost:5678/webhook/crm-lead" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test", "email": "test@example.com"}'
```

### Workflow Management via API:
- **Download workflows** for backup/version control
- **Patch validation logic** without UI interaction
- **Bulk update workflows** across environments
- **Automate deployment** of workflow changes

### API Limitations Encountered:
- `/execute` endpoint not available in all n8n versions
- Workflow `active` property is read-only via API
- Some node parameters require specific formatting
- Webhook registration requires workflow activation

## 1. OpenAI (ChatGPT) Setup

### Get API Key:
1. Go to https://platform.openai.com/api-keys
2. Sign in or create account
3. Click "Create new secret key"
4. Copy the key (starts with `sk-`)

### Add to n8n:
1. Open n8n at http://localhost:5678
2. Go to Settings → Credentials
3. Click "Add Credential"
4. Select "OpenAI"
5. Enter your API key
6. Test connection

## 2. HighLevel CRM Setup

### Get API Key:
1. Login to your HighLevel account
2. Go to Settings → Integrations → API
3. Create new API key
4. Copy the API key

### Get Location ID:
1. In HighLevel, go to Settings → Company
2. Copy your Location ID

### Add to n8n:
1. In n8n Settings → Credentials
2. Click "Add Credential"
3. Select "HighLevel"
4. Enter API key and Location ID
5. Test connection

## 3. Import Workflow to n8n

### Steps:
1. Open n8n dashboard
2. Click "Import from File"
3. Select `workflows/crm-lead-workflow.json`
4. Assign credentials to nodes:
   - OpenAI node → Your OpenAI credential
   - HighLevel nodes → Your HighLevel credential
5. Save workflow
6. Activate workflow

## 4. Test the Integration

### Using Test Form:
1. Open `test-form.html` in browser
2. Update WEBHOOK_URL in the form to your n8n webhook URL
3. Fill out and submit form
4. Check n8n execution log
5. Verify contact created in HighLevel

### Webhook URL Format:
```
http://localhost:5678/webhook/crm-lead
```

## 5. Troubleshooting

### Common Issues:
- **401 Unauthorized**: Check API keys are correct
- **Webhook not triggering**: Verify webhook URL and method (POST)
- **Validation errors**: Check required fields in form
- **HighLevel errors**: Verify Location ID and permissions

### Debug Steps:
1. Check n8n execution logs
2. Test each node individually
3. Verify API credentials
4. Check network connectivity

## 6. Production Deployment

### Security Considerations:
- Use environment variables for API keys
- Enable HTTPS for webhooks
- Add rate limiting
- Implement proper error logging

### Monitoring:
- Set up execution monitoring in n8n
- Monitor API usage limits
- Track success/failure rates
- Monitor HighLevel contact creation
