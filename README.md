# OSP Live Game

A TypeScript React application for the Orphan Sponsorship Program (OSP) Live Game, built with Vite and Firebase integration.

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Firebase** - Backend services
  - Authentication
  - Realtime Database
  - Storage

## Prerequisites

- Node.js 20.19+ or 22.12+ (recommended)
- npm 8.0+ or yarn

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd OSPLiveGame
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   - Copy `.env.example` to `.env`
   - Add your Firebase configuration values

4. **Start the development server**
   ```bash
   npm run dev
   ```

The application will be available at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Firebase Configuration

The app uses Firebase for:
- **Authentication** - User authentication and authorization
- **Realtime Database** - Real-time data synchronization
- **Storage** - File and media storage

Firebase is configured in `src/firebase.ts` and uses environment variables from `.env` file.

## Project Structure

```
OSPLiveGame/
├── src/
│   ├── assets/      # Static assets
│   ├── firebase.ts  # Firebase configuration
│   ├── App.tsx      # Main app component
│   └── main.tsx     # Application entry point
├── public/          # Public static files
├── .env             # Environment variables (not in git)
├── .env.example     # Example environment variables
└── package.json     # Dependencies and scripts
```

## Expanding the ESLint Configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
