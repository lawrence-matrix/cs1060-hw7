# Frontend - React + TypeScript + Tailwind

This directory contains the CodeSnip frontend web application.

## Structure

```
frontend/
├── src/
│   ├── index.tsx             # React entry point
│   ├── App.tsx               # Root component
│   ├── components/           # Reusable components
│   │   ├── Header.tsx
│   │   ├── SnippetCard.tsx
│   │   └── ...
│   ├── pages/                # Page components
│   │   ├── LoginPage.tsx     # CODESNIP-1: Auth
│   │   ├── DashboardPage.tsx # CODESNIP-6,9: Listing & search
│   │   ├── SnippetPage.tsx   # CODESNIP-6: Display
│   │   ├── CreatePage.tsx    # CODESNIP-7: Creation form
│   │   └── ProfilePage.tsx   # CODESNIP-2: User profile
│   ├── services/             # API client
│   │   └── api.ts            # Fetch calls to backend
│   ├── hooks/                # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useSnippets.ts
│   │   └── ...
│   ├── styles/               # Global styles
│   │   └── globals.css
│   └── App.css
├── tests/                    # Test files
├── public/                   # Static assets
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── .env.example
└── README.md
```

## Setup

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
npm install
cp .env.example .env.local
# Edit .env.local with backend URL and OAuth settings
npm start
```

### Environment Variables

Create `.env.local`:
```
REACT_APP_API_URL=http://localhost:3001
REACT_APP_GOOGLE_CLIENT_ID=your_google_client_id
```

## Development

```bash
# Start development server
npm start
# Opens http://localhost:3000

# Run tests
npm test

# Build for production
npm run build

# Run linting
npm run lint

# Format code
npm run format
```

## Pages and Components

### CODESNIP-1: Authentication
- **LoginPage.tsx** - Google OAuth login flow
- **ProtectedRoute** - Wrapper for authenticated pages

### CODESNIP-5: Core Framework
- **App.tsx** - Main app component with routing
- **Header.tsx** - Navigation bar
- **Layout.tsx** - Shared page layout
- **Context/AuthContext.tsx** - Global auth state

### CODESNIP-6: Snippet Display
- **SnippetCard.tsx** - Card component with syntax highlighting
- **SnippetPage.tsx** - Full snippet view with comments

### CODESNIP-7: Snippet Creation
- **CreatePage.tsx** - Form for creating snippets
- **CodeEditor.tsx** - Code input with language selection
- **TagInput.tsx** - Tag selection/input

### CODESNIP-9: Search & Filter
- **DashboardPage.tsx** - Main listing page
- **SearchBar.tsx** - Search input with autocomplete
- **FilterChips.tsx** - Tag and language filters
- **SortDropdown.tsx** - Sorting options

### CODESNIP-2: User Profiles
- **ProfilePage.tsx** - User profile display and edit
- **UserSnippets.tsx** - List of user's snippets

## API Client

The `services/api.ts` file handles all HTTP requests to the backend:

```typescript
// Examples
const snippets = await getSnippets({ page: 1, limit: 20 });
const snippet = await createSnippet({ title, code, language, tags });
const results = await searchSnippets('python');
const comments = await getComments(snippetId);
```

## Styling

Using **Tailwind CSS** for all styling:
- Utility-first CSS framework
- Configuration in `tailwind.config.js`
- Global styles in `styles/globals.css`

No CSS modules or styled-components needed; use Tailwind classes directly.

## State Management

Using **React Context API** for simple state needs:
- `AuthContext` - Current user and auth status
- `SnippetContext` - Cached snippets and search results

For more complex state, consider Redux or Zustand (not required for MVP).

## Testing

```bash
# Run all tests
npm test

# Run specific test file
npm test SearchBar.test.tsx

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

Test files use:
- **React Testing Library** - Component testing
- **Jest** - Test runner and assertions
- **Mock API responses** - No real backend calls in tests

## Syntax Highlighting

Using **Highlight.js** for code display:

```tsx
import hljs from 'highlight.js';

// In component
<pre>
  <code dangerouslySetInnerHTML={{
    __html: hljs.highlight(code, { language }).value
  }} />
</pre>
```

Supported languages: Python, JavaScript, Java, C++, SQL, and 100+ more.

## Common Tasks

### Add New Page

1. Create file in `src/pages/NewPage.tsx`
2. Add route in `App.tsx`
3. Add navigation link in `Header.tsx`
4. Create any needed components in `src/components/`

### Add New Component

1. Create file in `src/components/MyComponent.tsx`
2. Export component
3. Write test in `tests/MyComponent.test.tsx`
4. Import and use in pages

### Fetch Data from Backend

```tsx
import { useEffect, useState } from 'react';
import { getSnippets } from '../services/api';

function SnippetList() {
  const [snippets, setSnippets] = useState([]);

  useEffect(() => {
    const load = async () => {
      const data = await getSnippets();
      setSnippets(data);
    };
    load();
  }, []);

  return <div>{/* render snippets */}</div>;
}
```

## Performance

- Code splitting: Lazy load pages with React.lazy
- Image optimization: Use NextImage (if using Next.js) or native img with srcset
- Bundle analysis: `npm run build -- --stats`
- Lighthouse audits: Chrome DevTools

## Accessibility

- Semantic HTML (button, link, form)
- ARIA labels for custom components
- Keyboard navigation support
- Color contrast ratios (WCAG AA)
- Screen reader testing

## Deployment

See parent directory `README.md` for deployment info.

Frontend is containerized in `../Dockerfile.frontend` and deployed via GitHub Actions.

## Contributing

1. Create feature branch: `git checkout -b feature/codesnip-6-display`
2. Make changes and commit with ticket ID: `git commit -m "CODESNIP-6: Add snippet card component"`
3. Push and create PR/merge request
4. After merge, delete feature branch

See `../GIT_WORKFLOW.md` for detailed git instructions.

## Troubleshooting

**Port 3000 already in use**:
```bash
lsof -ti:3000 | xargs kill -9
npm start
```

**Module not found errors**:
```bash
rm -rf node_modules
npm install
```

**Tests failing**:
```bash
npm test -- --clearCache
npm install @testing-library/react @testing-library/jest-dom
```

**Build too large**:
```bash
npm run build -- --stats
# Analyze in webpack-bundle-analyzer
```

## Resources

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/)
- [React Router](https://reactrouter.com/)
- [Highlight.js](https://highlightjs.org/)

---

**Component Owners**:
- CODESNIP-5: Developer B (UI Framework)
- CODESNIP-6,9: Developer B (Snippet Display & Search)
- CODESNIP-7: Developer B (Creation Form)
- CODESNIP-1,2: Auth pages integrated with backend from Developer A
