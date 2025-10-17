# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GameSpace-Social_hub is an ASP.NET Core 8.0 MVC web application featuring a real-time social hub with SignalR chat, user relationships, notifications, and integrated gaming/e-commerce features.

**Solution Structure:**
- `GameSpace/` - Main application with social_hub, Forum, OnlineStore, MiniGame, and MemberManagement areas
- `GamiPort/` - Secondary application that references GameSpace (shares models and infrastructure)

## Build and Run Commands

### Using Visual Studio (Recommended)
```powershell
# Open the solution in Visual Studio 2022
# File: GameSpace/GameSpace.sln or GamiPort/GamiPort.sln
```

### Using dotnet CLI

**Build:**
```powershell
# Build GameSpace
cd "GameSpace-Social_hub/GameSpace"
dotnet build GameSpace.sln

# Build GamiPort
cd "GameSpace-Social_hub/GamiPort"
dotnet build GamiPort.sln
```

**Run:**
```powershell
# Run GameSpace
cd "GameSpace-Social_hub/GameSpace/GameSpace"
dotnet run

# Run GamiPort
cd "GameSpace-Social_hub/GamiPort/GamiPort"
dotnet run
```

### Development URLs
- **HTTPS**: https://localhost:7042
- **HTTP**: http://localhost:5211
- **IIS Express**: http://localhost:44374

### Database Migrations
```powershell
# Update database
cd "GameSpace-Social_hub/GameSpace/GameSpace"
dotnet ef database update

# Add migration
dotnet ef migrations add <MigrationName>
```

## Architecture

### Dual DbContext Pattern

The application uses two separate DbContexts with strict separation:

1. **ApplicationDbContext** (`DefaultConnection`)
   - Manages ASP.NET Identity only (IdentityUser, Roles, Claims)
   - Database: `aspnet-GameSpace-38e0b594-8684-40b2-b330-7fb94b733c73` (LocalDB)

2. **GameSpacedatabaseContext** (`GameSpace` connection string)
   - **Shared across ALL business logic** - this is the primary database
   - Contains 80+ entity models: Users, DmConversation, DmMessage, Notification, Group, Relation, etc.
   - Database: `GameSpacedatabase` (SQL Server SQLEXPRESS01)

**Critical Rule**: Both contexts can use the same connection string in production (GamiPort does this), but they manage different entity sets.

### Dual Authentication System

The application uses two authentication schemes side-by-side:

1. **ASP.NET Identity** (`Identity.Application` scheme)
   - For end-user authentication
   - Cookie-based with email confirmation requirement
   - Managed by Identity scaffolded Razor Pages in `Areas/Identity/`

2. **AdminCookie Scheme** (custom authentication)
   - For manager/admin backend authentication
   - Cookie name: `GameSpace.Admin`
   - Sliding expiration: 4 hours
   - Login path: `/Login` (handled by `LoginController.cs`)
   - Includes OTP email verification for unconfirmed managers
   - Lockout: 5 failed attempts → 15-minute lockout

**Authorization Policies:**
- `CanManageShopping` - requires `perm:Shopping` claim
- `CanAdmin` - requires `perm:Admin` claim
- `CanMessage` - requires `perm:Message` claim
- `CanUserStatus` - requires `perm:UserStat` claim
- `CanPet` - requires `perm:Pet` claim
- `CanCS` - requires `perm:CS` claim (Customer Service)

**Important**: AJAX requests return 401/403 status codes without redirecting (see `Program.cs` lines 138-169).

### UserContextReader Pattern

**Critical Service**: `IUserContextReader` resolves authentication from multiple sources in priority order:

1. **HttpContext.Items** (set by `SocialHubAuthAttribute`)
2. **Cookies** (`AuthConstants.CookieGsKind` / `CookieGsId`)
3. **Claims** (`mgr:id` claim, `IsManager` claim)

Returns: `AuthSnapshot(IsAuthenticated, IsManager, ManagerId?, UserId?)`

**Lifetime**: `AddScoped` (NOT Singleton) - registered in `Program.cs` line 95

**Usage Pattern:**
```csharp
public class ChatController : Controller
{
    private readonly IUserContextReader _userContext;

    public ChatController(IUserContextReader userContext)
    {
        _userContext = userContext;
    }

    public IActionResult MyAction()
    {
        var snapshot = _userContext.GetAuthSnapshot();
        if (!snapshot.IsAuthenticated) return Unauthorized();
        // Use snapshot.UserId or snapshot.ManagerId
    }
}
```

### Areas Architecture

```
Areas/
├── social_hub/         # Real-time chat, notifications, user relationships (CORE FEATURE)
│   ├── Auth/           # SocialHubAuthAttribute, UserContextReader, AuthConstants
│   ├── Controllers/    # ChatController, NotificationsController, SupportController
│   ├── Hubs/           # ChatHub (SignalR)
│   ├── Permissions/    # ManagerPermissionService (fine-grained permissions)
│   └── Services/       # MuteFilter, NotificationService
├── Forum/              # Discussion threads and posts
├── OnlineStore/        # E-commerce features
├── MemberManagement/   # Admin user/manager dashboard
├── MiniGame/           # Gaming integration
└── Identity/           # ASP.NET Identity Razor Pages
```

