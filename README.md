# GitFlow Visualizer

A futuristic, real-time GitHub repository commit history visualizer with smooth GSAP animations and a glowing cyberpunk dark mode UI. Watch your project's development unfold as animated particles flowing across a canvas, each representing a commit in your repository's timeline.

## Features

**Visual Storytelling**

The visualizer transforms your repository's commit history into an animated, cinematic experience. Each commit appears as a glowing particle with a unique color assigned to its author. Commits are connected by flowing lines that trace the repository's development path, creating a mesmerizing visualization of how your project evolved over time.

**Real-Time GitHub Integration**

Simply paste a GitHub repository URL, and the app fetches your complete commit history using the GitHub API. The visualizer supports any public repository and handles repositories with multiple contributors seamlessly.

**Interactive Timeline Control**

Play through your commit history at a controlled pace with the play/pause button, or scrub through the timeline manually using the interactive slider. The commit counter displays your current position in the repository's history, making it easy to explore specific moments in development.

**Contributor Recognition**

Each contributor is assigned a unique neon color from a vibrant palette (cyan, magenta, lime, purple, gold, and more). The contributor legend displays all authors and their assigned colors, making it easy to see who contributed what and when.

**Cyberpunk Aesthetic**

The interface features a carefully crafted dark mode design with glowing neon accents, glass-morphism effects, and smooth animations. The deep navy-black background contrasts beautifully with vibrant cyan, magenta, and lime highlights, creating a futuristic, immersive experience.

## Getting Started

### Prerequisites

You'll need Node.js 18+ and pnpm installed on your system.

### Installation

Clone or download the project and install dependencies:

```bash
cd github-visualizer
pnpm install
```

### Development

Start the development server:

```bash
pnpm dev
```

The app will be available at `http://localhost:3000`. The development server includes hot module reloading, so changes to your code will be reflected instantly.

### Building for Production

Create an optimized production build:

```bash
pnpm build
```

The built files will be in the `dist/` directory, ready for deployment.

## How to Use

**Step 1: Enter a Repository URL**

Paste a GitHub repository URL into the input field at the top of the page. The app accepts URLs in these formats:

- `https://github.com/owner/repo`
- `https://github.com/owner/repo.git`
- `github.com/owner/repo`

**Step 2: Visualize**

Click the "Visualize" button or press Enter. The app will fetch the commit history and populate the canvas with particles representing each commit.

**Step 3: Explore**

Use the controls on the right side of the screen to navigate through your repository's history:

- **Play/Pause Button**: Start or stop the automatic playback of commits
- **Timeline Slider**: Manually scrub through the commit history
- **Commit Counter**: See your current position (e.g., "45 / 200")
- **Contributor Legend**: View all contributors and their assigned colors

## Technical Architecture

### Technology Stack

The visualizer is built with modern web technologies chosen for performance and ease of understanding:

| Technology | Purpose |
|-----------|---------|
| **React 19** | Component-based UI framework |
| **TypeScript** | Type-safe JavaScript for maintainability |
| **HTML Canvas** | High-performance 2D graphics rendering |
| **GSAP 3** | Smooth, professional animations |
| **Tailwind CSS 4** | Utility-first styling framework |
| **Vite** | Lightning-fast build tool and dev server |

### Core Modules

**VisualizationEngine** (`client/src/lib/visualizationEngine.ts`)

The heart of the visualizer, this module handles all canvas rendering and particle physics. It features:

- Particle creation and lifecycle management
- Physics simulation with friction and bouncing
- Multi-layer glow effects for visual depth
- Animated grid background
- Connection lines between particles (both chronological and proximity-based)

The engine is designed to be performant and extensible, allowing for easy customization of visual effects.

**GitHub API Utilities** (`client/src/lib/githubApi.ts`)

This module abstracts all GitHub API interactions and data processing:

- URL parsing for flexible GitHub link formats
- Commit fetching with error handling
- Author color assignment (consistent across all commits)
- Statistics calculation and data transformation

All functions are pure and well-documented, making the code easy to understand and modify.

**Home Component** (`client/src/pages/Home.tsx`)

The main React component that orchestrates the entire application. It manages:

- User input and repository URL handling
- State management for commits, playback, and timeline
- Integration between the visualization engine and GitHub API
- Responsive canvas resizing

### Design Philosophy: Cyberpunk Minimalism

The visual design follows a carefully considered philosophy that balances aesthetics with usability:

**Color Palette**

