# ChitChat - SignalR Testing Guide

## 🎯 Overview

Your ChitChat application now has comprehensive REST API endpoints and a SignalR test client for testing all functionality.

## 📋 Available Endpoints

### Authentication Endpoints (Existing)

- `POST /api/Auth/register` - Register a new user
- `POST /api/Auth/login` - Login and get access token
- `POST /api/Auth/refresh` - Refresh access token
- `GET /api/Auth/me` - Get current user info

### Users Endpoints (NEW)

- `GET /api/Users` - Get all users (for testing)
- `GET /api/Users/{id}` - Get user by ID

### Messages Endpoints (NEW)

- `GET /api/Messages/conversation/{userId}` - Get conversation history with a user
- `GET /api/Messages/group/{groupId}` - Get group message history
- `PUT /api/Messages/{messageId}/read` - Mark message as read

### Groups Endpoints (NEW)

- `GET /api/Groups` - Get all groups for current user
- `GET /api/Groups/{id}` - Get group details
- `POST /api/Groups` - Create a new group
- `POST /api/Groups/{id}/join` - Join a group
- `POST /api/Groups/{id}/leave` - Leave a group

### SignalR Hub Methods

- `SendPrivateMessage(receiverId, content)` - Send a private message
- `SendGroupMessage(groupId, content)` - Send a group message
- `JoinGroup(groupId)` - Join a SignalR group
- `LeaveGroup(groupId)` - Leave a SignalR group

### SignalR Client Events

- `ReceivePrivateMessage` - Receive a private message
- `Message Sent` - Confirmation of sent message
- `ReceiveGroupMessage` - Receive a group message
- `UserJoined` - User joined a group
- `UserLeft` - User left a group

## 🚀 Testing Methods

### Method 1: Using the HTML Test Client (Recommended for SignalR)

1. **Start your application**

   ```powershell
   dotnet run --project ChitChat
   ```

2. **Open the test client**
   - Navigate to: `http://localhost:5038/test-signalr.html`
   - Or open the file directly: `ChitChat/wwwroot/test-signalr.html`

3. **Testing Flow**:

   **Step 1: Authentication**
   - Enter username, email, and password
   - Click "Register" (first time) or "Login"
   - Copy the access token displayed

   **Step 2: Connect to SignalR**
   - Verify the Server URL is correct (default: `http://localhost:5038/chatHub`)
   - Click "Connect to Hub"
   - Status should show "🟢 Connected"

   **Step 3: Test Private Messages**
   - Click "Get All Users" to see available users and their IDs
   - Copy another user's ID
   - Enter the receiver ID and message
   - Click "Send Private Message"
   - Open another browser window/tab in incognito mode
   - Login as the receiver user
   - Connect to SignalR
   - You should see the message appear

   **Step 4: Test Group Messages**
   - Enter a group name
   - Click "Create New Group" - note the group ID
   - Click "Join Group (SignalR)" to join the SignalR group
   - Click "Join Group (API)" to add yourself to the database
   - To test with multiple users:
     - Share the group ID
     - Have other users join the same group
   - Send a group message - all connected members will receive it

### Method 2: Using Swagger UI (For REST Endpoints)

1. **Start your application**

   ```powershell
   dotnet run --project ChitChat
   ```

2. **Open Swagger**
   - Navigate to: `http://localhost:5038/swagger`

3. **Authenticate**:
   - Expand `POST /api/Auth/register` or `POST /api/Auth/login`
   - Execute the endpoint
   - Copy the `accessToken` from the response
   - Click the "Authorize" button (🔒) at the top
   - Enter: `Bearer <your-access-token>`
   - Click "Authorize"

4. **Test Endpoints**:
   - Now you can test all the endpoints listed above
   - All endpoints except Auth endpoints require authentication

### Method 3: Using Postman or Thunder Client

1. **Setup**:
   - Create a new collection
   - Add a variable `baseUrl` = `http://localhost:5038`
   - Add a variable `token` for storing the access token

2. **Authentication**:

   ```
   POST {{baseUrl}}/api/Auth/login
   Body (JSON):
   {
     "email": "user@example.com",
     "password": "password123"
   }
   ```

   - Save the `accessToken` from response

