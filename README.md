# Cogent <!-- omit in toc -->

_Cogent_ is a design system for web-based JavaScript SPA development: a library of components, managers, and utilities, plus the [Development Manual](docs/development-manual.md), which holds the rules for everything from naming and code order to CSS and SQL.

---

**co·gent** / _adjective_
clear, logical, and convincing

---

## Setup

### Claude

Add the line below to the project's root CLAUDE.md, using the path where cogent lives (`@lib/cogent/docs/CLAUDE.md` when it is vendored into `/lib`):

```
@node_modules/cogent/docs/CLAUDE.md
```

### Type checking

jsconfig.json needs a moduleResolution that reads the `imports` field. The default, `classic`, does not:

```json
{
  "compilerOptions": {
    "checkJs": true,
    "moduleResolution": "bundler" // `node16` and `nodenext` work too; `bundler` is the laxest of the three
  },
  "include": ["**/*", "node_modules/cogent/**/*"], // pull in cogent types
  "exclude": ["node_modules/!(cogent)"]
}
```

### Host contract

The build and the host app owe cogent three things: `__DEV__`, the `:::name:::` class-marker rewrite, and a `mountApp` call. See [Host Contract](docs/development-manual.md#host-contract).
