# TS2882 on `import "./global.css"` with react-native-css

Minimal reproduction: a side-effect CSS import does not type-check because no `*.css` module declaration is shipped.

```sh
npm install
npm run typecheck
```

Expected: no errors.
Actual: `App.tsx(1,8): error TS2882: Cannot find module or type declarations for side-effect import of './global.css'.`

Checks:
- `npx tsc --noEmit --noUncheckedSideEffectImports false` reports no errors.
- Adding a `css.d.ts` containing `declare module "*.css";` also fixes it.

Pinned versions: react-native-css 3.0.7, react-native 0.86.2, react 19.2.3, typescript 6.0.3, @types/react 19.2.18.
