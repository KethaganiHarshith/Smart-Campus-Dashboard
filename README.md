## Performance Optimization Note
- *GPU-Accelerated Motion:* Animations use only transform and opacity to avoid browser layout reflows and run smoothly on the GPU.
- *Zero Stylesheet Duplication:* CSS variables (--bg-color, --card-bg, etc.) switch themes via [data-theme="dark"] without loading extra CSS files.
- *Scoped Container Queries & Accessibility:* @container queries adapt card layouts locally, and @media (prefers-reduced-motion: reduce) disables animations for users who prefer reduced motion.# Smart-Campus-Dashboard
