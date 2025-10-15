# Build Tools - Vite & Webpack

> Understanding modern build tools

[← Back to Roadmap](../learning-roadmap.md)

---

## Vite (Recommended)

### Why Vite?

- ⚡ **Lightning fast** (uses esbuild)
- 🔥 **Hot Module Replacement**
- 📦 **Modern** build tool
- 🎯 **Simple** configuration

### Create Vite Project

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

### vite.config.js

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000
  },
  build: {
    outDir: 'dist'
  }
})
```

---

## Webpack

### Create React App (uses Webpack)

```bash
npx create-react-app my-app
cd my-app
npm start
```

### Eject (Advanced)

```bash
npm run eject  # Exposes webpack config (can't undo!)
```

---

## Commands

```bash
# Development
npm run dev      # Start dev server

# Production
npm run build    # Create optimized build

# Preview
npm run preview  # Preview production build
```

---

## Environment Variables

```bash
# .env file
VITE_API_URL=https://api.example.com
VITE_API_KEY=your_key
```

```jsx
// Usage in code
const apiUrl = import.meta.env.VITE_API_URL;
```

---

**Next**: [TypeScript](./typescript.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

