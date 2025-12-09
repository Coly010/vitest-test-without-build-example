## Source-Level Imports with Custom Conditions

This workspace demonstrates how to use **custom export conditions** to enable source-level imports between projects. This allows the `acme` application to import and use `@acme/mylib` **without needing to build the library first**.

### How It Works

The setup uses three coordinated configurations:

#### 1. Library Package Exports (`libs/mylib/package.json`)

The library defines a custom export condition `@acme/source` that points directly to the TypeScript source:

```json
{
  "exports": {
    ".": {
      "@acme/source": "./src/index.ts",
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "default": "./dist/index.js"
    }
  }
}
```

When the `@acme/source` condition is active, imports resolve to `./src/index.ts` instead of the built `./dist/index.js`.

#### 2. TypeScript Configuration (`tsconfig.base.json`)

TypeScript is configured to recognize the custom condition:

```json
{
  "compilerOptions": {
    "customConditions": ["@acme/source"]
  }
}
```

This tells TypeScript to use the `@acme/source` export when resolving module types.

#### 3. Vite Configuration (`apps/acme/vite.config.mts`)

Vite is configured to use the same condition at runtime/build time:

```typescript
export default defineConfig({
  resolve: {
    conditions: ['@acme/source']
  }
});
```

### Benefits

- **Faster development**: No need to rebuild libraries after every change
- **Simplified workflow**: Just run `nx serve acme` and changes to `@acme/mylib` are picked up automatically
- **Hot Module Replacement**: Library changes trigger HMR in the consuming application
- **Production flexibility**: Remove the condition in production builds to use pre-built, optimized library code
