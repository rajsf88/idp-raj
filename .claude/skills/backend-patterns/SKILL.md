---
name: backend-patterns
description: Use when creating backend plugins, registering modules, adding database migrations, configuring the Backstage backend system, or implementing service-to-service communication in Backstage.
---

# Backstage Backend Patterns

## Overview

Patterns for the Backstage New Backend System. Covers plugin registration, module creation, database access, config schema, and the plugin/module lifecycle.

## When to Activate

- Adding a new backend plugin to `packages/backend/src/index.ts`
- Creating a custom backend plugin or module
- Working with database migrations
- Implementing service-to-service auth
- Adding config schema validation
- Creating backend API routes

## Backend Architecture

```
packages/backend/src/index.ts    # Plugin registration
plugins/                          # Custom plugins (empty - to be created)
app-config.yaml                  # Runtime configuration
app-config.production.yaml       # Production overrides
```

### Plugin Registration

The backend uses `createBackend()` with dynamic imports:

```typescript
import { createBackend } from '@backstage/backend-defaults';

const backend = createBackend();

// Core plugins
backend.add(import('@backstage/plugin-app-backend'));
backend.add(import('@backstage/plugin-catalog-backend'));
backend.add(import('@backstage/plugin-auth-backend'));

// Modules extend plugins
backend.add(import('@backstage/plugin-auth-backend-module-github-provider'));

backend.start();
```

**Key rule:** Plugins are standalone. Modules extend a specific plugin. A module always targets one plugin via `pluginId`.

## Creating a Backend Plugin

```typescript
import {
  coreServices,
  createBackendPlugin,
} from '@backstage/backend-plugin-api';

export const myPlugin = createBackendPlugin({
  pluginId: 'my-plugin',
  register(env) {
    env.registerInit({
      deps: {
        logger: coreServices.logger,
        database: coreServices.database,
        config: coreServices.rootConfig,
        httpRouter: coreServices.httpRouter,
        auth: coreServices.auth,
        httpAuth: coreServices.httpAuth,
      },
      async init({ logger, database, config, httpRouter, auth, httpAuth }) {
        const db = await database.getClient();
        // Run migrations
        await db.migrate.latest({
          directory: path.resolve(__dirname, 'migrations'),
        });

        const router = Router();
        router.get('/health', (_, res) => res.json({ status: 'ok' }));

        router.get('/items', async (req, res) => {
          // Verify caller credentials
          const credentials = await httpAuth.credentials(req);
          const items = await db('items').select('*');
          res.json(items);
        });

        httpRouter.use(router);
        httpRouter.addAuthPolicy({
          path: '/health',
          allow: 'unauthenticated',
        });
      },
    });
  },
});
```

## Creating a Backend Module

Modules extend existing plugins (e.g., adding a catalog processor):

```typescript
import { createBackendModule } from '@backstage/backend-plugin-api';
import { catalogProcessingExtensionPoint } from '@backstage/plugin-catalog-node';

export const catalogModuleCustomProcessor = createBackendModule({
  pluginId: 'catalog',  // Must match target plugin
  moduleId: 'custom-processor',
  register(env) {
    env.registerInit({
      deps: {
        catalog: catalogProcessingExtensionPoint,
        logger: coreServices.logger,
      },
      async init({ catalog, logger }) {
        catalog.addProcessor(new MyCustomProcessor(logger));
      },
    });
  },
});
```

## Core Services Reference

| Service | Purpose |
|---------|---------|
| `coreServices.logger` | Structured logging |
| `coreServices.database` | Knex database client |
| `coreServices.rootConfig` | App config access |
| `coreServices.httpRouter` | Express router mounting |
| `coreServices.auth` | Service-to-service auth |
| `coreServices.httpAuth` | HTTP request auth |
| `coreServices.scheduler` | Cron-style task scheduling |
| `coreServices.cache` | Cache manager |
| `coreServices.permissions` | Permission checks |
| `coreServices.discovery` | Service URL discovery |
| `coreServices.urlReader` | Read URLs (git, http) |

## Database Patterns

Use Knex for migrations and queries:

```typescript
// migrations/20240101_create_items.ts
import { Knex } from 'knex';

export async function up(knex: Knex): Promise<void> {
  await knex.schema.createTable('items', table => {
    table.string('id').primary();
    table.string('name').notNullable();
    table.string('owner');
    table.timestamps(true, true);
  });
}

export async function down(knex: Knex): Promise<void> {
  await knex.schema.dropTable('items');
}
```

**Rules:**
- Always write both `up` and `down` migrations
- Use `better-sqlite3` for dev, `pg` for production
- Test migrations against both databases
- Never use raw SQL for cross-database compatibility (use Knex query builder)

## Config Schema

Define schema for your plugin's config:

```typescript
import { createBackendPlugin } from '@backstage/backend-plugin-api';

export const myPlugin = createBackendPlugin({
  pluginId: 'my-plugin',
  register(env) {
    // Config is read from app-config.yaml under your plugin key
    env.registerInit({
      deps: { config: coreServices.rootConfig },
      async init({ config }) {
        const myConfig = config.getOptionalConfig('myPlugin');
        const apiUrl = myConfig?.getString('apiUrl');
        const enabled = myConfig?.getOptionalBoolean('enabled') ?? true;
      },
    });
  },
});
```

```yaml
# app-config.yaml
myPlugin:
  apiUrl: https://api.example.com
  enabled: true
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using `any` for service deps | Import proper types from `@backstage/backend-plugin-api` |
| Hardcoding config values | Use `coreServices.rootConfig` with `${ENV_VAR}` in YAML |
| Missing auth on routes | Use `httpAuth.credentials(req)` and define auth policies |
| SQLite-only SQL syntax | Use Knex query builder for cross-db compatibility |
| Not registering module in backend | Add `backend.add(import('./plugins/my-module'))` to index.ts |
| Forgetting down migrations | Always implement rollback in `down()` |
