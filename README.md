# Nicola Fiorillo

Minimal B personal website: a static homepage, Today I Learned index, and technical articles with a shared responsive light/dark design.

## Philosophy: AI as the Static Site Generator

This site explores a minimalist approach to web development where Artificial Intelligence replaces the traditional Static Site Generator (SSG).

### The "No-Engine" Approach
Instead of relying on frameworks like Jekyll, Hugo, or Next.js, this site consists of pure, hand-crafted (via AI) HTML files and a shared static CSS stylesheet. Publishing requires no build step, no `npm install`, and no configuration files.

When a modification is needed—such as adding a new "Today I Learned" (TIL) entry—I simply ask the AI to "add a new entry about X." The AI understands the context, duplicates the necessary structure, reuses the shared Minimal B classes, and updates the links. The AI acts as the "compiler," maintaining consistency across pages without the overhead of a software abstraction layer.

### Design

The Minimal B visual system uses Instrument Sans and IBM Plex Mono, warm neutral colors, an electric-blue accent, editorial section rails, and selective hairlines. Light and dark themes follow the system preference; motion respects `prefers-reduced-motion`. The site uses no JavaScript.

### Benefits
*   **No Application Runtime**: The published site uses static HTML and CSS, with no JavaScript framework or CSS-generation runtime.
*   **Maximum Performance**: The output is raw HTML. Browsers render this instantly without needing to hydrate a JavaScript framework or execute complex client-side logic.
*   **Simplicity**: The codebase is completely transparent. There is no "magic" happening behind the scenes—what you see in the file is exactly what gets served to the browser.
*   **Rapid Iteration**: The committed CSS stylesheet provides immediate styling without requiring a compilation step when publishing.

### Potential Drawbacks
*   **Scalability**: Without templates, changing a shared element (like a header) across hundreds of pages requires updating every file individually, although AI agents can automate this bulk editing.
*   **Consistency**: Relying on AI to maintain structure requires strict context management. A "drift" in style is possible over long periods if the context window isn't provided correctly.
*   **Missing Automations**: Convenient features like automatic image optimization, asset hashing for cache busting, or automated testing are not available out-of-the-box and must be handled manually or via specific AI tasks.

