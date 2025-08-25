# Multi-Environment Worker

This project demonstrates a **pure multi-environment configuration** for Cloudflare Workers. All bindings are defined within specific environments (dev, staging, production) with no top-level defaults. This approach provides strict environment separation and explicit configuration for each deployment target.

## Project Overview

This Cloudflare Worker responds with "Hello World!" and showcases how to structure Workers with dedicated environment configurations:

- **Development Environment**: `dev` environment for local development
- **Staging Environment**: `staging` environment for testing and validation
- **Production Environment**: `production` environment for live deployment
- **Explicit Configuration**: All bindings must be explicitly defined per environment
- **Environment Isolation**: Complete separation between environment resources

## Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm, pnpm, or yarn
- Cloudflare account with Workers enabled

### Installation

```bash
npm install
# or
pnpm install
```

### Development

Start the development server for each environment:

```bash
# Development environment
npm run dev:dev
pnpm dev:dev

# Staging environment  
npm run dev:staging
pnpm dev:staging

# Production environment
npm run dev:production
pnpm dev:production
```

Visit `http://localhost:8787` to see your worker in action.

### Deployment

Deploy to specific environments:

```bash
# Deploy to development
npm run deploy:dev
pnpm deploy:dev

# Deploy to staging
npm run deploy:staging  
pnpm deploy:staging

# Deploy to production
npm run deploy:production
pnpm deploy:production
```

### Testing

Run the test suite:

```bash
npm test
```

## Environment Configuration

This project uses **environment-only bindings** in `wrangler.jsonc`:

```jsonc
{
  "env": {
    "dev": { /* dev-specific bindings */ },
    "staging": { /* staging-specific bindings */ },
    "production": { /* production-specific bindings */ }
  }
}
```

### Available Environments

| Environment | Purpose | Command Examples |
|-------------|---------|------------------|
| `dev` | Local development and feature testing | `dev:dev`, `deploy:dev` |
| `staging` | Integration testing and validation | `dev:staging`, `deploy:staging` |
| `production` | Live production deployment | `dev:production`, `deploy:production` |

### Bindings Per Environment

Each environment has identical binding structures but can use different resource IDs:

| Type | Binding Name | Resource | Notes |
|------|-------------|----------|-------|
| KV | `MY_NAMESPACE` | Key-value storage | Environment-specific namespace ID |
| D1 | `MY_DATABASE` | SQL database (`my-database`) | Environment-specific database ID |
| R2 | `MY_BUCKET` | Object storage (`my-bucket`) | Environment-specific bucket |

## Scripts Overview

| Script | Command | Environment | Purpose |
|--------|---------|-------------|---------|
| `dev:dev` | `wrangler dev -e dev` | Development | Local dev server |
| `dev:staging` | `wrangler dev -e staging` | Staging | Local staging simulation |
| `dev:production` | `wrangler dev -e production` | Production | Local production simulation |
| `deploy:dev` | `wrangler deploy -e dev` | Development | Deploy to dev environment |
| `deploy:staging` | `wrangler deploy -e staging` | Staging | Deploy to staging environment |
| `deploy:production` | `wrangler deploy -e production` | Production | Deploy to production environment |

## Type Generation

Generate TypeScript types for your bindings:

```bash
npm run cf-typegen
```

This creates type definitions based on your `wrangler.jsonc` configuration.

## Project Structure

```
multi-environment/
├── src/
│   └── index.ts          # Main Worker code
├── test/
│   ├── index.spec.ts     # Worker tests
│   └── env.d.ts          # Test environment types
├── wrangler.jsonc        # Worker configuration (environment-only)
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## Configuration Benefits

This multi-environment approach offers several advantages:

- **Complete Isolation**: Each environment uses separate resources
- **Explicit Configuration**: No ambiguity about which bindings apply
- **Environment Parity**: Consistent structure across all environments
- **Safe Deployments**: Required environment specification prevents accidental deployments
- **Resource Management**: Easy to manage different resource instances per environment

## Key Differences from Other Patterns

### vs. No Environments
- **Environment Isolation**: Separate resources for each deployment stage
- **Explicit Targeting**: Must specify environment for all operations
- **Resource Separation**: No shared resources between environments

### vs. Top-Level with Environment
- **No Defaults**: All bindings must be explicitly defined per environment
- **Strict Separation**: No fallback to top-level configuration
- **Environment Required**: All commands must specify an environment

## Best Practices

1. **Environment Naming**: Use consistent naming across dev, staging, production
2. **Resource IDs**: Use different resource instances for each environment
3. **Script Naming**: Follow the pattern `action:environment` for clarity
4. **Configuration Sync**: Keep binding structures identical across environments
5. **Documentation**: Document environment-specific resource IDs and purposes

## Learn More

- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Wrangler Configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
- [Environment Configuration](https://developers.cloudflare.com/workers/wrangler/configuration/#environments)
