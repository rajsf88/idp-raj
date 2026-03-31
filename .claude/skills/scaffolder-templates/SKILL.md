---
name: scaffolder-templates
description: Use when creating or modifying Backstage software templates, writing custom scaffolder actions, defining template YAML with steps/parameters, or integrating templates with GitHub.
---

# Backstage Scaffolder Templates

## Overview

Patterns for creating Backstage Software Templates - the self-service mechanism for scaffolding new projects, components, and resources. Covers template YAML structure, built-in actions, custom actions, and GitHub integration.

## When to Activate

- Creating a new software template
- Adding parameters or steps to existing templates
- Writing custom scaffolder actions
- Integrating templates with GitHub (repos, PRs, workflows)
- Debugging template execution failures

## Template Structure

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: create-service
  title: Create a New Service
  description: Scaffolds a new microservice with CI/CD
  tags:
    - typescript
    - backend
spec:
  owner: group:platform-team
  type: service

  parameters:
    - title: Service Details
      required:
        - name
        - owner
      properties:
        name:
          title: Service Name
          type: string
          pattern: '^[a-z][a-z0-9-]*$'
          description: Lowercase with hyphens
        owner:
          title: Owner
          type: string
          ui:field: OwnerPicker
          ui:options:
            catalogFilter:
              kind: [Group, User]
        description:
          title: Description
          type: string

    - title: Infrastructure
      properties:
        database:
          title: Database
          type: string
          enum: [postgres, none]
          default: none
        kubernetes:
          title: Deploy to Kubernetes
          type: boolean
          default: true

  steps:
    - id: fetch-template
      name: Fetch Template Skeleton
      action: fetch:template
      input:
        url: ./skeleton
        values:
          name: ${{ parameters.name }}
          owner: ${{ parameters.owner }}
          description: ${{ parameters.description }}

    - id: publish
      name: Publish to GitHub
      action: publish:github
      input:
        allowedHosts: ['github.com']
        repoUrl: github.com?owner=my-org&repo=${{ parameters.name }}
        description: ${{ parameters.description }}
        defaultBranch: main
        repoVisibility: internal

    - id: register
      name: Register in Catalog
      action: catalog:register
      input:
        repoContentsUrl: ${{ steps['publish'].output.repoContentsUrl }}
        catalogInfoPath: /catalog-info.yaml

  output:
    links:
      - title: Repository
        url: ${{ steps['publish'].output.remoteUrl }}
      - title: Catalog Entry
        icon: catalog
        entityRef: ${{ steps['register'].output.entityRef }}
```

## Parameter Types

### Built-in UI Fields

| Field | Purpose |
|-------|---------|
| `OwnerPicker` | Select a User or Group from catalog |
| `EntityPicker` | Select any catalog entity |
| `RepoUrlPicker` | GitHub/GitLab repo URL builder |
| `OwnedEntityPicker` | Entities owned by current user |

```yaml
properties:
  repoUrl:
    title: Repository
    type: string
    ui:field: RepoUrlPicker
    ui:options:
      allowedHosts:
        - github.com
      allowedOwners:
        - my-org
```

### Conditional Parameters

```yaml
properties:
  database:
    type: string
    enum: [postgres, mysql, none]
  databaseName:
    type: string
    title: Database Name
dependencies:
  database:
    oneOf:
      - properties:
          database:
            const: none
      - properties:
          database:
            enum: [postgres, mysql]
          databaseName:
            title: Database Name
        required:
          - databaseName
```

## Built-in Actions

| Action | Purpose |
|--------|---------|
| `fetch:plain` | Copy files without templating |
| `fetch:template` | Copy + Nunjucks templating |
| `publish:github` | Create GitHub repository |
| `publish:github:pull-request` | Create a pull request |
| `catalog:register` | Register entity in catalog |
| `catalog:write` | Write catalog-info.yaml |
| `github:actions:dispatch` | Trigger GitHub Actions workflow |
| `debug:log` | Log values for debugging |
| `debug:wait` | Pause execution |
| `fs:delete` | Delete files from workspace |
| `fs:rename` | Rename files in workspace |

## Custom Scaffolder Action

```typescript
import { createTemplateAction } from '@backstage/plugin-scaffolder-node';

export const createMyAction = () =>
  createTemplateAction<{
    name: string;
    config: Record<string, string>;
  }>({
    id: 'my-org:create-resource',
    schema: {
      input: {
        type: 'object',
        required: ['name'],
        properties: {
          name: { type: 'string', title: 'Resource Name' },
          config: { type: 'object', title: 'Configuration' },
        },
      },
      output: {
        type: 'object',
        properties: {
          resourceId: { type: 'string', title: 'Created Resource ID' },
        },
      },
    },
    async handler(ctx) {
      ctx.logger.info(`Creating resource: ${ctx.input.name}`);

      // Access the workspace directory
      const workspacePath = ctx.workspacePath;

      // Do work...
      const resourceId = await createResource(ctx.input.name, ctx.input.config);

      // Set outputs for subsequent steps
      ctx.output('resourceId', resourceId);
    },
  });
```

Register the action as a backend module:

```typescript
import { createBackendModule } from '@backstage/backend-plugin-api';
import { scaffolderActionsExtensionPoint } from '@backstage/plugin-scaffolder-node';

export const scaffolderModuleMyAction = createBackendModule({
  pluginId: 'scaffolder',
  moduleId: 'my-action',
  register(env) {
    env.registerInit({
      deps: { scaffolder: scaffolderActionsExtensionPoint },
      async init({ scaffolder }) {
        scaffolder.addActions(createMyAction());
      },
    });
  },
});
```

## Template Skeleton (Nunjucks)

Files in `./skeleton/` are processed with Nunjucks:

```
skeleton/
  catalog-info.yaml    # Uses ${{ values.name }}
  package.json
  src/
    index.ts
```

```yaml
# skeleton/catalog-info.yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: ${{ values.name }}
  description: ${{ values.description }}
spec:
  type: service
  lifecycle: experimental
  owner: ${{ values.owner }}
```

**Nunjucks syntax in templates:** `${{ values.name }}`, `{% if values.database %}`, `{% for item in values.items %}`

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Using `${{ parameters.x }}` in skeleton | Use `${{ values.x }}` - values are passed from fetch:template input |
| Missing `allowedHosts` in RepoUrlPicker | Required for security - list allowed Git hosts |
| Wrong step output reference | Use `${{ steps['step-id'].output.key }}` with quotes around ID |
| Template YAML syntax errors | Validate with `debug:log` action before complex steps |
| Not registering custom actions | Must add as scaffolder backend module |
