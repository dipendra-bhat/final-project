# WhatsApp Integration Setup Guide

## Overview

NutriSeva supports multiple WhatsApp integration options as alternatives to Twilio:

1. **whatsapp-web.js** (Free, Local, Recommended for Development)
2. **API Services** (WasenderAPI, WANotifier, 360Dialog, etc.)

## Option 1: whatsapp-web.js (Free, Recommended for Development)

### Features
- ✅ Completely free
- ✅ No API keys needed
- ✅ Works locally
- ⚠️ Requires QR code scan once
- ⚠️ Must keep server running for session

### Setup Steps

1. **Install dependencies** (already in package.json):
   ```bash
   npm install
   ```

2. **Configure environment**:
   ```env
   WHATSAPP_PROVIDER=webjs
   ```

3. **Start the backend server**:
   ```bash
   npm run dev
   ```

4. **Scan QR Code**:
   - When the server starts, a QR code will appear in the terminal
   - Open WhatsApp on your phone
   - Go to Settings → Linked Devices
   - Tap "Link a Device"
   - Scan the QR code shown in terminal

5. **Wait for authentication**:
   - You'll see "✅ WhatsApp Client is ready!" when connected
   - The session is saved locally (in `.wwebjs_auth` folder)

### Usage

Once connected, WhatsApp messages will be sent automatically through the service.

### Troubleshooting

- **QR code not showing**: Make sure puppeteer dependencies are installed
- **Connection lost**: Restart the server and scan QR again
- **Messages not sending**: Check phone number format (should be without +, spaces, etc.)

## Option 2: API Services (Recommended for Production)

### WasenderAPI

**Features**:
- $6/month per session
- Unlimited messages
- Global delivery
- Real-time notifications

**Setup**:
1. Sign up at [wasenderapi.com](https://wasenderapi.com)
2. Get your API key
3. Configure:
   ```env
   WHATSAPP_PROVIDER=api
   WHATSAPP_API_URL=https://api.wasenderapi.com/v1/send
   WHATSAPP_API_KEY=your-api-key-here
   ```

### WANotifier

**Features**:
- 0% markup on WhatsApp's official rates
- Bulk broadcasts
- No-code chatbots
- Shared inbox

**Setup**:
1. Sign up at [wanotifier.com](https://wanotifier.com)
2. Get your API credentials
3. Configure:
   ```env
   WHATSAPP_PROVIDER=api
   WHATSAPP_API_URL=https://api.wanotifier.com/v1/send
   WHATSAPP_API_KEY=your-api-key-here
   ```

### 360Dialog

**Features**:
- Direct WhatsApp Business API access
- €25/month per WhatsApp Business Account
- Broad integrations

**Setup**:
1. Sign up at [360dialog.com](https://360dialog.com)
2. Get your API key
3. Configure:
   ```env
   WHATSAPP_PROVIDER=api
   WHATSAPP_API_URL=https://waba-api.360dialog.io/v1/messages
   WHATSAPP_API_KEY=your-api-key-here
   ```

### Sinch

**Features**:
- Omnichannel messaging
- $59/month starting
- Analytics and automation

**Setup**:
1. Sign up at [sinch.com](https://sinch.com)
2. Get your API credentials
3. Configure:
   ```env
   WHATSAPP_PROVIDER=api
   WHATSAPP_API_URL=https://us.sinch.com/messaging/v1/messages
   WHATSAPP_API_KEY=your-api-key-here
   ```

## Testing WhatsApp Integration

### Test OTP Sending

```javascript
// In your backend code or test script
const { sendWhatsAppOTP } = require('./services/whatsappService');

// Test
sendWhatsAppOTP('919876543210', '123456')
  .then(() => console.log('OTP sent successfully'))
  .catch(err => console.error('Error:', err));
```

### Test via API

```bash
curl -X POST http://localhost:5000/api/auth/send-otp \
  -H "Content-Type: application/json" \
  -d '{
    "identifier": "919876543210",
    "channel": "whatsapp"
  }'
```

## Phone Number Format

- **For whatsapp-web.js**: Use format without +, spaces, or dashes
  - ✅ Correct: `919876543210`
  - ❌ Wrong: `+91 98765 43210` or `+919876543210`

- **For API services**: Check specific service requirements
  - Most accept: `+919876543210` or `919876543210`

## Environment Variables Summary

```env
# Choose provider
WHATSAPP_PROVIDER=webjs  # or 'api'

# For API services only
WHATSAPP_API_URL=https://api.example.com/v1/send
WHATSAPP_API_KEY=your-api-key
```

## Comparison Table

| Feature | whatsapp-web.js | API Services |
|---------|----------------|--------------|
| Cost | Free | $6-60/month |
| Setup | Easy (QR scan) | API key required |
| Reliability | Good (if server stays on) | Excellent |
| Scalability | Limited | Excellent |
| Production Ready | No (for dev/testing) | Yes |
| Message Limits | None | Based on plan |

## Recommendation

- **Development/Testing**: Use `whatsapp-web.js`
- **Production**: Use API service (WasenderAPI or WANotifier for cost-effective option)

## Security Notes

1. **Never commit** WhatsApp session files (`.wwebjs_auth/`) to git
2. **Keep API keys** in environment variables only
3. **Rate limit** WhatsApp messages to avoid spam
4. **Validate phone numbers** before sending

## Support

For issues:
- Check server logs for WhatsApp connection status
- Verify phone number format
- Ensure environment variables are set correctly
- For API services, check service dashboard for delivery status

