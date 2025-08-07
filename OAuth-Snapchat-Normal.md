
# OAuth2 Snapchat - Functional Documentation

## Project Overview

The **OAuth2 Snapchat** project is a Cloudflare Workers-based microservice that handles OAuth2 authentication and integration with Snapchat's advertising platform. It serves as a bridge between Salla's e-commerce platform and Snapchat's advertising APIs, enabling merchants to connect their stores to Snapchat for advertising purposes.

## Architecture

- **Platform**: Cloudflare Workers (Serverless)
- **Framework**: Hono.js (Lightweight web framework)
- **Language**: TypeScript
- **Storage**: Cloudflare KV (Key-Value storage)
- **Authentication**: OAuth2 with Snapchat

## Core Functionality

### 1. OAuth2 Authentication Flow

The service handles the complete OAuth2 authentication flow with Snapchat:

- **Authorization Request**: Redirects users to Snapchat's authorization endpoint
- **Callback Handling**: Processes the authorization code returned by Snapchat
- **Token Management**: Exchanges authorization codes for access/refresh tokens
- **Token Refresh**: Automatically refreshes expired access tokens

### 2. Store Configuration Management

Manages store-specific configurations and integrations:

- **Store Registration**: Associates Snapchat configurations with Salla store IDs
- **Configuration Storage**: Stores OAuth tokens, business extension configs, and metadata
- **Configuration Updates**: Handles updates to existing store configurations
- **Configuration Deletion**: Removes store configurations and associated resources

### 3. Snapchat Integration Features

#### Business Extension Configuration
- Retrieves and stores business extension configuration data
- Manages organization IDs, ad account IDs, and pixel IDs
- Handles CAPI (Conversion API) token management

#### Catalog Management
- **Catalog Creation**: Creates product catalogs in Snapchat Ads
- **Catalog Deletion**: Removes catalogs when configurations are deleted
- **Event Source Configuration**: Links pixel IDs to catalogs for tracking

#### Product Feed Management
- **Feed Creation**: Creates product feeds with scheduled updates
- **Feed Configuration**: Sets up daily/hourly/weekly feed refresh schedules
- **Feed Deletion**: Removes product feeds when catalogs are disconnected

#### Profile Management
- **Public Profile Retrieval**: Fetches Snapchat public profiles for organizations
- **Profile Storage**: Stores profile information for display purposes

## API Endpoints

### Authentication Endpoints

#### `GET /oauth2/callback`
- **Purpose**: Handles OAuth2 callback from Snapchat
- **Parameters**: 
  - `code`: Authorization code from Snapchat
  - `state`: Store ID and configuration ID
- **Response**: Redirects to Salla dashboard with success/error status

#### `GET /accounts/oauth2/token`
- **Purpose**: Mock endpoint for testing token generation
- **Response**: Returns mock access and refresh tokens

### Store Management Endpoints

#### `GET /store/config`
- **Purpose**: Retrieves store configuration (Bearer token auth)
- **Headers**: `Authorization: Bearer <token>`
- **Response**: Store configuration data including tokens, catalogs, and feeds

#### `GET /store/:id/config`
- **Purpose**: Retrieves store configuration by ID (API key auth)
- **Headers**: `Authorization: <static_api_key>`
- **Parameters**: `id` - Store ID
- **Response**: Store configuration data

#### `POST /store/config`
- **Purpose**: Creates or updates store configuration from existing config
- **Headers**: `Authorization: <static_api_key>`
- **Body**: `{ store_id, config_id, refresh_token, code }`
- **Response**: Success/failure status

#### `DELETE /config/delete`
- **Purpose**: Deletes store configuration and associated resources
- **Headers**: `Authorization: Bearer <token>`
- **Response**: Deletion confirmation

### Catalog Management Endpoints

#### `POST /store/catalog/connect`
- **Purpose**: Connects store catalog to Snapchat
- **Headers**: `Authorization: Bearer <token>`
- **Response**: Catalog connection status and product feed URL

#### `DELETE /store/catalog/disconnect`
- **Purpose**: Disconnects store catalog from Snapchat
- **Headers**: `Authorization: Bearer <token>`
- **Response**: Disconnection confirmation

### Utility Endpoints

#### `GET /`
- **Purpose**: Lists all stored configurations (development/testing)
- **Response**: Array of store configurations

#### `GET /check/:store`
- **Purpose**: Checks if store configuration exists
- **Parameters**: `store` - Store ID
- **Response**: Store existence status and configuration data

## Data Storage

### KV Namespaces

#### `OAUTH2_SNAPCHAT_USERS`
Stores store-specific OAuth2 data:
- `access_token`: Snapchat access token
- `refresh_token`: Snapchat refresh token
- `config_id`: Business extension configuration ID
- `buisnessExtensionConfigurationResponseData`: Complete business extension config
- `catalog`: Created catalog information
- `product_feed`: Product feed configuration
- `profiles`: Public profile data
- `createdAt`: Record creation timestamp
- `updatedAt`: Record last update timestamp

#### `FEED_URLS`
Stores product feed URLs by store ID for persistence across operations.

## Key Features

### 1. Token Management
- Automatic token refresh using refresh tokens
- Secure token storage in Cloudflare KV
- Token validation and error handling

### 2. Error Handling
- Comprehensive error responses with appropriate HTTP status codes
- Detailed error logging for debugging
- Graceful fallbacks for API failures

### 3. Security
- Bearer token authentication for user requests
- Static API key authentication for system requests
- CORS configuration for cross-origin requests
- Secure token storage and transmission

### 4. Integration Points
- **Salla Platform**: Integration with Salla's marketing tools
- **Snapchat Ads API**: Catalog and product feed management
- **Snapchat Business API**: Profile and organization management
- **Marketing Integration API**: Pixel and conversion tracking setup

## Environment Configuration

### Required Environment Variables
- `CLIENT_SECRET`: Snapchat OAuth2 client secret
- `CLIENT_ID`: Snapchat OAuth2 client ID
- `SNAPCHAT_REDIRECT_URL`: OAuth2 callback URL
- `OAUTH2_SNAPCHAT_ACCESS_TOKEN_URL`: Snapchat token endpoint
- `PIXEL_API_ENDPOINT`: Salla marketing integration endpoint
- `STATIC_API_KEY`: API key for system authentication
- `SNAPCHAT_ADS_API_BASE_URL`: Snapchat Ads API base URL
- `SNAPCHAT_BUSINESS_API_BASE_URL`: Snapchat Business API base URL

### KV Namespace Bindings
- `OAUTH2_SNAPCHAT_USERS`: User data storage
- `FEED_URLS`: Product feed URL storage

## Development and Deployment

### Local Development
```bash
pnpm run dev          # Start local development server
pnpm run dev:remote   # Start with remote KV access
pnpm run test         # Run tests
pnpm run build        # Build for production
```

### Deployment
```bash
pnpm run deploy       # Deploy to Cloudflare Workers
```

### Code Quality
- TypeScript for type safety
- ESLint for code linting
- Prettier for code formatting
- Vitest for testing
- Coverage reporting

## Use Cases

1. **Merchant Onboarding**: New merchants connecting their Salla stores to Snapchat advertising
2. **Catalog Management**: Creating and managing product catalogs for Snapchat ads
3. **Product Feed Automation**: Setting up automated product feed updates
4. **Configuration Management**: Updating and maintaining store configurations
5. **Integration Cleanup**: Removing store integrations and associated resources

This service is a critical component in Salla's advertising ecosystem, enabling seamless integration between e-commerce stores and Snapchat's advertising platform.
