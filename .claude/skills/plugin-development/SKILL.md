---
name: plugin-development
description: Use when creating new Backstage plugins (frontend or backend), adding extension points, defining APIs, setting up routes, or scaffolding plugin structure from scratch.
---

# Backstage Plugin Development

## Overview

Complete guide for creating Backstage plugins - both frontend and backend. Covers scaffolding, extension points, API definitions, route refs, and the full plugin lifecycle.

## When to Activate

- Creating a new plugin from scratch
- Adding extension points to existing plugins
- Defining utility APIs
- Setting up cross-plugin communication
- Scaffolding plugin directory structure

## Plugin Scaffolding

Use the Backstage CLI to scaffold:

```bash
# Frontend plugin
yarn new --select plugin

# Backend plugin
yarn new --select backend-plugin
```

This creates the standard structure under `plugins/`:

```
plugins/my-plugin/
  src/
    index.ts              # Public exports
    plugin.ts             # Plugin definition
    routes.ts             # Route refs
    components/
      MyPage/
        MyPage.tsx
        MyPage.test.tsx
        index.ts
    api/
      MyApi.ts            # API client
      MyApi.test.ts
  package.json
  README.md
```

## Frontend Plugin Structure

### 1. Define Route Refs

```typescript
// src/routes.ts
import { createRouteRef, createSubRouteRef } from '@backstage/frontend-plugin-api';

export const rootRouteRef = createRouteRef({ id: 'my-plugin' });
export const detailRouteRef = createSubRouteRef({
  id: 'my-plugin:detail',
  parent: rootRouteRef,
  path: '/:id',
});
```

### 2. Define the Plugin

```typescript
// src/plugin.ts
import {
  createPlugin,
  createPageExtension,
  createNavItemExtension,
} from '@backstage/frontend-plugin-api';
import { rootRouteRef } from './routes';

const myPage = createPageExtension({
  defaultPath: '/my-plugin',
  loader: () => import('./components/MyPage').then(m => <m.MyPage />),
});

const myNavItem = createNavItemExtension({
  icon: ExtensionIcon,
  title: 'My Plugin',
  routeRef: rootRouteRef,
});

export default createPlugin({
  id: 'my-plugin',
  extensions: [myPage, myNavItem],
  routes: {
    root: rootRouteRef,
    detail: detailRouteRef,
  },
});
```

### 3. Define a Utility API

```typescript
// src/api/MyApi.ts
import { createApiRef } from '@backstage/core-plugin-api';

export interface MyApi {
  getItems(): Promise<Item[]>;
  getItem(id: string): Promise<Item>;
}

export const myApiRef = createApiRef<MyApi>({
  id: 'plugin.my-plugin.api',
});

export class MyApiClient implements MyApi {
  private readonly fetchApi: FetchApi;
  private readonly discoveryApi: DiscoveryApi;

  constructor(options: { fetchApi: FetchApi; discoveryApi: DiscoveryApi }) {
    this.fetchApi = options.fetchApi;
    this.discoveryApi = options.discoveryApi;
  }

  async getItems(): Promise<Item[]> {
    const baseUrl = await this.discoveryApi.getBaseUrl('my-plugin');
    const response = await this.fetchApi.fetch(`${baseUrl}/items`);
    if (!response.ok) throw new Error(`Failed: ${response.statusText}`);
    return response.json();
  }

  async getItem(id: string): Promise<Item> {
    const baseUrl = await this.discoveryApi.getBaseUrl('my-plugin');
    const response = await this.fetchApi.fetch(`${baseUrl}/items/${id}`);
    if (!response.ok) throw new Error(`Failed: ${response.statusText}`);
    return response.json();
  }
}
```

### 4. Register the API

```typescript
// In plugin definition
import { createApiExtension, createApiFactory } from '@backstage/frontend-plugin-api';
import { fetchApiRef, discoveryApiRef } from '@backstage/core-plugin-api';

const myApiExtension = createApiExtension({
  factory: createApiFactory({
    api: myApiRef,
    deps: { fetchApi: fetchApiRef, discoveryApi: discoveryApiRef },
    factory: ({ fetchApi, discoveryApi }) =>
      new MyApiClient({ fetchApi, discoveryApi }),
  }),
});
```

## Backend Plugin Structure

```
plugins/my-plugin-backend/
  src/
    index.ts              # Public exports
    plugin.ts             # createBackendPlugin
    router.ts             # Express routes
    database/
      migrations/         # Knex migrations
      MyStore.ts          # Data access layer
    service/
      MyService.ts        # Business logic
  package.json
```

### Layered Architecture

```
HTTP Routes (router.ts)
    ↓
Business Logic (service/MyService.ts)
    ↓
Data Access (database/MyStore.ts)
    ↓
Database (Knex via coreServices.database)
```

## Plugin Package.json

```json
{
  "name": "@internal/plugin-my-plugin",
  "backstage": {
    "role": "frontend-plugin"
  },
  "dependencies": {
    "@backstage/core-components": "^0.18.8",
    "@backstage/core-plugin-api": "^1.12.4",
    "@backstage/frontend-plugin-api": "^0.15.1"
  }
}
```

Valid roles: `frontend-plugin`, `backend-plugin`, `backend-plugin-module`, `frontend-plugin-module`, `common-library`, `node-library`

## Extension Points (Backend)

Expose extension points so other modules can extend your plugin:

```typescript
import { createExtensionPoint } from '@backstage/backend-plugin-api';

export interface MyExtensionPoint {
  addProcessor(processor: MyProcessor): void;
}

export const myExtensionPoint = createExtensionPoint<MyExtensionPoint>({
  id: 'my-plugin.processors',
});
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Plugin ID mismatch between frontend/backend | Use same ID (e.g., `my-plugin`) for both |
| Missing `backstage.role` in package.json | Required for CLI to handle the package correctly |
| Importing backend code in frontend | Keep separate packages, communicate via API |
| Not exporting plugin as default | Frontend plugins must be `export default createPlugin(...)` |
| Missing route ref registration | Register all route refs in `createPlugin({ routes: {...} })` |
