<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/d/d5/Tailwind_CSS_Logo.svg"
       width="220"
       alt="Tailwind CSS Logo">
</p>

<h1 align="center">Tailwind CSS + Vite</h1>
<p align="center">Vanilla TypeScript</p>




## 1. Create Vite Project

Documentation: [Tailwind CSS – Installation using Vite](https://tailwindcss.com/docs/installation/using-vite)

```bash
npm create vite@latest .
```

Select:
- Framework: `Vanilla`
- Variant: `TypeScript`
- Add Vite DevTools: `No`
- Install with npm and start now: `No`

## 2. Install Tailwind CSS

```bash
npm install
npm install tailwindcss @tailwindcss/vite
```

## 3. Configure Vite

Open `vite.config.ts`:

```ts
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    tailwindcss(),
  ],
})
```

## 4. Configure CSS

Open `src/style.css`, remove the existing CSS and add:

```css
@import "tailwindcss";
```

## 5. Clean Up Project

- Delete `src/counter.ts`.
- Remove the default counter logic from `src/main.ts`.
- Remove unused images from `src/assets`.

Keep the CSS import in `src/main.ts`:

```ts
import './style.css'
```

## 6. Start Development Server

```bash
npm run dev
```

## 7. Install VS Code Extension

[Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

