# React + TypeScript + Vite + Tailwind CSS + shadcn/ui

A modern starter template for building React applications with TypeScript, Vite, Tailwind CSS, and shadcn/ui components.

## 🚀 Quick Start

1. **Install dependencies:**

   ```bash
   npm install
   ```

2. **Start development server:**

   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to [http://localhost:5173](http://localhost:5173)

## 📦 Tech Stack

- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **shadcn/ui** - High-quality component library
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Husky** - Git hooks
- **lint-staged** - Run linters on staged files

## 📁 Project Structure

```
src/
├── assets/          # Static assets (images, fonts, etc.)
├── components/       # React components
│   └── ui/          # shadcn/ui components
├── config/          # Configuration files
├── constants/       # App constants
├── features/        # Feature-based modules
├── hooks/           # Custom React hooks
├── layouts/         # Layout components
├── lib/             # Utility functions and helpers
├── pages/           # Page components
├── services/        # API services and external integrations
├── stores/          # State management (Zustand, Redux, etc.)
├── types/           # TypeScript type definitions
└── utils/           # Additional utility functions
```

## 🛠️ Available Scripts

### Development

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Code Quality

- `npm run lint` - Run ESLint
- `npm run lint:fix` - Run ESLint and fix issues
- `npm run format` - Format code with Prettier
- `npm run format:check` - Check code formatting

## 🎨 Adding shadcn/ui Components

Add components from shadcn/ui using the CLI:

```bash
npx shadcn@latest add [component-name]
```

Examples:

```bash
npx shadcn@latest add card
npx shadcn@latest add dialog
npx shadcn@latest add dropdown-menu
```

Components will be added to `src/components/ui/`.

## 🎯 Path Aliases

The project uses path aliases for cleaner imports:

- `@/components` → `src/components`
- `@/lib` → `src/lib`
- `@/hooks` → `src/hooks`
- `@/types` → `src/types`
- `@/utils` → `src/utils`

Example usage:

```typescript
import { Button } from '@/components/ui/button'
import { cn } from '@/lib/utils'
```

## 🔧 Git Hooks

The project includes Git hooks configured with Husky:

- **pre-commit**: Runs lint-staged to check and fix staged files
- **pre-push**: Runs lint and format checks before pushing

These hooks ensure code quality and consistency across the project.

## 🌙 Dark Mode

Dark mode is supported via CSS variables. Add the `dark` class to the `html` element to enable:

```typescript
document.documentElement.classList.add('dark')
```

## 📚 Documentation

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vite.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
- [shadcn/ui Documentation](https://ui.shadcn.com)
- [TypeScript Documentation](https://www.typescriptlang.org)

## 📝 License

This is a starter template and can be used for any purpose.
