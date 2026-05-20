# GitHub Visualizer - Design Brainstorm

## Design Approach Selected: **Cyberpunk Minimalism**

This design philosophy combines the sleek, high-tech aesthetic of cyberpunk with the clarity and restraint of minimalism. The result is a futuristic interface that feels both powerful and approachable.

---

## Design Philosophy: Cyberpunk Minimalism

### Core Principles
1. **Neon Glow & Darkness**: Deep dark backgrounds (near-black) with vibrant neon accents that create visual intensity without clutter
2. **Data as Art**: Commits visualized as glowing particles and flowing lines—data becomes a living, breathing visualization
3. **Minimal UI, Maximum Impact**: Only essential controls; everything else is the visualization itself
4. **Precision Typography**: Clean, geometric fonts that feel technical but readable

### Color Philosophy
- **Primary Background**: `#0a0e27` (deep navy-black) — creates a void-like canvas
- **Neon Accents**: 
  - Cyan: `#00d9ff` (primary accent, represents activity)
  - Magenta: `#ff006e` (secondary accent, highlights)
  - Lime: `#00ff88` (tertiary, success/completion)
  - Purple: `#b537f2` (contributor diversity)
- **Text**: `#e0e0ff` (soft white with slight blue tint for eye comfort)
- **Subtle Grid**: `rgba(0, 217, 255, 0.05)` (barely visible grid overlay)

**Emotional Intent**: The neon colors against the dark void create a sense of data flowing through digital space—energetic, modern, and slightly otherworldly.

### Layout Paradigm
- **Asymmetric Canvas-Centric**: The canvas occupies 70% of the viewport, with controls floating on the right side (sidebar-like but minimal)
- **Floating Control Panel**: Controls appear as a semi-transparent glass panel (backdrop blur) on the right edge
- **Top Header**: Minimal header with repo name and input field
- **No Centered Layout**: Everything is positioned to create visual tension and depth

### Signature Elements
1. **Glowing Particles**: Commits rendered as circles with soft glow effects (box-shadow + blur)
2. **Flowing Lines**: Connections between commits as animated gradient lines (cyan → magenta)
3. **Grid Background**: Subtle animated grid that creates depth without distraction

### Interaction Philosophy
- **Smooth Transitions**: All interactions feel fluid and responsive
- **Hover Reveals**: Hovering over controls reveals additional info (tooltips with glow)
- **Play/Pause Feedback**: Button changes color and glows when active
- **Timeline Scrubbing**: Slider provides real-time preview of commits

### Animation Guidelines
- **Particle Entrance**: Commits fade in with a scale-up (0.3 → 1) over 400ms, with a staggered delay
- **Line Drawing**: Connections draw themselves with a stroke animation (0% → 100%) over 600ms
- **Glow Pulse**: Commits have a subtle pulsing glow (opacity 0.6 → 1 → 0.6) on a 2s loop
- **Slider Scrubbing**: When dragging the timeline, commits fade in/out smoothly (200ms)
- **Button Hover**: Controls scale up 1.05x and increase glow on hover

### Typography System
- **Display Font**: `Space Mono` (monospace, geometric, technical) — for headers and large numbers
- **Body Font**: `Inter` (clean, modern, readable) — for labels and descriptions
- **Hierarchy**:
  - Repo name: 28px Space Mono, bold, cyan glow
  - Commit counter: 24px Space Mono, lime color
  - Labels: 12px Inter, soft white
  - Tooltips: 11px Inter, monospace styling

---

## Implementation Notes
- Use HTML Canvas for the visualization (high performance)
- GSAP for all animations (smooth easing, staggered timing)
- CSS for the UI controls (glass-morphism effect with backdrop blur)
- SVG for the grid background (scalable, crisp)
- Vanilla JavaScript for GitHub API integration and state management
