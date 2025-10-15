# NPM & Package Management

> Managing dependencies in your projects

[← Back to Roadmap](../learning-roadmap.md)

---

## What is NPM?

**NPM (Node Package Manager)** - Package manager for JavaScript

---

## Basic Commands

```bash
# Initialize new project
npm init
npm init -y  # Skip questions

# Install package
npm install package-name
npm install react react-dom

# Install as dev dependency
npm install -D eslint prettier

# Install globally
npm install -g create-react-app

# Uninstall
npm uninstall package-name

# Update
npm update package-name

# List installed packages
npm list
npm list --depth=0
```

---

## package.json

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "vite": "^5.0.0",
    "@vitejs/plugin-react": "^4.2.0"
  }
}
```

---

## Running Scripts

```bash
# Run scripts from package.json
npm run dev
npm run build
npm start
npm test
```

---

## Version Numbers

```
^1.2.3 → Compatible with 1.x.x (latest minor/patch)
~1.2.3 → Compatible with 1.2.x (latest patch only)
1.2.3  → Exact version

Major.Minor.Patch
```

---

## .npmrc & .nvmrc

```bash
# .npmrc - NPM configuration
registry=https://registry.npmjs.org/

# .nvmrc - Node version
18.0.0
```

---

**Next**: [Build Tools](./build-tools.md) →

[← Back to Roadmap](../learning-roadmap.md) | [Home](../README.md)