3. **Add Authorization Header**:
   - For all other requests, add header:
   - `Authorization: Bearer {{token}}`

4. **Test SignalR with Postman**:
   - Postman doesn't support WebSockets/SignalR well
   - Use the HTML test client instead for SignalR testing

## 🧪 Complete Testing Scenario

### Scenario: Two users chatting in a group

**User 1 Actions:**

1. Register/Login as User1
2. Create a group called "Team Chat"
3. Note the group ID
4. Get the user list to find User2's ID
5. Connect to SignalR
6. Join the group (both API and SignalR)

**User 2 Actions:**

1. Open new browser (incognito mode)
2. Register/Login as User2
3. Connect to SignalR
4. Join the group using the group ID (both API and SignalR)

**Testing Communication:**

1. User1 sends a private message to User2
   - User2 should receive it instantly
2. User1 sends a message in the group
   - User2 should see it
3. User2 replies in the group
   - User1 should see it
4. Use "Get Conversation History" API to verify messages are saved
5. Use "Get Group Messages" API to verify group messages are saved

## 🐛 Troubleshooting

### SignalR Connection Issues

**Problem**: Can't connect to SignalR

- **Solution**: Make sure you're logged in and have a valid token
- Check the browser console (F12) for errors
- Verify the hub URL is correct
- Ensure CORS is enabled in Program.cs

**Problem**: Messages not being received

- **Solution**:
  - For private messages, verify the receiver ID is correct
  - For group messages, ensure you've called both "Join Group (API)" AND "Join Group (SignalR)"
  - The API join adds you to the database, SignalR join subscribes you to real-time events

### API Issues

**Problem**: Getting 401 Unauthorized

- **Solution**: Make sure the Authorization header is set correctly
- Format: `Authorization: Bearer <token>`
- Ensure the token hasn't expired

**Problem**: Group messages not working

- **Solution**:
  - Join the group via API first: `POST /api/Groups/{id}/join`
  - Then join via SignalR: `connection.invoke("JoinGroup", groupId)`
  - Both steps are required

## 🔑 Key Differences

### Group Join: API vs SignalR

- **API Join** (`POST /api/Groups/{id}/join`):
  - Adds you to the group in the database
  - Persists across sessions
  - Required for message history access

- **SignalR Join** (Hub method `JoinGroup`):
  - Subscribes your connection to real-time events
  - Temporary per connection
  - Required to receive live messages
  - Must be called every time you connect

**Best Practice**: Always call both when joining a group!

## 📊 Port Configuration

Default port is `5038`. If your application runs on a different port:

1. Check `Properties/launchSettings.json`
2. Update the Server URL in the HTML test client
3. Update `API_BASE_URL` in the test client's JavaScript

## 🎨 Features of the Test Client

- ✅ Beautiful, modern UI
- ✅ Real-time message display
- ✅ All authentication flows
- ✅ Private messaging
- ✅ Group messaging
- ✅ Group management
- ✅ Message history retrieval
- ✅ User listing
- ✅ Connection status indicator
- ✅ Auto-scrolling messages
- ✅ Timestamped messages
- ✅ Error handling and display

## 💡 Tips

1. **Multiple Users**: Use different browsers (Chrome, Firefox, Edge) or incognito windows to test multi-user scenarios
2. **Token Management**: The test client stores the token in memory, so refreshing the page will lose it
3. **Message History**: Use the API endpoints to retrieve message history from the database
4. **Group Testing**: Create a group, join it with multiple test users, and see real-time message propagation
5. **Network Tab**: Use browser DevTools (F12) → Network tab to inspect WebSocket traffic

## 🔒 Security Note

The CORS policy in `Program.cs` is set to "AllowAll" for development testing. **Do NOT use this in production!**

For production, configure specific origins:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Production", policy =>
    {
        policy.WithOrigins("https://your-frontend-domain.com")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});
```

## 📝 Next Steps

1. Build a proper frontend (React, Angular, Vue, etc.)
2. Implement proper error handling and validation
3. Add more features:
   - Typing indicators
   - Read receipts
   - File uploads
   - Emoji reactions
   - User presence (online/offline)
4. Add unit and integration tests
5. Deploy to production
6. Implement proper CORS policies
7. Add rate limiting and security measures

Happy Testing! 🚀
