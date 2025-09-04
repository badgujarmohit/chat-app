# Fix WebSocket Error Code 1006 (Abnormal Closure)

## Problem
```
WebSocket disconnected. Code: 1006
```

Error 1006 = Abnormal closure (connection dropped without proper close frame)

## Step-by-Step Solution

### Step 1: Check Current Server Status

**Stop your current Django server** (Ctrl+C in terminal) and check what's running:

```bash
# Check if anything is running on port 8000
netstat -ano | findstr :8000
```

### Step 2: Start Redis Server (Required!)

WebSocket functionality **requires Redis** to be running:

#### Option A: Using Docker (Recommended)
```bash
# Start Redis with Docker
docker run -d -p 6379:6379 --name chat-redis redis:alpine

# Verify Redis is running
docker ps
```

#### Option B: Install Redis Locally
```bash
# If you have WSL (Windows Subsystem for Linux)
wsl
sudo apt update
sudo apt install redis-server
redis-server

# Or use Chocolatey
choco install redis-64
redis-server
```

#### Option C: Test Redis Connection
```bash
# Test if Redis is accessible
redis-cli ping
# Should return: PONG
```

### Step 3: Start Django with ASGI Support

**Choose ONE of these methods:**

#### Method 1: Using Daphne (Recommended)
```bash
cd chatapp_backend

# Install if not installed
pip install daphne

# Start with ASGI
daphne -b 0.0.0.0 -p 8000 chatapp_backend.asgi:application
```

#### Method 2: Using Uvicorn
```bash
cd chatapp_backend

# Install if not installed
pip install uvicorn

# Start with ASGI
uvicorn chatapp_backend.asgi:application --host 0.0.0.0 --port 8000 --reload
```

#### Method 3: Django Development Server (if Django 4.0+)
```bash
cd chatapp_backend
python manage.py runserver
```

### Step 4: Verify WebSocket Connection

1. **Check Django Terminal Output**
   - Should see: `Listening on TCP address 0.0.0.0:8000`
   - NOT: `Starting development server at http://127.0.0.1:8000/`

2. **Test in Browser Console (F12)**
   ```javascript
   const ws = new WebSocket('ws://localhost:8000/ws/chat/');
   ws.onopen = () => console.log('✅ WebSocket CONNECTED!');
   ws.onclose = (e) => console.log('❌ WebSocket CLOSED:', e.code, e.reason);
   ws.onerror = (e) => console.log('❌ WebSocket ERROR:', e);
   ```

3. **Expected Results:**
   - ✅ "WebSocket CONNECTED!" in console
   - ✅ Frontend shows "WebSocket connected"
   - ✅ No more 1006 errors

## Common Issues & Solutions

### Issue 1: Redis Not Running
**Symptoms:** WebSocket connects but immediately disconnects
**Solution:** Start Redis server (see Step 2)

### Issue 2: Server Running with WSGI
**Symptoms:** 404 errors or immediate disconnections
**Solution:** Use ASGI server (daphne/uvicorn) instead of `python manage.py runserver`

### Issue 3: Port Already in Use
**Symptoms:** Server won't start
**Solution:** 
```bash
# Kill process on port 8000
netstat -ano | findstr :8000
taskkill /PID <PID_NUMBER> /F
```

### Issue 4: Firewall Blocking Connection
**Symptoms:** Connection timeouts
**Solution:** 
- Check Windows Firewall settings
- Try `127.0.0.1` instead of `localhost`

## Alternative: Temporary Disable WebSocket

If you need to test other features without WebSocket:

**Frontend: Comment out WebSocket in ChatApp.js:**
```javascript
// Temporarily disable WebSocket
// connectWebSocket();
```

**Backend: Switch to HTTP-only messaging:**
- Messages will work via HTTP API calls
- No real-time updates (requires page refresh)

## Quick Test Commands

```bash
# 1. Test Redis
redis-cli ping

# 2. Test Django server
curl http://localhost:8000/api/chat/csrf/

# 3. Test WebSocket (in browser console)
new WebSocket('ws://localhost:8000/ws/chat/')
```

## Expected Final State

After fixing:
- ✅ Redis running on port 6379
- ✅ Django running with ASGI on port 8000
- ✅ WebSocket connects successfully
- ✅ Real-time messaging works
- ✅ No more 1006 error codes

## If Still Having Issues

1. **Check Django terminal** for error messages
2. **Check browser network tab** for failed requests
3. **Try different browser** to rule out browser issues
4. **Use in-memory channels** as temporary workaround (edit settings.py)