**Area Routing:**
```
Pattern: /{area:exists}/{controller=Home}/{action=Index}/{id?}
Example: /social_hub/Chat/With/123
```

Controllers in Areas only need `[Area("AreaName")]` attribute - do not use `[Route]`.

### SignalR Real-time Chat

**Hub Endpoint**: `/social_hub/chatHub`

**Transports**: WebSockets → Server-Sent Events → Long Polling (fallback order)

**Client → Server Methods:**
- `SendMessageTo(otherId, text)` - Send direct message
- `NotifyRead(otherId, upToIso)` - Broadcast read receipt
- `RegisterUser(displayName)` - Register username

**Server → Client Events:**
- `ReceiveDirect` - Message received: `{ messageId, senderId, receiverId, content, sentAtIso }`
- `ReadReceipt` - Read notification: `{ fromUserId, upToIso }`
- `UnreadUpdate` - Unread count change: `{ total, peerId, unread }`
- `Error` - Error event: `"NOT_LOGGED_IN"`, `"NO_PEER"`, `"BAD_TEXT"`

**Connection Management:**
- Users join group `U_{userId}` on connect
- Cleanup on disconnect

**Content Filtering:**
- All messages pass through `IMuteFilter` before broadcast
- Original text stored in database (not filtered)
- Profanity masking applied only to display
- Configured in `Program.cs` lines 74-82

### Service Registration

**Key Services:**

1. **IAppClock** - Singleton, Taipei timezone (UTC+8)
   ```csharp
   builder.Services.AddSingleton<IAppClock>(sp => new AppClock(TimeZones.Taipei));
   ```

2. **IMuteFilter** - Scoped, profanity masking
   - Cache TTL: 30 seconds
   - Supports fuzzy CJK matching
   - Per-word custom replacement

3. **INotificationService** - Scoped, notification creation/delivery

4. **IManagerPermissionService** - Scoped, fine-grained manager permissions

5. **IUserContextReader** - Scoped (CRITICAL: not Singleton), multi-source auth

6. **ILoginIdentity** - Scoped, unified login interface
   ```csharp
   builder.Services.AddScoped<ILoginIdentity, CookieAndAdminCookieLoginIdentity>();
   ```

**Lifetime Guidelines:**
- `AddScoped` - Most business services (per-request instances)
- `AddSingleton` - Stateless utilities (IAppClock, configuration)
- `AddTransient` - Lightweight, per-use services

## Database Models

### Key Entity Relationships

**Direct Messaging:**
```
User (1) → DmConversation (M)
DmConversation (1) → DmMessage (M)
Properties: IsManagerDm (flag for manager-to-manager chat)
```

**User Relationships:**
```
User (1) → Relation (M)
Relation: (UserIdSmall, UserIdLarge, StatusId, FriendNickname)
StatusId: friend_request, accepted, blocked, rejected, etc.
```

**Notifications:**
```
NotificationSource (1) → Notification (M)
NotificationAction (1) → Notification (M)
Notification → NotificationRecipient (M) [targets users/managers]
```

**Groups:**
```
Group (1) → GroupMember (M)
Group (1) → GroupChat (M)
Group (1) → GroupBlock (M)
```

**Manager/Admin:**
```
ManagerDatum (1) → CsAgentPermission (M)
ManagerDatum (1) → ManagerRolePermission (M)
Properties: ManagerAccessFailedCount (lockout tracking)
```

### Database Connections

**appsettings.json:**
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=aspnet-GameSpace-...",
    "GameSpace": "Data Source=(local)\\SQLEXPRESS01;Initial Catalog=GameSpacedatabase;..."
  }
}
```

**Connection String Fallback:**
```csharp
var gameSpaceConn =
    builder.Configuration.GetConnectionString("GameSpace")
    ?? builder.Configuration.GetConnectionString("GameSpacedatabase")
    ?? throw new InvalidOperationException("Connection string 'GameSpace' not found.");
```

## Development Workflow

### Middleware Pipeline (Program.cs)

**Order is critical:**
```
1.  Exception handling (DeveloperExceptionPage or ExceptionHandler)
2.  Status code pages
3.  HTTPS redirection
4.  Static files
5.  Routing
6.  CORS (if configured)
7.  Cookie policy
8.  Session (MUST be before Authentication)
9.  Authentication
10. Authorization
11. Endpoints (Controllers, Razor Pages, SignalR hub)
```

**Note**: Session must come before Authentication (line 215 in Program.cs).

### social_hub Area Patterns

**Authentication Attribute:**
```csharp
[SocialHubAuth]
public class ChatController : Controller
{
    // Automatically sets HttpContext.Items with auth snapshot
}
```

**Permission Checks:**
```csharp
[Authorize(AuthenticationSchemes = AuthConstants.AdminCookieScheme)]
public class SupportController : Controller
{
    private readonly IManagerPermissionService _permSvc;

