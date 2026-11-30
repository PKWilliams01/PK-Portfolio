PK Williams Portfolio — project brief

WHAT THIS IS
An interactive portfolio for PK Williams (freelance web designer trading as "PK Williams. Web Design & Build." and CS Software Engineering graduate). The site is a 3D desk scene. Every section is a clickable desk object:
  1. Monitor: portfolio pieces. Clicking zooms the camera into the screen; visitors scroll through each project.
  2. Sticky notes: How I Work (one note per step of the seven step client process).
  3. Notepad / business card: About and Contact.
  4. PC tower ("the brains"): side panel off, clickable components. CPU = engineering, GPU = design, RAM and storage = tools and workflow, PSU = security and privacy, motherboard = how it all connects.
  5. Headphones: Editing side (podcast edits and 3D "what if" videos made in Blender).
  6. Desk lamp: toggles dark mode.
Domain: pkwilliams.co.uk
Audience: web design clients first (churches and small businesses), employers second.

STACK
React + Vite, CSS with tokens.css design system, React Three Fiber + drei for the scene, Vercel (GitHub connected, branch preview deploys), Basin for the contact form. Scene starts with placeholder geometry; PK's own Blender model (glTF/GLB, Draco compressed) replaces it later.

HARD RULES
1. Content lives in ONE data layer (src/content/). The 3D scene and the simple view both read from it. Never hard code copy inside scene components.
2. A simple flat view must always exist: used on mobile and small screens, when WebGL is unavailable, when prefers-reduced-motion is set, and via a visible "Skip to simple view" button. It must contain everything the 3D view does.
3. Accessibility: every clickable object is keyboard reachable, has a visible focus state and an accessible label. Target WCAG 2.1 AA.
4. Performance: the page is usable fast. Load the 3D scene lazily after the first paint; show the simple view or a light loader first. Images as WebP/AVIF, sized properly. No video files in the repo (embed hosted video).
5. Tokens only, no hard coded colours, spacing or font sizes.
6. No new dependencies without asking first.
7. Rose N Chrome must never appear anywhere on the site.
8. No secrets in the repo. Basin endpoint via environment variable.

WORKFLOW
Card IDs use the PORT prefix. Branch per card: build/[card-id]. Commit format: [type]: [message] (PORT-##).
Always show me the changes before applying. Confirm each subtask is met before committing. Never commit to main directly.
