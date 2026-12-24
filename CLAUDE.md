# Roomify — Claude Code Project Guide

## Mission
Evolve Roomify from its current 2D floor-plan upload and AI-render starter into an interactive interior-design product. Preserve the existing working flow while implementing the roadmap below in small, verifiable increments.

## Repository baseline (reviewed 2026-12-25)
- App: React Router 7.16, React 19, TypeScript 5.9, Vite 8, Tailwind CSS 4.
- UI: `app/routes/home.tsx`, `app/routes/visulaizer.$id.tsx`, `components/Navbar.tsx`, `components/ui/*`, styles in `app/app.css`.
- AI/image integration: `@heyputer/puter.js`; auth and project/image hosting helpers in `lib/puter.action.ts` and `lib/puter.hosting.ts`.
- Render prompt: `ROOMIFY_RENDER_PROMPT` in `lib/constants.ts` currently asks for a photorealistic, orthographic top-down render from a 2D floor plan.
- Current flow: upload image -> create a project -> navigate to `/visualizer/:id`. The visualizer route currently displays the source image only.
- Persistence is incomplete: project KV save is a TODO/commented out in `lib/puter.action.ts`; home-page projects are currently held in component state. Do not imply that projects survive refresh until persistence is implemented and tested.
- No 3D rendering library or 3D scene pipeline was found in the reviewed package manifest. Inspect the current dependency tree before choosing/installing one.

## Product requirements (priority order)

### 1. Theme system and transitions
- Provide a polished, consistent visual system with light/dark themes (and room for additional design palettes).
- Add an accessible theme switcher and persist the user's preference.
- Animate theme changes smoothly (background, surfaces, text, borders, controls); avoid flashing on initial load.
- Respect `prefers-reduced-motion`, keyboard access, and sufficient contrast.
- Keep the existing visual identity where useful, but remove inconsistent styles and fix existing UI defects as part of the implementation.

### 2. Convert a 2D floor plan into an editable 3D room
- The central workflow is: upload 2D plan -> analyze plan -> create a structured scene -> render an interactive 3D room.
- Do not treat a single AI-generated image as a true 3D model. The output must be a navigable 3D scene with geometry and editable objects.
- Define a validated, versioned scene schema for room dimensions, wall segments/heights/thickness, openings (doors/windows), floor surfaces, furniture objects, transforms, materials, and provenance/confidence.
- Preserve plan geometry and scale as closely as possible. Where the plan is ambiguous or lacks dimensions, show assumptions and let the user correct them; never silently invent precision.
- Use a staged pipeline: image validation/preprocessing -> floor-plan interpretation -> structured geometry/scene JSON -> schema validation and geometry checks -> 3D scene rendering -> user editing.
- Evaluate a suitable WebGL/Three.js-based approach (for example React Three Fiber) only after checking compatibility and bundle/performance impact. Keep the 3D renderer isolated behind reusable components.
- Support orbit/zoom/pan, top-down view, reset camera, object selection, and responsive loading/error/empty states.
- Keep a 2D source-plan view available for comparison with the generated 3D scene.

### 3. Product affiliate hotspots
- Furniture and decor in the 3D scene (bed, sofa, table, lamp, chair, etc.) must be selectable by pointer/touch.
- Use 3D raycasting/picking or the renderer's equivalent to identify the object under the cursor; do not rely on fragile screen-coordinate guesses.
- On hover/focus/tap, show a compact product card anchored near the selected object with product name, image, price (if verified), merchant, and a clear “View product” link.
- Product links must be real, configurable affiliate URLs supplied by product data; never fabricate links, prices, stock, or merchant claims.
- Open external links safely (`target="_blank"` with `rel="noopener noreferrer sponsored"` where appropriate); disclose affiliate relationships clearly.
- Store product metadata separately from 3D transforms. Provide graceful fallback when no affiliate product is mapped to an object.
- Make hotspots keyboard- and touch-accessible, not hover-only.

### 4. Reliable AI usage and resumable progress
- Treat provider quota/token exhaustion as a recoverable state, not a reason to lose work.
- Before each expensive AI call, persist the operation state and input/reference IDs where possible. After each successful stage, persist its output and mark the stage complete.
- Implement explicit states such as `queued`, `running`, `succeeded`, `failed_retryable`, and `quota_exhausted`.
- On quota/rate-limit errors, stop repeated calls, preserve the last successful output, show a useful message and retry time only when the provider supplies one, and allow the user to resume from the exact failed stage.
- Never store or log API keys, access tokens, secrets, or raw credentials. Do not guess the provider's daily reset time.
- Maintain `ROOMIFY_PROGRESS.md` (create it if absent) with:
  - last updated timestamp and current branch/commit;
  - current milestone and exact next action;
  - completed stages and the last successful stage;
  - failed/blocked stage and concise error category (redact secrets);
  - files changed and relevant test/build results;
  - AI provider/model, usage/quota status, and reset time only if explicitly returned by the provider;
  - resume instructions so a fresh agent session can continue without repeating completed work.
- Update this checkpoint after every meaningful milestone, before a potentially quota-consuming batch, and immediately after quota exhaustion. On session start, read this file before changing code.

## Engineering workflow
1. Inspect the existing implementation and follow established patterns before editing.
2. Propose a short plan for multi-file or architectural changes; implement in small vertical slices.
3. Preserve working functionality and avoid broad rewrites without evidence.
4. Keep TypeScript types strict; validate all AI-produced scene JSON at runtime before rendering.
5. Add tests for scene parsing/validation, geometry conversion, hotspot selection/link safety, theme persistence, and quota-resume behavior.
6. Run the available checks: `npm run typecheck` and `npm run build`. Report any check that could not be run.
7. Handle loading, empty, malformed input, network failure, AI failure, quota exhaustion, and retry paths explicitly.
8. Do not commit, deploy, delete user data, change authentication/security boundaries, or modify secrets without explicit user approval.

## Immediate baseline gaps to verify/fix
- `app/routes/visulaizer.$id.tsx` currently renders only the uploaded source image; the 3D editor and render workflow are not implemented there.
- `lib/puter.action.ts` contains a commented-out Puter KV persistence call; implement and test durable project/scene checkpoint persistence before claiming projects are recoverable across sessions.
- The route state currently carries the source image between pages; ensure a refresh/deep link can load the project from persistent storage.
- Review the navbar auth labels/conditions and CSS class naming for inconsistencies while touching those areas.
- Replace generic starter metadata/content with Roomify-specific copy when appropriate.

## Definition of done for each milestone
- Feature works in the browser and is responsive.
- Typecheck/build pass, or remaining failures are documented with cause.
- Failure/retry behavior is tested.
- `ROOMIFY_PROGRESS.md` records the exact next step and last known-good state.
- No fake product data, affiliate URLs, AI results, or quota/reset claims.