- **Background**: Deep navy-black (`#0a0e27`) creates a void-like canvas
- **Primary Accent**: Cyan (`#00d9ff`) represents activity and data flow
- **Secondary Accents**: Magenta, lime, and purple add visual interest and distinguish contributors
- **Text**: Soft white with blue tint (`#e0e0ff`) for comfortable reading

**Typography**

- **Display Font**: Space Mono (monospace, geometric) for headers and numbers
- **Body Font**: Inter (clean, modern) for labels and descriptions

**Visual Effects**

- Glow effects on particles create depth and visual interest
- Glass-morphism (backdrop blur) on UI panels for a modern feel
- Smooth animations throughout for a polished, cinematic experience
- Subtle grid background for spatial context

## Code Structure

```
client/
├── src/
│   ├── pages/
│   │   └── Home.tsx              # Main visualizer component
│   ├── lib/
│   │   ├── visualizationEngine.ts # Canvas rendering and particle physics
│   │   └── githubApi.ts           # GitHub API integration
│   ├── styles/
│   │   └── visualizer.css         # Cyberpunk design styles
│   ├── App.tsx                    # React router setup
│   └── main.tsx                   # Entry point
├── public/                        # Static assets
└── index.html                     # HTML template
```

The codebase is intentionally kept simple and readable, making it perfect for learning how to build interactive visualizations with modern web technologies.

## Customization

### Changing Colors

To customize the contributor color palette, edit the `COLOR_PALETTE` array in `client/src/pages/Home.tsx`:

```typescript
const COLOR_PALETTE = [
  "#00d9ff", // Cyan
  "#ff006e", // Magenta
  "#00ff88", // Lime
  // Add your custom colors here
];
```

### Adjusting Animation Speed

The playback speed can be controlled by changing the interval in the `useEffect` hook that handles playback:

```typescript
const interval = setInterval(() => {
  // ... add commit logic
}, 350); // Change this value (in milliseconds)
```

Smaller values = faster playback, larger values = slower playback.

### Modifying Particle Physics

The `VisualizationEngine` accepts configuration options for particle behavior:

```typescript
const engine = new VisualizationEngine(canvas, {
  friction: 0.98,           // How quickly particles slow down (0-1)
  bounceElasticity: 0.8,    // How bouncy particles are (0-1)
  particleRadius: 8,        // Size of commit particles
  glowSize: 3,              // Glow effect size multiplier
});
```

## Performance Considerations

The visualizer is optimized for smooth performance even with large repositories:

- **Canvas Rendering**: Uses native 2D canvas for maximum performance
- **Particle Pooling**: Reuses particle objects to minimize garbage collection
- **Efficient Animations**: GSAP handles animations on the GPU when possible
- **Lazy Loading**: Commits are added incrementally during playback

For repositories with 1000+ commits, the visualizer remains smooth and responsive.

## Browser Support

The visualizer works in all modern browsers that support:

- HTML5 Canvas
- ES2020+ JavaScript
- CSS Backdrop Filter

Tested and working on:

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## API Rate Limiting

The GitHub API has rate limits for unauthenticated requests (60 requests per hour per IP). For public repositories, this is usually sufficient. If you hit the rate limit, wait an hour before trying again, or use a personal access token by modifying the fetch request in `githubApi.ts`.

## Troubleshooting

**"Repository not found" error**

Double-check that the repository URL is correct and that the repository is public. Private repositories require authentication.

**No commits appear**

Some repositories may have very few commits or the API request may have failed. Check the browser console for error messages.

**Slow performance with large repositories**

If you experience lag with very large repositories (5000+ commits), try reducing the `perPage` parameter in `fetchGitHubCommits()` or adjusting the particle physics settings.

## Future Enhancements

Potential features for future versions include:

- **Branch Visualization**: Show different branches as separate particle streams
- **Commit Details**: Click on particles to see full commit messages and diffs
- **Statistics Dashboard**: Display commit frequency, busiest contributors, and activity heatmaps
- **Export**: Save visualizations as videos or images
- **Real-time Updates**: Watch live commits as they're pushed to the repository
- **Custom Themes**: Allow users to create and share custom color schemes

## Contributing

This project is designed to be beginner-friendly and extensible. If you'd like to contribute improvements, feel free to fork the repository and submit pull requests.

## License

This project is open source and available under the MIT License.

## Credits

Built with React, TypeScript, GSAP, and Tailwind CSS. The visualization concept draws inspiration from data visualization and creative coding communities.

---

**Happy visualizing!** 🚀✨

If you have questions or suggestions, feel free to open an issue or reach out. We'd love to see what you create with GitFlow Visualizer!
