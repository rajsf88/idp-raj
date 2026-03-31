---
name: catalog-management
description: Use when defining catalog entities, writing catalog-info.yaml, creating entity processors or providers, configuring entity relationships, or managing the Backstage software catalog.
---

# Backstage Catalog Management

## Overview

Patterns for managing the Backstage Software Catalog - entity definitions, relationships, processors, providers, and ingestion configuration.

## When to Activate

- Writing or modifying `catalog-info.yaml` files
- Creating custom entity kinds or processors
- Setting up catalog providers (GitHub, GitLab, etc.)
- Defining entity relationships (ownerOf, dependsOn, etc.)
- Configuring entity ingestion rules

## Entity Structure

Every catalog entity follows this schema:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component          # Component, API, Resource, System, Domain, Group, User, Template, Location
metadata:
  name: my-service       # Unique within namespace, lowercase with hyphens
  namespace: default     # Optional, defaults to 'default'
  description: A brief description
  title: My Service      # Optional display name
  labels:
    team: platform
  annotations:
    github.com/project-slug: org/repo
    backstage.io/techdocs-ref: dir:.
  tags:
    - typescript
    - backend
  links:
    - url: https://dashboard.example.com
      title: Dashboard
      icon: dashboard
spec:
  type: service          # service, website, library, documentation
  lifecycle: production  # experimental, production, deprecated
  owner: group:platform-team
  system: my-system
  dependsOn:
    - resource:my-database
  providesApis:
    - my-api
```

## Entity Kinds

| Kind | Purpose | Required Spec Fields |
|------|---------|---------------------|
| Component | Software component | `type`, `lifecycle`, `owner` |
| API | API definition | `type`, `lifecycle`, `owner`, `definition` |
| Resource | Infrastructure | `type`, `owner` |
| System | Collection of components | `owner` |
| Domain | Business domain | `owner` |
| Group | Team/org unit | `type`, `children` |
| User | Individual person | `memberOf` |
| Template | Scaffolder template | `type`, `steps` |
| Location | Catalog source pointer | `type`, `target`/`targets` |

## Entity Relationships

```yaml
# Component depends on a resource
spec:
  dependsOn:
    - resource:default/my-database
    - component:default/auth-service

# Component provides/consumes APIs
spec:
  providesApis:
    - my-rest-api
  consumesApis:
    - payment-api

# System has components
spec:
  owner: group:platform-team
  # Components reference the system via spec.system
```

**Reference format:** `[kind:][[namespace/]name]`
- `my-component` (same kind assumed, default namespace)
- `component:my-component` (explicit kind)
- `component:other-namespace/my-component` (explicit namespace)

## API Entity Example

```yaml
apiVersion: backstage.io/v1alpha1
kind: API
metadata:
  name: my-rest-api
  description: My service REST API
spec:
  type: openapi          # openapi, asyncapi, graphql, grpc
  lifecycle: production
  owner: group:platform-team
  system: my-system
  definition: |
    openapi: "3.0.0"
    info:
      title: My API
      version: 1.0.0
    paths:
      /items:
        get:
          summary: List items
          responses:
            '200':
              description: Success
```

## Catalog Configuration

```yaml
# app-config.yaml
catalog:
  rules:
    - allow: [Component, System, API, Resource, Location]

  locations:
    # Local files
    - type: file
      target: ../../examples/entities.yaml

    # GitHub discovery (auto-discover repos)
    - type: github-discovery
      target: https://github.com/my-org/*/blob/main/catalog-info.yaml

    # URL reference
    - type: url
      target: https://github.com/org/repo/blob/main/catalog-info.yaml

  providers:
    github:
      myOrg:
        organization: 'my-org'
        catalogPath: '/catalog-info.yaml'
        schedule:
          frequency: { minutes: 30 }
          timeout: { minutes: 3 }
```

## Custom Processor

Processors transform or validate entities during ingestion:

```typescript
import { CatalogProcessor, CatalogProcessorEmit } from '@backstage/plugin-catalog-node';
import { Entity } from '@backstage/catalog-model';

export class MyProcessor implements CatalogProcessor {
  getProcessorName() {
    return 'MyProcessor';
  }

  async preProcessEntity(
    entity: Entity,
    _location: LocationSpec,
    emit: CatalogProcessorEmit,
  ): Promise<Entity> {
    if (entity.kind === 'Component' && !entity.metadata.tags?.length) {
      return {
        ...entity,
        metadata: {
          ...entity.metadata,
          tags: ['untagged'],
        },
      };
    }
    return entity;
  }

  async validateEntityKind(entity: Entity): Promise<boolean> {
    // Return true if you handle this kind, false to pass to next processor
    return false;
  }
}
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `metadata.name` with uppercase or spaces | Use lowercase with hyphens only |
| Missing `spec.owner` | Every entity needs an owner reference |
| Wrong relationship ref format | Use `kind:namespace/name` format |
| `apiVersion` typo | Must be exactly `backstage.io/v1alpha1` |
| Location target wrong path | Paths are relative to backend process, not repo root |
| Missing `type` in rules allow list | Add the kind to `catalog.rules[].allow` |
