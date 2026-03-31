---
name: frontend-patterns
description: Use when building Backstage frontend plugins, creating extensions, composing UI with Material UI 4, configuring routes, or working with the Backstage frontend plugin API and React 18.
---

# Backstage Frontend Patterns

## Overview

Patterns for the Backstage Declarative Frontend System (new frontend system). Covers plugin creation, extensions, MUI4 theming, routing, and component composition with React 18.

## When to Activate

- Creating a frontend plugin
- Adding pages, cards, or nav items
- Working with `@backstage/frontend-plugin-api`
- Theming with Material UI 4
- Configuring extensions in `app-config.yaml`
- Using Backstage core components

## Frontend Architecture

```
packages/app/src/
  App.tsx              # createApp() with feature plugins
  index.tsx            # React DOM render
  modules/nav/         # Sidebar navigation components
    Sidebar.tsx
    SidebarLogo.tsx
    LogoFull.tsx
    LogoIcon.tsx
    index.ts           # navModule export
```

The app uses `@backstage/frontend-defaults` with declarative plugin registration:

```typescript
import { createApp } from '@backstage/frontend-defaults';
import catalogPlugin from '@backstage/plugin-catalog/alpha';
import { navModule } from './modules/nav';

export default createApp({
  features: [catalogPlugin, navModule],
});
```

## Creating a Frontend Plugin

```typescript
import {
  createPlugin,
  createPageExtension,
  createNavItemExtension,
} from '@backstage/frontend-plugin-api';

const myPage = createPageExtension({
  defaultPath: '/my-plugin',
  loader: () => import('./components/MyPage').then(m => <m.MyPage />),
});

const myNavItem = createNavItemExtension({
  icon: MyIcon,
  title: 'My Plugin',
  routeRef: myRouteRef,
});

export default createPlugin({
  id: 'my-plugin',
  extensions: [myPage, myNavItem],
  routes: {
    root: myRouteRef,
  },
});
```

## Extension Types

| Extension | Purpose | Creator Function |
|-----------|---------|-----------------|
| Page | Full-page route | `createPageExtension` |
| Nav Item | Sidebar link | `createNavItemExtension` |
| Entity Card | Catalog entity tab card | `createEntityCardExtension` |
| Entity Content | Catalog entity tab | `createEntityContentExtension` |
| Search Result | Search result renderer | `createSearchResultListItemExtension` |
| API | Utility API provider | `createApiExtension` |

## Extension Configuration (app-config.yaml)

```yaml
app:
  extensions:
    # Override default extension behavior
    - page:my-plugin:
        config:
          path: /custom-path
    # Disable an extension
    - entity.card:my-plugin/my-card:
        disabled: true
```

## Material UI 4 Patterns

Backstage uses MUI4 (`@material-ui/core`), **not** MUI5.

```typescript
import { makeStyles, Theme } from '@material-ui/core/styles';
import { Typography, Grid, Card, CardContent } from '@material-ui/core';

const useStyles = makeStyles((theme: Theme) => ({
  root: {
    padding: theme.spacing(3),
  },
  card: {
    marginBottom: theme.spacing(2),
  },
}));

export const MyComponent = () => {
  const classes = useStyles();
  return (
    <div className={classes.root}>
      <Typography variant="h4">Title</Typography>
      <Grid container spacing={3}>
        <Grid item xs={12} md={6}>
          <Card className={classes.card}>
            <CardContent>Content</CardContent>
          </Card>
        </Grid>
      </Grid>
    </div>
  );
};
```

**Key rule:** Import from `@material-ui/core`, NOT `@mui/material`.

## Backstage Core Components

Use these instead of raw MUI where available:

```typescript
import {
  Header,
  Page,
  Content,
  ContentHeader,
  SupportButton,
  Table,
  StatusOK,
  StatusError,
  InfoCard,
  Link,
  Progress,
  ResponseErrorPanel,
} from '@backstage/core-components';
```

Standard page layout:

```typescript
export const MyPage = () => (
  <Page themeId="tool">
    <Header title="My Plugin" subtitle="Description" />
    <Content>
      <ContentHeader title="Items">
        <SupportButton>Help text</SupportButton>
      </ContentHeader>
      <InfoCard title="Details">
        {/* content */}
      </InfoCard>
    </Content>
  </Page>
);
```

## Using APIs

```typescript
import { useApi, configApiRef } from '@backstage/core-plugin-api';

export const MyComponent = () => {
  const config = useApi(configApiRef);
  const backendUrl = config.getString('backend.baseUrl');
  // ...
};
```

Common API refs: `configApiRef`, `identityApiRef`, `catalogApiRef`, `errorApiRef`, `fetchApiRef`, `discoveryApiRef`

## React Router v6

Backstage uses React Router v6. Use hooks, not component-based routing:

```typescript
import { useNavigate, useParams, useSearchParams } from 'react-router-dom';
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Importing from `@mui/material` | Use `@material-ui/core` (MUI4) |
| Using `withStyles` HOC | Prefer `makeStyles` hook |
| Raw `<a>` tags | Use `<Link>` from `@backstage/core-components` |
| Building custom layouts | Use `Page`, `Header`, `Content` from core-components |
| Ignoring `themeId` | Set appropriate `themeId` on `<Page>` for consistent styling |
| Using class components | Use functional components with hooks (React 18) |
| Direct fetch calls | Use `fetchApiRef` or `discoveryApiRef` for backend calls |