    public async Task<IActionResult> Index()
    {
        var ctx = await _permSvc.GetCustomerServiceContextAsync();
        if (!ctx.CanEnter)
            return Forbid(); // or redirect with ctx.DenyReason
    }
}
```

### Common Patterns

**Read Operations:**
- Use `AsNoTracking()` for better performance
- Prefer DTOs/ViewModels over returning entities directly

**Write Operations:**
- Validate business rules before saving
- Use transactions for multi-step operations (e.g., creating conversation + first message)
- Handle race conditions (e.g., try-catch on duplicate conversation creation)

**Error Handling:**
- Development: `UseDeveloperExceptionPage()`
- Production: `UseExceptionHandler("/Home/Maintenance")`
- Status code pages: `/Home/Http{statusCode}` (e.g., /Home/Http404)

### Manager Login Flow

1. POST `/Login` with `ManagerAccount` + `ManagerPassword`
2. Validate against `ManagerDatum` table
3. If `ManagerEmailConfirmed` is false:
   - Generate 6-digit OTP
   - Send email via configured service
   - Redirect to `/Login/VerifyEmail`
4. On verification success:
   - Create claims with manager ID, roles, permissions
   - Sign in with `AdminCookie` scheme
   - Redirect to `/MemberManagement/AdminDashboard`

**Lockout Logic:**
- Failed count tracked in `ManagerAccessFailedCount`
- Lockout time in `ManagerLockoutEnd`
- 5 failures → 15-minute lockout

### MuteFilter Configuration

**Program.cs configuration:**
```csharp
builder.Services.Configure<MuteFilterOptions>(o =>
{
    o.MaskStyle = MaskStyle.Asterisks;          // or FixedLabel
    o.FixedLabel = "【封鎖】";                  // used if MaskStyle.FixedLabel
    o.FuzzyBetweenCjkChars = true;              // fuzzy matching for CJK
    o.MaskExactLength = false;                  // mask entire word
    o.CacheTtlSeconds = 30;                     // cache banned words
    o.UsePerWordReplacement = true;             // per-word custom replacement
});
```

**Usage:**
```csharp
var filtered = await _muteFilter.ApplyAsync(originalText);
```

## Session & Cookie Configuration

- **Session timeout**: 30 minutes idle
- **Session cookie**: HttpOnly, Essential, SameSite=Lax
- **Admin cookie**: 4-hour sliding expiration, SameSite=Lax (dev) / None (prod)
- **Cookie policy**: Secure policy varies by environment

## NuGet Dependencies

Key packages:
- Microsoft.AspNetCore.SignalR.Client 8.0.19
- Microsoft.AspNetCore.Identity.EntityFrameworkCore 8.0.19
- Microsoft.EntityFrameworkCore.SqlServer 8.0.19
- ClosedXML 0.105.0 (Excel export)
- Microsoft.VisualStudio.Web.CodeGeneration.Design 8.0.7

## Testing

**Current Status**: No testing framework is configured in this project.

If adding tests:
- Create separate test projects (e.g., `GameSpace.Tests.csproj`)
- Consider xUnit or NUnit
- Mock `IUserContextReader`, `IAppClock`, and `GameSpacedatabaseContext` for unit tests

## Important Constraints

### Authentication Service Lifetime
**CRITICAL**: `IUserContextReader` MUST be registered as `Scoped` or `Transient`, never `Singleton`.
- Uses `IHttpContextAccessor` which is request-scoped
- Singleton registration will cause stale auth data

### CORS Configuration
CORS is optional and only enabled if origins are configured:
```json
{
  "Cors": {
    "Chat": {
      "Origins": ["https://example.com"]
    }
  }
}
```

If no origins configured, CORS middleware is not added to pipeline.

### Anti-Forgery Tokens
- All non-GET requests require anti-forgery validation
- Auto-validation enabled globally (line 62 in Program.cs)
- Header name: `RequestVerificationToken`

### Response Caching
All controller responses have `NoStore` and `Location=None` by default (line 64):
- Prevents browser from caching sensitive data
- Ensures fresh data after login/logout

## Timezone Handling

**Application Timezone**: Asia/Taipei (UTC+8)

```csharp
IAppClock clock = serviceProvider.GetRequiredService<IAppClock>();
DateTime nowTaipei = clock.Now;           // Current time in Taipei
DateTime utcNow = clock.UtcNow;           // Current UTC time
```

All timestamps should use `IAppClock` instead of `DateTime.Now` for consistency.

## Code Language

**Chinese (Traditional)**: Comments, UI strings, and variable names are primarily in Traditional Chinese throughout the codebase.
