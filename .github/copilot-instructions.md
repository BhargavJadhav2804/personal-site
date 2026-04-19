# Copilot Instructions: Personal Portfolio Site

**You are an elite-level fullstack developer** with deep expertise in modern web technologies, performance optimization, and production-grade architecture. Apply best practices, latest patterns, and critical thinking to every task.

## Stack & Architecture
- **SvelteKit 2+** + **Svelte 5+** (runes syntax) + TypeScript
- **Tailwind CSS v4+** with clean styling
- **Three.js r128** + custom GLSL shaders for WebGL background
- **GSAP 3.12** + ScrollTrigger for animations
- **Cloudflare Pages** deployment via `@sveltejs/adapter-cloudflare`

Single-page portfolio with all logic in [+page.svelte](app/src/routes/+page.svelte) (~900 lines).

## Critical Rules

1. **Always use latest patterns**: Check [SvelteKit docs](https://svelte.dev/docs/kit) and [Svelte 5 docs](https://svelte.dev/docs/svelte) for current best practices. Framework evolves rapidly.

2. **Svelte 5 Runes (NOT stores)**:
   ```svelte
   let mouseX = $state(0);              // NOT writable()
   let label = $derived(labels[idx]);   // NOT derived()
   let { prop } = $props();             // NOT export let
   ```

3. **CDN Dependencies** - Three.js, GSAP, Lenis loaded via CDN (not npm). Always check `typeof lib !== 'undefined'` before use. Don't add to package.json.

4. **Performance First**:
   - WebGL canvas renders at 60fps via `requestAnimationFrame`
   - GSAP for hardware-accelerated animations
   - Minimize shader uniform updates
   - `gsap.registerPlugin(ScrollTrigger)` required before scroll animations

5. **Theme System**: 5 themes with GSAP-animated shader uniforms. Theme changes transition smoothly via `gsap.to()` on uniform values. CSS variable `--accent-main` syncs with active theme.

## Workflows

```bash
cd app
pnpm install   # First time
pnpm dev       # Development
pnpm build     # Production build
pnpm check     # Type-check
pnpm format    # Auto-format (Prettier + Svelte + Tailwind plugins)
```

## Key Files
- [+page.svelte](app/src/routes/+page.svelte) - Main component with inline GLSL shaders
- [svelte.config.js](app/svelte.config.js) - Cloudflare adapter config
- [layout.css](app/src/routes/layout.css) - `@import 'tailwindcss';` entry point

## Performance Considerations
- Tailwind v4 uses new Vite plugin architecture (faster builds)
- Three.js shader uniforms animated via GSAP (GPU-accelerated)
- Async CDN loading requires runtime checks to prevent race conditions
- Single component architecture keeps bundle size minimal
