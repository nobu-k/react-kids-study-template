# React Learning Template

A minimal React + TypeScript starter template for learning React development.

## Tech Stack

- React 19
- TypeScript
- React Router
- Vite

## Getting Started

```bash
npm install
npm run dev
```

The dev server starts at `http://localhost:5173/`.

## Build

```bash
npm run build
```

## Project Structure

```
src/
  main.tsx   # Entry point (sets up React, Router, StrictMode)
  App.tsx    # Main component with route definitions
```

## Adding a New Page

Edit `src/App.tsx` to add routes:

```tsx
const About = () => {
  return <div>About page</div>;
};

const App = () => {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </Routes>
  );
};
```
