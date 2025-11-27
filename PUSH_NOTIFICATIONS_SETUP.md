# Web Push Notifications Setup Guide

## Overview

NutriSeva uses **Web Push API** (free, open source) instead of Firebase Cloud Messaging. This solution:
- ✅ **Completely free** - No external service required
- ✅ **Open source** - Uses `web-push` library
- ✅ **No vendor lock-in** - Standard Web Push Protocol
- ✅ **Works offline** - Service workers handle notifications
- ✅ **Privacy-friendly** - No third-party tracking

## How It Works

1. **Browser Push API**: Uses native browser push notification support
2. **Service Worker**: Handles notifications in the background
3. **VAPID Keys**: Cryptographic keys for secure push delivery
4. **No external service**: Everything runs on your server

## Setup Steps

### Step 1: Generate VAPID Keys

VAPID keys are required for Web Push. Generate them once:

```bash
node backend/scripts/generateVapidKeys.js
```

Or programmatically:
```bash
node -e "require('./backend/services/pushNotificationService').generateVapidKeys()"
```

You'll get output like:
```
VAPID_PUBLIC_KEY=BNx...long-key...
VAPID_PRIVATE_KEY=...long-key...
```

### Step 2: Add Keys to Environment

Add the generated keys to `backend/.env`:

```env
VAPID_PUBLIC_KEY=BNx...your-public-key...
VAPID_PRIVATE_KEY=...your-private-key...
```

### Step 3: Update Frontend

The frontend needs to:
1. Request notification permission
2. Register service worker
3. Subscribe to push notifications
4. Send subscription to backend

**Example frontend code** (add to your Next.js app):

```javascript
// lib/pushNotifications.js
export async function subscribeToPushNotifications() {
  if (!('Notification' in window) || !('serviceWorker' in navigator)) {
    console.log('Push notifications not supported');
    return null;
  }

  // Request permission
  const permission = await Notification.requestPermission();
  if (permission !== 'granted') {
    console.log('Notification permission denied');
    return null;
  }

  // Get VAPID public key from backend
  const response = await fetch('/api/push/vapid-public-key');
  const { publicKey } = await response.json();

  // Register service worker
  const registration = await navigator.serviceWorker.register('/sw.js');
  await navigator.serviceWorker.ready;

  // Subscribe to push
  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(publicKey)
  });

  // Send subscription to backend
  await fetch('/api/push/subscribe', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ subscription })
  });

  return subscription;
}

function urlBase64ToUint8Array(base64String) {
  const padding = '='.repeat((4 - base64String.length % 4) % 4);
  const base64 = (base64String + padding)
    .replace(/\-/g, '+')
    .replace(/_/g, '/');

  const rawData = window.atob(base64);
  const outputArray = new Uint8Array(rawData.length);

  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i);
  }
  return outputArray;
}
```

**Service Worker** (`public/sw.js`):

```javascript
// Service worker for push notifications
self.addEventListener('push', function(event) {
  const data = event.data ? event.data.json() : {};
  
  const options = {
    body: data.body,
    icon: data.icon || '/icon-192x192.png',
    badge: data.badge || '/badge-72x72.png',
    data: data.data || {},
    actions: data.actions || []
  };

  event.waitUntil(
    self.registration.showNotification(data.title || 'NutriSeva', options)
  );
});

self.addEventListener('notificationclick', function(event) {
  event.notification.close();
  
  if (event.action === 'open' || !event.action) {
    event.waitUntil(
      clients.openWindow(event.notification.data.url || '/')
    );
  }
});
```

### Step 4: Send Push Notifications

From backend, use the push notification service:

```javascript
const pushService = require('./services/pushNotificationService');

// Send meal reminder
await pushService.sendMealReminderPush(subscription, 'lunch', 'Dal Tadka');

// Send water reminder
await pushService.sendWaterReminderPush(subscription);

// Send health report
await pushService.sendHealthReportPush(subscription, reportData);
```

## API Endpoints

### `GET /api/push/vapid-public-key`
Get VAPID public key for frontend subscription.

### `POST /api/push/subscribe`
Subscribe user to push notifications.
```json
{
  "subscription": {
    "endpoint": "https://...",
    "keys": {
      "p256dh": "...",
      "auth": "..."
    }
  }
}
```

### `POST /api/push/unsubscribe`
Unsubscribe user from push notifications.
```json
{
  "endpoint": "https://..."
}
```

### `POST /api/push/test`
Send a test push notification (requires authentication).

## Browser Support

✅ **Supported Browsers:**
- Chrome/Edge (desktop & mobile)
- Firefox (desktop & mobile)
- Safari (iOS 16.4+, macOS)
- Opera

❌ **Not Supported:**
- Internet Explorer
- Older Safari versions

## Comparison: Web Push vs Firebase

| Feature | Web Push (This) | Firebase FCM |
|---------|----------------|--------------|
| Cost | Free | Free tier available |
| Setup | VAPID keys | Firebase project |
| Vendor Lock-in | None | Google Firebase |
| Privacy | No tracking | Google analytics |
| Customization | Full control | Limited |
| Offline Support | Yes | Yes |

## Troubleshooting

### "VAPID keys not configured"
- Run `node backend/scripts/generateVapidKeys.js`
- Add keys to `.env` file

### "Notification permission denied"
- User must grant permission
- Check browser notification settings
- Some browsers require HTTPS in production

### "Push subscription failed"
- Check VAPID public key matches
- Ensure service worker is registered
- Verify HTTPS in production

### Notifications not appearing
- Check browser notification settings
- Verify service worker is active
- Check browser console for errors
- Ensure subscription is saved in database

## Production Deployment

### HTTPS Required
Web Push requires HTTPS (except localhost).

### Service Worker
Ensure `sw.js` is accessible at `/sw.js` in your Next.js app.

### Environment Variables
Keep VAPID private key secure:
- Never commit to git
- Use environment variables
- Rotate keys if compromised

## Security Notes

1. **VAPID Private Key**: Keep secret, never expose to frontend
2. **HTTPS**: Required in production
3. **Subscription Validation**: Validate subscriptions before storing
4. **Rate Limiting**: Implement rate limiting for push endpoints

## Testing

1. **Generate keys**: `node backend/scripts/generateVapidKeys.js`
2. **Start backend**: `npm run dev`
3. **Request permission**: Call `subscribeToPushNotifications()` in frontend
4. **Send test**: Use `POST /api/push/test` endpoint

## Migration from Firebase

If you're migrating from Firebase:

1. Remove `firebase-admin` dependency
2. Generate VAPID keys
3. Update frontend to use Web Push API
4. Update backend to use `pushNotificationService`
5. Test with `POST /api/push/test`

That's it! You now have a free, open-source push notification system.

