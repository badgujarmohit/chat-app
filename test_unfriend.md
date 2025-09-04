# Testing Unfriend Functionality

## Steps to Debug the AxiosError:

### 1. Restart the Django Server
After adding the new endpoints, you need to restart the Django server:
```bash
cd chatapp_backend
python manage.py runserver
```

### 2. Check Browser Console
When you try to unfriend someone, check the browser console (F12) for detailed error information. The improved error logging will show:
- HTTP status code
- Error message from server
- Request URL
- Response data

### 3. Test the Backend Endpoints Manually
You can test if the endpoints are working using curl or browser dev tools:

#### Test unfriend endpoint:
```bash
# Replace <friend_id> with actual friend ID and <your_session> with your session
curl -X DELETE http://localhost:8000/api/chat/friends/2/unfriend/ \
  -H "Content-Type: application/json" \
  -b "sessionid=<your_session>"
```

#### Test send-message endpoint:
```bash
curl -X POST http://localhost:8000/api/chat/send-message/ \
  -H "Content-Type: application/json" \
  -d '{"receiver_id": 2, "message": "test"}' \
  -b "sessionid=<your_session>"
```

### 4. Common Issues to Check:

1. **Django server not restarted** - New endpoints won't work without restart
2. **Authentication issues** - Make sure user is logged in
3. **Friend ID doesn't exist** - Check if the friend_id being passed is valid
4. **No friendship exists** - Check if friendship record exists in database
5. **CSRF token issues** - Should be handled automatically by api.js

### 5. Database Check
You can check the database to see if friendships exist:
```bash
cd chatapp_backend
python manage.py shell

# In the Django shell:
from chat.models import Friendship, User
print("All friendships:")
for f in Friendship.objects.all():
    print(f"User {f.user1.id} -> User {f.user2.id}")

print("\nAll users:")
for u in User.objects.all():
    print(f"User {u.id}: {u.first_name} {u.last_name}")
```

### 6. Expected Error Messages:
- **404**: "User not found" or "Friendship not found"
- **401**: Authentication required
- **403**: Permission denied
- **500**: Server error (check Django terminal for traceback)

Try the unfriend functionality again after restarting the server and check the console for the detailed error information!
