---
name: code-review
description: Use when reviewing PRs, completing features, or before merging code in a Backstage IDP repository. Covers plugin contracts, config schema, permissions, catalog entities, and Backstage-specific quality gates.
---

# Backstage Code Review

## Overview

Code review checklist tailored for Backstage IDP development. Ensures plugin contracts are respected, configurations are valid, permissions are enforced, and Backstage conventions are followed.

## When to Activate

- Reviewing a pull request
- Before merging a feature branch
- After completing a plugin or module implementation
- When modifying shared configuration

## Review Checklist

### 1. Plugin & Module Contracts

- [ ] Backend plugins use `createBackendPlugin` with proper `pluginId`
- [ ] Backend modules target the correct `pluginId` they extend
- [ ] Frontend plugins use `createPlugin` with unique `id`
- [ ] Extension points are imported from the correct `*-node` packages
- [ ] Service dependencies are declared in `deps`, not imported directly

### 2. Configuration

- [ ] New config keys are documented and follow existing naming patterns
- [ ] Secrets use `${ENV_VAR}` substitution, never hardcoded
- [ ] Config reads use typed methods (`getString`, `getNumber`, `getOptionalBoolean`)
- [ ] Default values are sensible for development
- [ ] `app-config.production.yaml` has production overrides where needed

### 3. Authentication & Permissions

- [ ] New API routes check credentials via `httpAuth.credentials(req)`
- [ ] Auth policies defined for unauthenticated routes (`httpRouter.addAuthPolicy`)
- [ ] Permission checks added for sensitive operations
- [ ] No regression to allow-all patterns in permission policy

### 4. Catalog Entities

- [ ] `catalog-info.yaml` has valid `apiVersion`, `kind`, `metadata.name`
- [ ] Entity `spec.owner` references a real user/group
- [ ] Entity `spec.lifecycle` is appropriate (experimental/production)
- [ ] Annotations follow `<provider>.com/<key>` convention
- [ ] Entity relationships use correct `targetRef` format: `kind:namespace/name`

### 5. Frontend Quality

- [ ] Uses `@material-ui/core` (MUI4), not `@mui/material`
- [ ] Pages use `Page`, `Header`, `Content` from `@backstage/core-components`
- [ ] Links use `<Link>` component, not raw `<a>` tags
- [ ] Error states handled with `ResponseErrorPanel` or error boundaries
- [ ] Loading states use `<Progress>` component
- [ ] APIs accessed via `useApi()` hook, not direct imports

### 6. Backend Quality

- [ ] Database migrations have both `up()` and `down()`
- [ ] Knex query builder used (not raw SQL) for cross-DB compatibility
- [ ] Logging uses structured logger from `coreServices.logger`
- [ ] Error responses follow consistent format
- [ ] Health check endpoint exists for new plugins

### 7. Testing

- [ ] Unit tests exist for business logic
- [ ] Integration tests for API routes use `@backstage/backend-test-utils`
- [ ] Frontend tests use `@backstage/frontend-test-utils` and `@testing-library/react`
- [ ] E2E tests updated if user-facing flows changed
- [ ] Tests run against both SQLite (dev) and PostgreSQL (prod) if DB involved

### 8. Dependencies

- [ ] New `@backstage/*` packages match existing version range patterns
- [ ] No duplicate dependency versions across workspaces
- [ ] `yarn.lock` updated cleanly (no merge conflicts)
- [ ] Dev dependencies in `devDependencies`, not `dependencies`

### 9. Configuration Changes

- [ ] `app-config.yaml` changes are backward-compatible
- [ ] New required config has clear error messages when missing
- [ ] Environment-specific values in `app-config.production.yaml`

## Severity Levels

| Level | Action | Examples |
|-------|--------|---------|
| **Blocker** | Must fix before merge | Security issue, broken auth, hardcoded secrets |
| **Major** | Should fix before merge | Missing error handling, no tests, wrong MUI version |
| **Minor** | Fix in follow-up | Style inconsistency, missing JSDoc, naming convention |
| **Nit** | Optional | Formatting preference, alternative approach suggestion |
