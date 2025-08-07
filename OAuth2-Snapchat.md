# OAuth2 Snapchat - Comprehensive Developer Documentation

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Architecture & Technology Stack](#architecture--technology-stack)
- [Getting Started](#getting-started)
- [Core Concepts](#core-concepts)
- [OAuth2 Flow Deep Dive](#oauth2-flow-deep-dive)
- [API Reference](#api-reference)
- [Data Models & Storage](#data-models--storage)
- [Development Guide](#development-guide)
- [Deployment Guide](#deployment-guide)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)
- [Common Issues & Solutions](#common-issues--solutions)

## 🎯 Project Overview

The **OAuth2 Snapchat** project is a Cloudflare Workers-based microservice that serves as a bridge between Salla's e-commerce platform and Snapchat's advertising APIs. Think of it as a translator that helps merchants connect their online stores to Snapchat's advertising system.

### What This Service Does
- **OAuth2 Authentication**: Handles the secure login process with Snapchat
- **Store Integration**: Connects Salla stores to Snapchat advertising
- **Catalog Management**: Creates and manages product catalogs in Snapchat
- **Product Feed Automation**: Sets up automatic product updates
- **Configuration Management**: Stores and manages store-specific settings

### Why This Matters
- **For Merchants**: Easy way to advertise products on Snapchat
- **For Developers**: Centralized service for Snapchat integration
- **For Business**: Automated product catalog management

> **💡 Tip**: This service is part of a larger advertising ecosystem. It works alongside other services like pixel tracking, conversion APIs, and marketing automation tools.

## 🏗️ Architecture & Technology Stack

### Technology Choices Explained

| Technology | Why We Chose It | Benefits |
|------------|----------------|----------|
| **Cloudflare Workers** | Serverless, global edge network | Fast response times, no server management |
| **Hono.js** | Lightweight, TypeScript-first | Better DX, smaller bundle size |
| **TypeScript** | Type safety, better IDE support | Fewer bugs, better refactoring |
| **Cloudflare KV** | Fast, globally distributed storage | Low latency, high availability |

### System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Salla Store   │───▶│  OAuth2 Service  │───▶│  Snapchat APIs  │
│   (Frontend)    │    │  (This Service)  │    │   (External)    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌──────────────────┐
                       │  Cloudflare KV   │
                       │   (Storage)      │
                       └──────────────────┘
```

### Key Components

1. **Controllers** (`src/controllers/`)
   - Handle HTTP requests and responses
   - Coordinate between different services
   - Manage business logic

2. **Services** (`src/services/`)
   - Interface with external APIs (Snapchat)
   - Handle data transformations
   - Manage API rate limiting

3. **Helpers** (`src/helpers/`)
   - Utility functions
   - Common operations
   - Reusable code

4. **Types** (`src/types/`)
   - TypeScript type definitions
   - API response interfaces
   - Data models

> **🔍 Note**: The service follows a layered architecture pattern where controllers handle HTTP concerns, services handle business logic, and helpers provide utilities.

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- pnpm (recommended) or npm
- Cloudflare account
- Snapchat Developer account

### Quick Setup

1. **Clone and Install**
```bash
git clone <repository-url>
cd oauth2-snapchat
pnpm install
```

2. **Environment Setup**
```bash
# Copy the example configuration
cp wrangler.example.toml wrangler.toml

# Edit wrangler.toml with your values
# See Environment Configuration section below
```

3. **Local Development**
```bash
# Start development server
pnpm run dev

# The service will be available at http://127.0.0.1:8787
```

### Environment Configuration

Create a `wrangler.toml` file with the following structure:

```toml
name = "oauth2-snapchat"
main = "src/index.ts"
compatibility_date = "2024-09-26"

[vars]
# Snapchat OAuth2 Configuration
CLIENT_SECRET = "your_snapchat_client_secret"
CLIENT_ID = "your_snapchat_client_id"
SNAPCHAT_REDIRECT_URL = "https://your-domain.com/oauth2/callback"
OAUTH2_SNAPCHAT_ACCESS_TOKEN_URL = "https://accounts.snapchat.com/login/oauth2/access_token"

# API Endpoints
PIXEL_API_ENDPOINT = "https://api.salla.dev/admin/v2/marketing-integration/link-pixel"
SNAPCHAT_ADS_API_BASE_URL = "https://adsapi.snapchat.com/v1"
SNAPCHAT_BUSINESS_API_BASE_URL = "https://businessapi.snapchat.com/v1"

# Security
STATIC_API_KEY = "your_secure_api_key"

# Product Configuration
CATALOG_NAME = "Store Catalog"
PRODUCT_FEED_NAME = "Store Product Feed"
PRODUCT_FEED_SCHEDULE_INTERVAL_TYPE = "DAILY"

# KV Namespaces
[[kv_namespaces]]
binding = "OAUTH2_SNAPCHAT_USERS"
id = "your_kv_namespace_id"

[[kv_namespaces]]
binding = "FEED_URLS"
id = "your_feed_urls_kv_id"
```

> **⚠️ Security Note**: Never commit your `wrangler.toml` file with real secrets. Use environment variables or Cloudflare's secret management for production.

## 🧠 Core Concepts

### OAuth2 Flow Explained

OAuth2 is like a secure handshake between your app and Snapchat. Here's how it works:

1. **User wants to connect** → Clicks "Connect to Snapchat"
2. **Redirect to Snapchat** → User sees Snapchat login page
3. **User authorizes** → User grants permission to your app
4. **Snapchat redirects back** → With an authorization code
5. **Exchange code for tokens** → Your app gets access/refresh tokens
6. **Store tokens securely** → For future API calls

### Key Terms

- **Authorization Code**: Temporary code from Snapchat (short-lived)
- **Access Token**: Used to make API calls (medium-lived)
- **Refresh Token**: Used to get new access tokens (long-lived)
- **State Parameter**: Prevents CSRF attacks, contains store info

### Data Flow

```
Store ID (12345) + Config ID (abc-123)
         ↓
   State Parameter: "12345&config_id=abc-123"
         ↓
   OAuth2 Callback
         ↓
   Extract Store & Config IDs
         ↓
   Exchange Code for Tokens
         ↓
   Store in KV: "store-12345"
```

> **💡 Tip**: The state parameter is crucial for security and data association. Always validate it in your callback handler.

## 🔄 OAuth2 Flow Deep Dive

### Step-by-Step Implementation

#### 1. Authorization Request
```typescript
// Example OAuth2 URL construction
const authUrl = `https://accounts.snapchat.com/login/oauth2/authorize?` +
  `client_id=${CLIENT_ID}&` +
  `redirect_uri=${SNAPCHAT_REDIRECT_URL}&` +
  `response_type=code&` +
  `scope=snapchat-profile-api snapchat-offline-conversions-api snapchat-marketing-api&` +
  `state=${storeId}&config_id=${configId}`;
```

#### 2. Callback Handling
```typescript
// In your callback handler
app.all('/oauth2/callback', async (context) => {
  const { state, code } = context.req.query();
  
  // Extract store ID and config ID from state
  const match = state.match(/(\d+)&config_id=([a-f0-9\-]+)/);
  const storeId = match[1];
  const configId = match[2];
  
  // Exchange code for tokens
  const tokens = await getSnapchatAccessToken(code);
  
  // Store in KV
  await saveTokensToKV(storeId, tokens);
});
```

#### 3. Token Exchange
```typescript
async function getSnapchatAccessToken(code: string) {
  const response = await fetch(OAUTH2_SNAPCHAT_ACCESS_TOKEN_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      client_id: CLIENT_ID,
      client_secret: CLIENT_SECRET,
      code: code,
      redirect_uri: SNAPCHAT_REDIRECT_URL,
    }),
  });
  
  return response.json();
}
```

### Error Handling

```typescript
// Common OAuth2 errors and how to handle them
const handleOAuthError = (error: any) => {
  switch (error.error) {
    case 'invalid_grant':
      // Code expired or already used
      return redirectToReauthorization();
    case 'invalid_client':
      // Client credentials are wrong
      return logAndAlert('Client configuration error');
    case 'access_denied':
      // User denied permission
      return redirectToErrorPage('User denied access');
    default:
      return redirectToErrorPage('Unknown error occurred');
  }
};
```

> **🔍 Note**: Always implement proper error handling for OAuth2 flows. Users can deny access, codes can expire, and network issues can occur.

## 📚 API Reference

### Authentication Endpoints

#### `GET /oauth2/callback`
Handles the OAuth2 callback from Snapchat after user authorization.

**Request Parameters:**
```typescript
{
  code: string;        // Authorization code from Snapchat
  state: string;       // Store ID + config ID (e.g., "12345&config_id=abc-123")
}
```

**Response:**
- **Success**: 302 redirect to Salla dashboard with success status
- **Error**: 302 redirect to error page or 400 for invalid parameters

**Example Usage:**
```bash
curl "https://your-domain.com/oauth2/callback?code=abc123&state=12345&config_id=def456"
```

**Implementation Notes:**
- Validates state parameter format
- Extracts store ID and config ID
- Exchanges code for tokens
- Creates catalog and product feed
- Redirects to dashboard

> **💡 Tip**: The callback URL must exactly match what's configured in your Snapchat app settings.

#### `GET /accounts/oauth2/token`
Mock endpoint for testing token generation (development only).

**Response:**
```json
{
  "access_token": "mock_token_12345",
  "refresh_token": "mock_refresh_67890",
  "expires_in": 3600
}
```

### Store Management Endpoints

#### `GET /store/config`
Retrieves store configuration using Bearer token authentication.

**Headers:**
```http
Authorization: Bearer <jwt_token>
```

**Response:**
```json
{
  "status": 200,
  "message": "Store info fetched successfully",
  "data": {
    "access_token": "snapchat_access_token",
    "refresh_token": "snapchat_refresh_token",
    "catalog": { /* catalog details */ },
    "product_feed": { /* feed details */ },
    "profiles": [ /* public profiles */ ]
  }
}
```

**Error Responses:**
- `401 Unauthorized`: Invalid or missing token
- `404 Not Found`: Store configuration not found
- `500 Internal Server Error`: Server error

#### `POST /store/config`
Creates or updates store configuration from existing config.

**Headers:**
```http
Authorization: <static_api_key>
Content-Type: application/json
```

**Request Body:**
```json
{
  "store_id": "12345",
  "config_id": "abc-123-def",
  "refresh_token": "snapchat_refresh_token",
  "code": "authorization_code"
}
```

**Response:**
```json
{
  "status": 200,
  "message": "Record has been saved successfully."
}
```

**Implementation Flow:**
1. Validate API key
2. Refresh Snapchat access token
3. Fetch business extension configuration
4. Create catalog and product feed
5. Store all data in KV

> **🔍 Note**: This endpoint is typically called by other services in the ecosystem, not directly by frontend applications.

### Catalog Management Endpoints

#### `POST /store/catalog/connect`
Connects a store's catalog to Snapchat.

**Headers:**
```http
Authorization: Bearer <jwt_token>
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "data": {
    "message": "Catalog and product feed connected successfully",
    "productFeedUrl": "https://feed-url.com/products.xml"
  }
}
```

**What Happens:**
1. Validates user token
2. Refreshes Snapchat access token
3. Creates catalog if it doesn't exist
4. Creates product feed with schedule
5. Returns feed URL for monitoring

#### `DELETE /store/catalog/disconnect`
Disconnects a store's catalog from Snapchat.

**Headers:**
```http
Authorization: Bearer <jwt_token>
```

**Response:**
```json
{
  "success": true,
  "status": 200,
  "message": "Store catalog and product feed deleted successfully"
}
```

**What Happens:**
1. Validates user token
2. Refreshes Snapchat access token
3. Deletes product feed from Snapchat
4. Deletes catalog from Snapchat
5. Removes catalog data from KV storage

> **⚠️ Warning**: Disconnecting a catalog will remove all associated product feeds and may affect active advertising campaigns.

### Utility Endpoints

#### `GET /`
Lists all stored configurations (development/testing only).

**Response:**
```json
[
  {
    "name": "store-12345",
    "value": "encrypted_store_data"
  },
  {
    "name": "store-67890", 
    "value": "encrypted_store_data"
  }
]
```

#### `GET /check/:store`
Checks if a store configuration exists.

**Parameters:**
- `store`: Store ID to check

**Response:**
```json
{
  "store": "12345",
  "key": "store-12345",
  "isExist": true,
  "value": "encrypted_store_data"
}
```

## 💾 Data Models & Storage

### KV Storage Structure

The service uses Cloudflare KV for persistent storage with two namespaces:

#### `OAUTH2_SNAPCHAT_USERS` Namespace
Stores complete store configurations with the following structure:

```typescript
interface StoreConfiguration {
  // OAuth2 Tokens
  access_token: string;
  refresh_token: string;
  
  // Configuration Data
  config_id: string;
  code: string;
  
  // Business Extension Data
  buisnessExtensionConfigurationResponseData: BusinessExtensionConfigurationResponse;
  
  // Snapchat Resources
  catalog?: Catalog;
  product_feed?: ProductFeed;
  profiles?: PublicProfile[];
  
  // Metadata
  createdAt: string;  // ISO timestamp
  updatedAt: string;  // ISO timestamp
}
```

**Key Storage Pattern:**
```
Key: "store-{storeId}"
Value: JSON stringified StoreConfiguration
```

#### `FEED_URLS` Namespace
Stores product feed URLs for persistence:

```
Key: "{storeId}"
Value: "https://feed-url.com/products.xml"
```

### Data Access Patterns

#### Reading Store Configuration
```typescript
// Get complete store configuration
const config = await context.env.OAUTH2_SNAPCHAT_USERS.get(
  `store-${storeId}`, 
  { type: 'json' }
);

// Get specific field
const accessToken = await context.env.OAUTH2_SNAPCHAT_USERS.get(
  `store-${storeId}`, 
  { type: 'json' }
).then(config => config?.access_token);
```

#### Updating Store Configuration
```typescript
// Update multiple fields atomically
await updateMultipleRecordFieldsInKvStorage(context, storeId, [
  { key: 'access_token', value: newAccessToken },
  { key: 'updatedAt', value: new Date().toISOString() }
]);

// Update single field
const config = await getExistingRecord(context, storeId);
config.access_token = newAccessToken;
config.updatedAt = new Date().toISOString();
await context.env.OAUTH2_SNAPCHAT_USERS.put(
  `store-${storeId}`, 
  JSON.stringify(config)
);
```

#### Deleting Store Configuration
```typescript
// Delete entire store configuration
await context.env.OAUTH2_SNAPCHAT_USERS.delete(`store-${storeId}`);

// Delete specific fields
await deleteKeyFromRecord(context, storeId, ['catalog', 'product_feed']);
```

### Data Validation

```typescript
// Validate required fields
const validateStoreConfig = (config: any): config is StoreConfiguration => {
  return !!(
    config?.access_token &&
    config?.refresh_token &&
    config?.config_id &&
    config?.code
  );
};

// Validate before operations
const config = await getExistingRecord(context, storeId);
if (!validateStoreConfig(config)) {
  throw new Error('Invalid store configuration');
}
```

> **🔍 Note**: KV operations are eventually consistent. For critical operations, consider implementing retry logic or validation checks.

## 🛠️ Development Guide

### Project Structure
```
oauth2-snapchat/
├── src/
│   ├── controllers/          # HTTP request handlers
│   │   ├── oauth-controller.ts
│   │   ├── config-management.controller.ts
│   │   └── store-info.controller.ts
│   ├── services/             # Business logic and external API calls
│   │   ├── snapchat-ads.service.ts
│   │   ├── snapchat-business.service.ts
│   │   └── database.service.ts
│   ├── helpers/              # Utility functions
│   │   └── helpers.ts
│   ├── types/                # TypeScript type definitions
│   │   └── types.ts
│   ├── costants/             # Constants and configuration
│   │   └── constants.ts
│   └── index.ts              # Main application entry point
├── test/                     # Test files
├── wrangler.toml            # Cloudflare Workers configuration
└── package.json             # Dependencies and scripts
```

### Adding New Endpoints

1. **Create Controller Method**
```typescript
// In controllers/your-controller.ts
class YourController {
  async handleRequest(context: Context) {
    try {
      // Validate request
      const tokenPayload = await validateToken(context);
      if (!tokenPayload) {
        return context.json({ status: 401, message: 'Unauthorized' }, 401);
      }
      
      // Business logic
      const result = await this.performOperation(context);
      
      // Return response
      return context.json({
        status: 200,
        data: result
      });
    } catch (error) {
      console.error('Error in handleRequest:', error);
      return context.json({ status: 500, message: 'Internal server error' }, 500);
    }
  }
}
```

2. **Add Route in index.ts**
```typescript
// In src/index.ts
import YourController from './controllers/your-controller';

app.post('/your-endpoint', async (context) => {
  return await YourController.handleRequest(context);
});
```

3. **Add Types**
```typescript
// In src/types/types.ts
export interface YourRequestType {
  field1: string;
  field2: number;
}

export interface YourResponseType {
  result: string;
  timestamp: string;
}
```

### Testing

#### Unit Tests
```typescript
// test/your-controller.spec.ts
import { describe, it, expect, vi } from 'vitest';
import YourController from '../src/controllers/your-controller';

describe('YourController', () => {
  it('should handle valid request', async () => {
    const mockContext = {
      req: { json: vi.fn().mockResolvedValue({ field1: 'test' }) },
      json: vi.fn(),
      env: {}
    };
    
    await YourController.handleRequest(mockContext);
    
    expect(mockContext.json).toHaveBeenCalledWith(
      expect.objectContaining({ status: 200 })
    );
  });
});
```

#### Integration Tests
```typescript
// test/integration.spec.ts
import { describe, it, expect } from 'vitest';
import app from '../src/index';

describe('API Integration', () => {
  it('should handle OAuth2 callback', async () => {
    const request = new Request(
      'https://test.com/oauth2/callback?code=test&state=12345',
      { method: 'GET' }
    );
    
    const response = await app.fetch(request);
    expect(response.status).toBe(302); // Redirect
  });
});
```

### Debugging

#### Local Development
```bash
# Start with detailed logging
DEBUG=* pnpm run dev

# Start with remote KV access
pnpm run dev:remote
```

#### Logging Best Practices
```typescript
// Use structured logging
console.log('[OAuthController]', {
  action: 'handleCallbackRequest',
  storeId,
  configId,
  hasCode: !!code
});

// Log errors with context
console.error('[ConfigManagementController] Failed to delete config:', {
  storeId,
  error: error.message,
  stack: error.stack
});
```

> **💡 Tip**: Use consistent log prefixes to make debugging easier. Consider implementing a proper logging library for production.

## 🚀 Deployment Guide

### Pre-deployment Checklist

- [ ] All environment variables configured
- [ ] KV namespaces created and bound
- [ ] Tests passing
- [ ] Code linted and formatted
- [ ] Secrets stored securely

### Deployment Steps

1. **Build the Project**
```bash
pnpm run build
```

2. **Deploy to Cloudflare**
```bash
pnpm run deploy
```

3. **Verify Deployment**
```bash
# Check if service is responding
curl https://your-domain.com/

# Test OAuth2 callback (with test parameters)
curl "https://your-domain.com/oauth2/callback?code=test&state=12345"
```

### Environment Management

#### Development
```bash
# Use local KV for development
wrangler kv:namespace create "OAUTH2_SNAPCHAT_USERS" --preview
wrangler kv:namespace create "FEED_URLS" --preview
```

#### Production
```bash
# Create production KV namespaces
wrangler kv:namespace create "OAUTH2_SNAPCHAT_USERS"
wrangler kv:namespace create "FEED_URLS"

# Store secrets securely
wrangler secret put CLIENT_SECRET
wrangler secret put STATIC_API_KEY
```

### Monitoring

#### Health Checks
```typescript
// Add health check endpoint
app.get('/health', async (context) => {
  try {
    // Test KV access
    await context.env.OAUTH2_SNAPCHAT_USERS.list({ limit: 1 });
    
    return context.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      version: '1.0.0'
    });
  } catch (error) {
    return context.json({
      status: 'unhealthy',
      error: error.message
    }, 500);
  }
});
```

#### Metrics
- Monitor OAuth2 callback success rates
- Track API response times
- Monitor KV storage usage
- Alert on error rates

> **🔍 Note**: Cloudflare Workers provides built-in analytics. Use the Cloudflare dashboard to monitor your service performance.

## 🔧 Troubleshooting

### Common Issues

#### 1. OAuth2 Callback Errors

**Problem**: Callback returns 400 or 500 errors
```bash
# Check callback URL format
https://your-domain.com/oauth2/callback?code=abc123&state=12345&config_id=def456
```

**Solutions**:
- Verify redirect URI matches Snapchat app settings
- Check state parameter format
- Ensure all required parameters are present
- Validate environment variables

#### 2. Token Refresh Failures

**Problem**: Access tokens expire and refresh fails
```typescript
// Check refresh token validity
const refreshResponse = await fetch(OAUTH2_SNAPCHAT_ACCESS_TOKEN_URL, {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({
    grant_type: 'refresh_token',
    client_id: CLIENT_ID,
    client_secret: CLIENT_SECRET,
    refresh_token: refreshToken,
  }),
});

if (!refreshResponse.ok) {
  // Token is invalid, need re-authorization
  return redirectToReauthorization();
}
```

**Solutions**:
- Implement token refresh retry logic
- Handle refresh token expiration gracefully
- Redirect users to re-authorize when needed

#### 3. KV Storage Issues

**Problem**: Data not persisting or retrieval failing
```typescript
// Debug KV operations
const debugKV = async (context: Context, key: string) => {
  try {
    const value = await context.env.OAUTH2_SNAPCHAT_USERS.get(key);
    console.log(`KV Debug - Key: ${key}, Value:`, value);
    return value;
  } catch (error) {
    console.error(`KV Debug - Error for key ${key}:`, error);
    throw error;
  }
};
```

**Solutions**:
- Check KV namespace bindings
- Verify key naming conventions
- Handle KV operation errors gracefully
- Implement retry logic for eventual consistency

#### 4. API Rate Limiting

**Problem**: Snapchat API returns 429 (Too Many Requests)
```typescript
// Implement rate limiting
const rateLimitedFetch = async (url: string, options: RequestInit) => {
  const response = await fetch(url, options);
  
  if (response.status === 429) {
    const retryAfter = response.headers.get('Retry-After') || '60';
    await new Promise(resolve => setTimeout(resolve, parseInt(retryAfter) * 1000));
    return fetch(url, options); // Retry once
  }
  
  return response;
};
```

**Solutions**:
- Implement exponential backoff
- Cache API responses when possible
- Monitor API usage limits
- Queue requests when rate limited

### Debug Commands

```bash
# Check service status
curl -I https://your-domain.com/health

# Test OAuth2 flow
curl "https://your-domain.com/oauth2/callback?code=test&state=12345"

# Check store configuration
curl -H "Authorization: Bearer <token>" https://your-domain.com/store/config

# List all configurations (dev only)
curl https://your-domain.com/
```

### Log Analysis

```bash
# View Cloudflare Workers logs
wrangler tail

# Filter for specific errors
wrangler tail | grep "ERROR"

# Monitor OAuth2 callbacks
wrangler tail | grep "oauth2/callback"
```

> **💡 Tip**: Use structured logging to make debugging easier. Include request IDs, user IDs, and operation context in all log messages.

## 📋 Best Practices

### Security

1. **Token Management**
```typescript
// Never log sensitive tokens
console.log('Token refreshed for store:', storeId); // ✅ Good
console.log('New token:', accessToken); // ❌ Bad

// Validate tokens before use
const isValidToken = (token: string) => {
  return token && token.length > 10 && !token.includes('undefined');
};
```

2. **Input Validation**
```typescript
// Validate all inputs
const validateStoreId = (storeId: string) => {
  return /^\d+$/.test(storeId) && storeId.length > 0;
};

const validateConfigId = (configId: string) => {
  return /^[a-f0-9\-]+$/.test(configId) && configId.length > 0;
};
```

3. **Error Handling**
```typescript
// Don't expose internal errors
try {
  await sensitiveOperation();
} catch (error) {
  console.error('Internal error:', error);
  return context.json({ 
    status: 500, 
    message: 'An internal error occurred' 
  }, 500);
}
```

### Performance

1. **Caching**
```typescript
// Cache frequently accessed data
const getCachedConfig = async (context: Context, storeId: string) => {
  const cacheKey = `config:${storeId}`;
  let config = await context.env.CACHE.get(cacheKey);
  
  if (!config) {
    config = await fetchConfigFromKV(storeId);
    await context.env.CACHE.put(cacheKey, JSON.stringify(config), {
      expirationTtl: 300 // 5 minutes
    });
  }
  
  return config;
};
```

2. **Batch Operations**
```typescript
// Batch KV operations when possible
const batchUpdate = async (context: Context, updates: Array<{key: string, value: any}>) => {
  const promises = updates.map(({key, value}) => 
    context.env.KV.put(key, JSON.stringify(value))
  );
  await Promise.all(promises);
};
```

3. **Connection Pooling**
```typescript
// Reuse fetch connections
const apiClient = {
  async request(url: string, options: RequestInit) {
    return fetch(url, {
      ...options,
      keepalive: true,
      headers: {
        'Connection': 'keep-alive',
        ...options.headers
      }
    });
  }
};
```

### Code Quality

1. **Type Safety**
```typescript
// Use strict TypeScript
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true
  }
}
```

2. **E
