---
name: security-review
description: Use when adding authentication providers, configuring permissions, handling secrets in app-config, setting up proxy endpoints, modifying CORS/CSP, or implementing authorization policies in Backstage.
---

# Backstage Security Review

## Overview

Security checklist and patterns specific to Backstage IDP. Covers auth providers, permission framework, secrets management in app-config, CSP/CORS, proxy security, and catalog access control.

## When to Activate

- Adding or modifying auth providers in `app-config.yaml`
- Implementing permission policies (replacing allow-all)
- Configuring proxy endpoints for internal services
- Handling secrets (`${ENV_VAR}` references in config)
- Modifying CSP or CORS settings
- Setting up GitHub integration tokens
- Enabling service-to-service auth
- Creating scaffolder templates that execute actions

## Security Checklist

### 1. Secrets in App Config

**Never hardcode secrets.** Use `${ENV_VAR}` substitution syntax.

```yaml
# BAD - hardcoded token
integrations:
  github:
    - host: github.com
      token: ghp_xxxxxxxxxxxx

# GOOD - environment variable
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}
```

**Verify:** No secrets in `app-config.yaml` (committed). Only in `app-config.local.yaml` (gitignored) or env vars.

Files to check: `app-config.yaml`, `app-config.production.yaml`, `app-config.local.yaml`

### 2. Auth Providers

- **Never use guest provider in production.** It's for development only.
- Configure a real provider (GitHub, Google, Okta, etc.) for production.
- Enable `signIn.resolvers` to map external identities to Backstage users.
- Use `dangerouslyAllowSignInWithoutUserInCatalog` only during initial setup.

```yaml
# Production auth example
auth:
  providers:
    github:
      development:
        clientId: ${AUTH_GITHUB_CLIENT_ID}
        clientSecret: ${AUTH_GITHUB_CLIENT_SECRET}
        signIn:
          resolvers:
            - resolver: usernameMatchingUserEntityName
```

### 3. Permission Framework

The current setup uses `allow-all-policy` - **replace before production.**

```typescript
// BAD - allows everything
backend.add(
  import('@backstage/plugin-permission-backend-module-allow-all-policy'),
);

// GOOD - custom policy
backend.add(import('./plugins/permission-policy'));
```

Implement policies for:
- Catalog entity read/write/delete
- Scaffolder template execution
- TechDocs publish
- Kubernetes resource access

### 4. Backend Service-to-Service Auth

Enable for production to prevent unauthenticated backend API access:

```yaml
backend:
  auth:
    keys:
      - secret: ${BACKEND_SECRET}
```

### 5. CSP and CORS

```yaml
backend:
  csp:
    connect-src: ["'self'", 'http:', 'https:']
    # Lock down in production:
    # connect-src: ["'self'", 'https://your-domain.com']
  cors:
    origin: http://localhost:3000  # Change to production URL
    methods: [GET, HEAD, PATCH, POST, PUT, DELETE]
    credentials: true
```

**Production hardening:**
- Restrict `connect-src` to known domains
- Set CORS `origin` to your production frontend URL
- Remove `http:` from CSP directives

### 6. Proxy Endpoints

Proxy endpoints expose internal services through Backstage. Each is an attack surface.

```yaml
proxy:
  endpoints:
    '/internal-api':
      target: 'https://internal.example.com'
      changeOrigin: true
      headers:
        Authorization: Bearer ${INTERNAL_API_TOKEN}
      allowedMethods: ['GET']  # Restrict methods
```

- Always restrict `allowedMethods`
- Never expose admin/mutation endpoints without auth
- Use `allowedHeaders` to limit header forwarding

### 7. Scaffolder Template Security

Templates can execute arbitrary actions (shell commands, GitHub API calls). Review:
- `fetch:plain` / `fetch:template` sources - are they trusted?
- `github:actions:dispatch` - what workflows are triggered?
- Custom actions - do they validate inputs?
- `publish:github` - are repo permissions appropriate?

### 8. Catalog Entity Validation

- Validate `catalog-info.yaml` schemas before ingestion
- Restrict `catalog.rules` to expected entity kinds
- Use `catalog.locations` carefully - external URLs can inject entities

```yaml
catalog:
  rules:
    - allow: [Component, System, API, Resource, Location]
  # Be explicit about what entity kinds are allowed
```

### 9. Kubernetes Plugin Security

- Use RBAC-restricted ServiceAccounts for cluster access
- Never use cluster-admin tokens
- Configure `kubernetes.clusterLocatorMethods` with least-privilege

### 10. Database Security

- Use PostgreSQL in production (not SQLite/in-memory)
- Enable SSL for database connections
- Use dedicated database users with minimal privileges

## Pre-Deployment Checklist

| Item | Status |
|------|--------|
| Guest auth provider removed | |
| Real auth provider configured | |
| Permission policy implemented (not allow-all) | |
| Backend auth keys set | |
| CSP locked to production domains | |
| CORS origin set to production URL | |
| All secrets use `${ENV_VAR}` syntax | |
| No secrets in committed config files | |
| Proxy endpoints method-restricted | |
| Scaffolder templates reviewed | |
| Kubernetes ServiceAccount least-privilege | |
| PostgreSQL with SSL in production | |
| `app-config.local.yaml` in .gitignore | |
