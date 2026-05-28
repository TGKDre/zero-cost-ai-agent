# FreeLLMAPI + Hermes Agent: Zero-Cost AI Agent Setup

## 🚀 Introduction

Imagine running an AI agent with **1 billion tokens per month** access to top-tier models like GPT-4, Claude, Gemini, and Llama - all for **$0 per month**. This guide shows you how to set up exactly that using FreeLLMAPI and Hermes Agent.

## 💰 The Cost Breakdown

| Provider | Cost | Models Available |
|----------|------|------------------|
| FreeLLMAPI | $0 | 80+ free models |
| Hermes Agent | $0 | Open-source |
| Total Monthly Cost | **$0** | **1B+ tokens** |

## 📋 What You'll Get

- **80+ free models** from top providers
- **Single API endpoint** for all models
- **Hermes Agent** with advanced features
- **Zero monthly cost** - seriously, $0/month
- **Self-hosted** - full control over your data

## 🔧 Prerequisites

Before you start, make sure you have:

- Node.js (v16+)
- npm
- Git
- A machine with internet access

## 🏗️ Step 1: Install FreeLLMAPI

### Clone the Repository
```bash
git clone https://github.com/PawanOsman/FreeLLMAPI.git
cd FreeLLMAPI
```

### Install Dependencies
```bash
npm install
```

### Configure Environment Variables
```bash
cp .env.example .env
```

Edit `.env` file:
```env
PORT=3001
ENCRYPTION_KEY=your_random_encryption_key_here  # Generate with: openssl rand -base64 32
```

### Build and Start
```bash
npm run build
npm run start
```

### For Production (Linux)
```bash
npm install -g pm2
pm2 start server/dist/index.js --name freellmapi
pm2 save
pm2 startup
```

## 🤖 Step 2: Configure Hermes Agent

### Install Hermes Agent
```bash
pip install hermes-agent
```

### Configure Hermes
Edit `~/.hermes/config.yaml`:

```yaml
model:
  provider: custom
  base_url: http://localhost:3001/v1
  default: auto

custom_providers:
  FreeLLMAPI:
    base_url: http://localhost:3001/v1
    unified_api_key: YOUR_FREE_LLM_API_KEY
```

### Add API Keys
1. Open http://localhost:3001 in your browser
2. Add API keys for free providers:
   - Google: https://makersuite.google.com/app/apikey
   - Groq: https://console.groq.com/
   - Mistral: https://console.mistral.ai/
   - HuggingFace: https://huggingface.co/settings/tokens

3. Restart Hermes Agent to load the new configuration

## 🎯 Provider Guide

### Google Gemini
- **API Key**: https://makersuite.google.com/app/apikey
- **Free Tier**: 15 RPM, 1M tokens/day
- **Models**: gemini-1.5-flash, gemini-1.5-pro

### Groq
- **API Key**: https://console.groq.com/
- **Free Tier**: 30 RPM, 14K tokens/day
- **Models**: llama-3.1-70b, mixtral-8x7b

### Mistral AI
- **API Key**: https://console.mistral.ai/
- **Free Tier**: 10 RPM, 1K tokens/day
- **Models**: mistral-7b-instruct, mixtral-8x22b

### HuggingFace
- **API Key**: https://huggingface.co/settings/tokens
- **Free Tier**: Rate limited
- **Models**: 1000+ open-source models

## 📊 Model Performance

| Model | Provider | Context | Quality |
|-------|----------|---------|---------|
| GPT-4 | Groq | 128K | ⭐⭐⭐⭐⭐ |
| Claude | HuggingFace | 200K | ⭐⭐⭐⭐⭐ |
| Gemini | Google | 2M | ⭐⭐⭐⭐⭐ |
| Llama | Groq | 128K | ⭐⭐⭐⭐ |

## 🔍 Troubleshooting

### Common Issues

**Issue**: "Connection refused" when accessing FreeLLMAPI
```bash
# Check if FreeLLMAPI is running
ps aux | grep freellmapi
```

**Issue**: "NOT_AUTHENTICATED" error
1. Verify API keys are added to FreeLLMAPI dashboard
2. Check API key validity and expiration

**Issue**: Models not showing in Hermes
1. Refresh FreeLLMAPI model cache
2. Check API rate limits

## 🔐 Security Best Practices

1. **Never expose** FreeLLMAPI to public internet
2. **Use HTTPS** if accessing remotely
3. **Rotate API keys** regularly
4. **Monitor usage** to detect abuse

## 🚀 Advanced Features

### Provider Routing
```yaml
model:
  provider: custom
  base_url: http://localhost:3001/v1
  default: auto
  routing:
    priority: ["google", "groq", "mistral"]
    fallback: "google"
```

### Rate Limiting
```yaml
custom_providers:
  FreeLLMAPI:
    base_url: http://localhost:3001/v1
    rate_limit: 100  # requests per minute
```

## 📈 Performance Optimization

### Caching
Enable model caching in FreeLLMAPI:
```env
CACHE_ENABLED=true
CACHE_TTL=3600
```

### Load Balancing
Multiple FreeLLMAPI instances:
```yaml
custom_providers:
  FreeLLMAPI_1:
    base_url: http://localhost:3001/v1
  FreeLLMAPI_2:
    base_url: http://localhost:3002/v1
```

## 🎉 Conclusion

You now have a fully functional AI agent that:
- ✅ Costs $0/month
- ✅ Accesses 80+ free models
- ✅ Handles 1B+ tokens/month
- ✅ Runs locally with full control
- ✅ Integrates with Hermes Agent features

This setup gives you enterprise-grade AI capabilities without the enterprise price tag. Perfect for developers, researchers, and AI enthusiasts!

## 📚 Resources

- [FreeLLMAPI Repository](https://github.com/PawanOsman/FreeLLMAPI)
- [Hermes Agent Documentation](https://hermes-agent.nousresearch.com/docs)
- [Google AI Studio](https://makersuite.google.com)
- [Groq Console](https://console.groq.com)
- [Mistral AI Console](https://console.mistral.ai)

---

**Disclaimer**: Free tier limits may change. Check provider websites for current limits and pricing.

**Setup Time**: 15 minutes  
**Monthly Cost**: $0  
**Models Available**: 80+  
**Monthly Tokens**: 1B+  

Start building your zero-cost AI agent today! 🚀
