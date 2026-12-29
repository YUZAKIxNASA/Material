# Material 

An interactive React and TypeScript product page built with Vite, GSAP,
ScrollTrigger, Lenis, and WebGL.

## Development

```sh
npm ci
npm run dev
```

Run the TypeScript check and production build with:

```sh
npm run lint
npm run build
```

The application sources and assets are kept in the repository root. Vite builds
the production site into `dist/` with the `/Material/` base path used by GitHub
Pages. The `Deploy static content to Pages` workflow publishes that build.
In repository Settings > Pages > Build and deployment, set the source to
GitHub Actions so Pages publishes the built artifact instead of repository
source files.

The bag supports product selection and quantity changes. Checkout is disabled
until a real order and payment service is connected.
