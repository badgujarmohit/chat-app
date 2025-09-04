# Fix WebSocket 404 Errors

## Problem
WebSocket connections to `/ws/chat/` are returning 404 errors:
```
"GET /ws/chat/ HTTP/1.1" 404 2219
Not Found: /ws/chat/
```

## Root Cause
The Django server is running with WSGI (default `python manage.py runserver`) instead of ASGI, so it cannot handle WebSocket connections.

## Solution

### Option 1: Run Django with ASGI Support (Recommended)

Stop your current Django server and restart it with ASGI support:

```bash
cd chatapp_backend

# Install daphne if not already installed
pip install daphne

# Run with ASGI (supports both HTTP and WebSocket)
daphne -b 0.0.0.0 -p 8000 chatapp_backend.asgi:application
```

**Alternative using uvicorn:**
```bash
# Install uvicorn if not already installed
pip install uvicorn

# Run with uvicorn
uvicorn chatapp_backend.asgi:application --host 0.0.0.0 --port 8000 --reload
```

### Option 2: Use Django 4.0+ Development Server

If you're using Django 4.0+, the development server should support ASGI by default:

```bash
cd chatapp_backend
python manage.py runserver
```

But make sure you have the correct Django version:
```bash
pip install "django>=4.0" channels channels-redis
```

## Verification

After restarting with ASGI support:

1. **Check Django terminal** - Should see something like:
   ```
   Listening on TCP address 0.0.0.0:8000
   ```

2. **Test WebSocket in browser console:**
   ```javascript
   // In browser console (F12)
   const ws = new WebSocket('ws://localhost:8000/ws/chat/');
   ws.onopen = () => console.log('WebSocket connected!');
   ws.onerror = (error) => console.log('WebSocket error:', error);
   ```

3. **Check frontend** - Should see "WebSocket connected" in console instead of connection errors.

## If Still Having Issues

### Check Redis (Required for WebSockets)

WebSocket functionality requires Redis to be running:

```bash
# Using Docker (recommended)
docker run -d -p 6379:6379 redis:alpine

# Or if installed locally
redis-server
```

### Verify Channel Layers Configuration

In `chatapp_backend/settings.py`, make sure you have:

```python
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels_redis.core.RedisChannelLayer',
        'CONFIG': {
            "hosts": [('127.0.0.1', 6379)],
        },
    },
}
```

### Alternative: Use In-Memory Channels (Testing Only)

If you can't run Redis, temporarily use in-memory channels:

```python
# In settings.py - TEMPORARY SOLUTION
CHANNEL_LAYERS = {
    'default': {
        'BACKEND': 'channels.layers.InMemoryChannelLayer',
    },
}
```

**Note:** In-memory channels don't persist across server restarts and don't work with multiple server instances.

## Expected Result

After fixing:
- No more 404 errors for `/ws/chat/`
- Frontend console shows "WebSocket connected"
- Real-time messaging works without page refresh
