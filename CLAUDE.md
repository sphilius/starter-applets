# CLAUDE.md - AI Assistant Guide

**Last Updated:** November 17, 2025
**Repository:** Google AI Studio Starter Applets

This document provides comprehensive guidance for AI assistants working with this codebase. It covers architecture, development workflows, coding conventions, and common tasks.

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Environment](#development-environment)
4. [Architecture Patterns](#architecture-patterns)
5. [Coding Conventions](#coding-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)
10. [Security Considerations](#security-considerations)

---

## Repository Overview

### Purpose
This is a demonstration repository containing three standalone applets that showcase Google's Gemini API capabilities. Each applet is independent and demonstrates different features.

### Key Principles
- **Educational First**: Code should be clear and easy to understand
- **Self-Contained**: Each applet is fully independent
- **Production Ready**: Despite being demos, code follows production best practices
- **API-Focused**: Primary goal is demonstrating Gemini API integration

### Technology Philosophy
- Modern JavaScript frameworks (React, Lit)
- ESM modules for better compatibility
- Minimal dependencies
- Fast development with Vite
- Type safety where beneficial (TypeScript in Spatial)

---

## Codebase Structure

```
starter-applets/
├── spatial/              # Spatial Understanding Applet (React + TypeScript)
│   ├── src/
│   │   ├── App.tsx           # Main application component
│   │   ├── Prompt.tsx        # API integration & bounding box logic
│   │   ├── Content.tsx       # Canvas rendering & visualization
│   │   ├── atoms.tsx         # Jotai state management
│   │   ├── consts.tsx        # Constants, prompts, configurations
│   │   ├── utils.tsx         # Helper functions
│   │   ├── hooks.tsx         # Custom React hooks
│   │   ├── TopBar.tsx        # Header component
│   │   ├── SideControls.tsx  # Control panel
│   │   ├── DetectTypeSelector.tsx  # Mode selection
│   │   ├── ExampleImages.tsx # Image gallery
│   │   ├── ExtraModeControls.tsx   # Additional controls
│   │   ├── Palette.tsx       # Color selection
│   │   ├── ScreenshareButton.tsx   # Screen capture
│   │   └── Types.tsx         # TypeScript type definitions
│   ├── public/           # Static assets (example images)
│   ├── .env              # Environment variables (API keys)
│   ├── package.json      # Dependencies and scripts
│   ├── vite.config.ts    # Vite configuration
│   ├── tailwind.config.js    # Tailwind CSS config
│   └── tsconfig.json     # TypeScript configuration
│
├── video/                # Video Analyzer Applet (React + Express)
│   ├── src/
│   │   ├── App.jsx           # Main UI and mode selection
│   │   ├── VideoPlayer.jsx   # Video playback component
│   │   ├── Chart.jsx         # D3.js chart visualization
│   │   ├── functions.js      # Function calling definitions
│   │   ├── api.js            # Gemini API client
│   │   ├── modes.js          # Analysis mode configurations
│   │   └── utils.js          # Utility functions
│   ├── server/
│   │   └── index.mjs         # Express server for uploads
│   ├── .env              # Environment variables
│   ├── package.json      # Dependencies and scripts
│   └── vite.config.js    # Vite configuration
│
├── maps/                 # Map Explorer Applet (Lit + Vanilla JS)
│   ├── script.js             # Main application logic
│   ├── function-declarations.js  # Maps API integration
│   ├── presets.js            # Pre-defined prompts
│   └── index.html            # Entry point
│
├── README.md             # Main documentation
├── CONTRIBUTING.md       # Contribution guidelines
├── UPDATES.md           # Status report (generated)
├── CLAUDE.md            # This file
└── LICENSE              # Apache 2.0 License
```

---

## Development Environment

### Prerequisites
- Node.js (v18 or higher recommended)
- npm or pnpm
- Gemini API key (from https://ai.google.dev/)
- Google Maps API key (for maps applet only)

### Setup Instructions

#### 1. Spatial Understanding Applet
```bash
cd spatial
npm install

# Configure API key
echo "VITE_GEMINI_API_KEY=your_actual_key_here" > .env

# Development server (runs on port 8000)
npm run dev

# Production build
npm run build

# Lint
npm run lint
```

#### 2. Video Analyzer Applet
```bash
cd video
npm install

# Configure API key
echo "VITE_GEMINI_API_KEY=your_actual_key_here" > .env

# Development server (runs Express + Vite)
npm run dev

# Production build
npm run build

# Lint
npm run lint
```

#### 3. Map Explorer Applet
```bash
cd maps

# Edit script.js line 23
# Change: const client = new GoogleGenerativeAI("your_key_here");
# To:     const client = new GoogleGenerativeAI("your_actual_gemini_key");

# Edit function-declarations.js line 46
# Change: const API_KEY = "your_key_here";
# To:     const API_KEY = "your_actual_maps_key";

# Serve with any static server
python -m http.server 8080
# or
npx serve .
```

---

## Architecture Patterns

### Spatial Understanding Architecture

**State Management:** Jotai (atomic state management)
- `atoms.tsx` defines all application state atoms
- Components subscribe to specific atoms
- Minimizes re-renders, improves performance

**Key State Atoms:**
- `ImageSrcAtom`: Current image source
- `BoundingBoxes2DAtom`: Detected 2D boxes
- `BoundingBoxes3DAtom`: Detected 3D boxes
- `PointsAtom`: Detected points
- `LinesAtom`: User-drawn annotations
- `DetectTypeAtom`: Current detection mode
- `ModelSelectedAtom`: Selected Gemini model
- `TemperatureAtom`: Generation temperature

**Component Hierarchy:**
```
App
├── TopBar (model selection, settings)
├── Content (canvas, visualization)
│   └── (Dynamic rendering based on detection type)
├── ExtraModeControls (mode-specific options)
└── Bottom Section
    ├── ExampleImages (image gallery)
    ├── SideControls (upload, screen share)
    ├── DetectTypeSelector (2D/3D/Points)
    └── Prompt (input, API calls)
```

**API Integration Pattern:**
```typescript
// In Prompt.tsx
const handleSend = async () => {
  // 1. Prepare image data
  const activeDataURL = /* canvas to base64 */

  // 2. Apply annotations if present
  if (lines.length > 0) {
    /* draw lines on canvas */
  }

  // 3. Call Gemini API
  const response = await client
    .getGenerativeModel({model: modelSelected}, {apiVersion: 'v1beta'})
    .generateContent({
      contents: [{
        role: "user",
        parts: [
          {text: prompt},
          {inlineData: {data: base64Image, mimeType: "image/png"}}
        ]
      }],
      generationConfig: {temperature}
    });

  // 4. Parse response
  const parsed = JSON.parse(response.text());

  // 5. Format and update state
  setBoundingBoxes2D(formatBoxes(parsed));
}
```

### Video Analyzer Architecture

**State Management:** React useState hooks
- Component-level state
- Props drilling for shared state
- Simpler than Jotai due to linear workflow

**Server-Client Architecture:**
```
Client (React)          Server (Express)          Gemini API
    |                         |                        |
    |--- Upload Video ------->|                        |
    |<-- File ID -------------|                        |
    |                         |                        |
    |--- Check Progress ----->|                        |
    |<-- Status --------------|                        |
    |                         |                        |
    |--- Generate Analysis -->|--- Process with API -->|
    |                         |<-- Response ---------- |
    |<-- Function Call -------|                        |
    |                         |                        |
    └-- Display Results       |                        |
```

**Function Calling Pattern:**
```javascript
// In functions.js - Define functions
const functions = [
  {
    name: 'set_timecodes',
    description: 'Set timecodes with text',
    parameters: { /* schema */ }
  }
];

// In api.js - Use functions
const resp = await client
  .getGenerativeModel({model: 'gemini-2.0-flash-exp'})
  .generateContent({
    contents: [{role: "user", parts: [{text: prompt}]}],
    tools: [{functionDeclarations: functions}]
  });

// Check for function call
const call = resp.functionCalls()[0];
if (call) {
  callbacks[call.name](call.args);
}
```

### Maps Architecture

**Pattern:** Web Components with Lit
- Functional approach with reactive rendering
- Direct DOM manipulation via Lit html templates
- ESM imports from CDN (https://esm.run/)

**Flow:**
```
User Interaction → chat() → Gemini API → Function Call → renderPage() → Update DOM
```

---

## Coding Conventions

### General Principles

1. **Explicit Over Implicit**: Code should be self-documenting
2. **Functional Preferred**: Use functional programming where possible
3. **Immutability**: Avoid mutating state directly
4. **Error Handling**: Always handle potential errors from API calls
5. **Type Safety**: Use TypeScript where beneficial

### JavaScript/TypeScript Style

**Naming Conventions:**
```typescript
// Components: PascalCase
function VideoPlayer() {}
export function TopBar() {}

// Functions: camelCase
function handleSend() {}
async function loadImage(src: string) {}

// Constants: UPPER_SNAKE_CASE or camelCase
const API_KEY = "...";
const modelOptions = [...];

// Atoms (Jotai): PascalCase with Atom suffix
export const ImageSrcAtom = atom<string | null>(null);
export const DetectTypeAtom = atom<DetectType>("2D bounding boxes");

// Types/Interfaces: PascalCase
interface BoundingBox2D {
  x: number;
  y: number;
  width: number;
  height: number;
  label: string;
}
```

**File Organization:**
```typescript
// 1. Copyright header (all Google files)
// Copyright 2024 Google LLC ...

// 2. Imports - external first, then internal
import { useEffect } from "react";
import { useAtom } from "jotai";
import { TopBar } from "./TopBar.js";
import { colors } from "./consts.js";

// 3. Types/Interfaces (if TypeScript)
interface Props {
  onSend: () => void;
}

// 4. Constants (component-specific)
const DEFAULT_SIZE = 640;

// 5. Component/Function
export function Component() {
  // ...
}

// 6. Default export (if applicable)
export default Component;
```

### React Patterns

**Hooks Order:**
```javascript
function Component() {
  // 1. State hooks
  const [state, setState] = useState(null);
  const [atoms, setAtom] = useAtom(SomeAtom);

  // 2. Ref hooks
  const videoRef = useRef(null);

  // 3. Context hooks
  const context = useContext(SomeContext);

  // 4. Custom hooks
  const customValue = useCustomHook();

  // 5. Effects
  useEffect(() => {
    // ...
  }, [deps]);

  // 6. Event handlers
  const handleClick = () => {
    // ...
  };

  // 7. Render helpers
  const renderItem = (item) => {
    // ...
  };

  // 8. Return
  return <div>...</div>;
}
```

**Async Handling:**
```javascript
// Good: Proper error handling
async function handleSend() {
  try {
    setIsLoading(true);
    const response = await api.call();
    setData(response);
  } catch (error) {
    console.error('API call failed:', error);
    setError(error.message);
  } finally {
    setIsLoading(false);
  }
}

// Avoid: No error handling
async function handleSend() {
  const response = await api.call(); // What if this fails?
  setData(response);
}
```

### API Integration Best Practices

**Image Preparation:**
```typescript
// Always resize large images before sending
const maxSize = 640;
const scale = Math.min(
  maxSize / image.width,
  maxSize / image.height
);
copyCanvas.width = image.width * scale;
copyCanvas.height = image.height * scale;
ctx.drawImage(image, 0, 0, image.width * scale, image.height * scale);
```

**Response Parsing:**
```typescript
// Handle both raw JSON and markdown-wrapped JSON
let response = apiResponse.text();
if (response.includes("```json")) {
  response = response.split("```json")[1].split("```")[0];
}
const parsed = JSON.parse(response);
```

**Temperature Usage:**
```typescript
// Low temperature (0.0-0.5): Deterministic, factual
// Medium temperature (0.5-1.0): Balanced
// High temperature (1.0-2.0): Creative, varied
generationConfig: { temperature: 0.4 }
```

### CSS/Styling Conventions

**Spatial (Tailwind CSS):**
```tsx
// Use Tailwind utility classes
<div className="flex flex-col h-[100dvh]">
  <div className="flex grow flex-col border-b overflow-hidden">
    {/* ... */}
  </div>
</div>

// Custom CSS in index.css with CSS variables
:root {
  --bg-color: #fff;
  --text-color: #000;
}

.dark {
  --bg-color: #000;
  --text-color: #fff;
}
```

**Video (SCSS):**
```scss
// Nested selectors with BEM-like naming
.modeSelector {
  &.hide {
    transform: translateX(-100%);
  }

  .modeList {
    display: flex;
    gap: 8px;
  }
}
```

---

## Common Tasks

### Adding a New Detection Mode (Spatial)

1. **Update Types:**
```typescript
// In Types.tsx
export type DetectType =
  | "2D bounding boxes"
  | "3D bounding boxes"
  | "Points"
  | "New Mode"; // Add here
```

2. **Add Default Prompt:**
```typescript
// In consts.tsx
export const defaultPromptParts = {
  // ... existing modes
  "New Mode": [
    "Detect",
    "items",
    "in the specified format"
  ],
};
```

3. **Update Atoms:**
```typescript
// In atoms.tsx
export const NewModeDataAtom = atom<NewModeData[]>([]);
```

4. **Add Parsing Logic:**
```typescript
// In Prompt.tsx
if (detectType === "New Mode") {
  const formatted = parsedResponse.map(item => ({
    // format data
  }));
  setNewModeData(formatted);
}
```

5. **Add Visualization:**
```typescript
// In Content.tsx
{detectType === "New Mode" && (
  <NewModeRenderer data={newModeData} />
)}
```

### Adding a New Analysis Mode (Video)

1. **Define Mode:**
```javascript
// In modes.js
export default {
  // ... existing modes
  "New Analysis": {
    emoji: "🔍",
    prompt: "Analyze the video for...",
    isList: true
  }
}
```

2. **Add Function if Needed:**
```javascript
// In functions.js (if custom data structure needed)
{
  name: 'set_new_analysis_data',
  description: 'Set analysis results',
  parameters: {
    type: 'object',
    properties: {
      results: {
        type: 'array',
        items: { /* schema */ }
      }
    }
  }
}
```

3. **Update UI:**
```javascript
// In App.jsx
{activeMode === 'New Analysis' && (
  <div>{/* Render results */}</div>
)}
```

### Updating Gemini Model Version

**Spatial & Maps:**
```javascript
// In consts.tsx or script.js
export const modelOptions = [
  "models/gemini-2.0-flash-exp",  // Update version here
  "models/gemini-1.5-flash",
  "models/gemini-1.5-pro",       // Add new models
];
```

**Video:**
```javascript
// In api.js
const model = client.getGenerativeModel(
  {model: 'models/gemini-2.0-flash-exp'}, // Update here
  {apiVersion: 'v1beta'}
);
```

### Adding Environment Variables

1. **Update .env files:**
```bash
# In spatial/.env and video/.env
VITE_GEMINI_API_KEY=your_key_here
VITE_NEW_CONFIG=value
```

2. **Access in code:**
```typescript
const apiKey = import.meta.env.VITE_GEMINI_API_KEY;
const config = import.meta.env.VITE_NEW_CONFIG;
```

3. **Add to .env.example:**
```bash
VITE_GEMINI_API_KEY=your_gemini_api_key_here
VITE_NEW_CONFIG=default_value
```

---

## Testing Guidelines

### Manual Testing Checklist

**Spatial Understanding:**
- [ ] Load example images
- [ ] Upload custom image
- [ ] Screen sharing works
- [ ] 2D bounding boxes detect correctly
- [ ] 3D bounding boxes detect correctly
- [ ] Points detect correctly
- [ ] Drawing on image works
- [ ] Color palette functions
- [ ] Model switching works
- [ ] Temperature adjustment affects results
- [ ] Custom prompts work
- [ ] Error handling for invalid images

**Video Analyzer:**
- [ ] Video upload via drag-and-drop
- [ ] Upload progress tracking
- [ ] All modes generate results
- [ ] Timecode navigation works
- [ ] Chart renders correctly
- [ ] Custom prompts accepted
- [ ] Table view displays data
- [ ] Error handling for invalid videos

**Map Explorer:**
- [ ] Initial map loads
- [ ] Preset buttons work
- [ ] Gemini generates locations
- [ ] Map updates with selections
- [ ] Dark/light mode switches
- [ ] Error handling for API failures

### Unit Test Patterns (Future)

```javascript
// Example test structure
describe('Prompt Component', () => {
  it('should parse 2D bounding boxes correctly', () => {
    const response = [{box_2d: [100, 200, 300, 400], label: "test"}];
    const formatted = format2DBoxes(response);
    expect(formatted[0]).toEqual({
      x: 0.2,
      y: 0.1,
      width: 0.2,
      height: 0.2,
      label: "test"
    });
  });
});
```

---

## Deployment

### Google Cloud Platform (App Engine)

Each applet has deployment configuration:

**Files:**
- `app.yaml`: App Engine configuration
- `.gcloudignore`: Files to exclude from deployment

**Deploy Spatial or Video:**
```bash
cd spatial  # or cd video
gcloud app deploy

# Specify project
gcloud app deploy --project=your-project-id
```

**Environment Variables in Production:**
```yaml
# In app.yaml
env_variables:
  VITE_GEMINI_API_KEY: "your_production_key"
```

### Static Hosting (Maps)

Maps applet can be deployed to any static host:

```bash
# Netlify
netlify deploy --dir=maps

# Vercel
vercel maps

# GitHub Pages
# Just push to gh-pages branch
```

**Important:** Update API keys before deploying!

---

## Troubleshooting

### Common Issues

**1. "API key not valid" Error**
```
Problem: Invalid or missing API key
Solution:
  - Check .env file exists
  - Verify VITE_GEMINI_API_KEY is set
  - Get new key from https://ai.google.dev/
  - Restart dev server after changing .env
```

**2. "Failed to fetch" or CORS Errors**
```
Problem: Network/CORS issues
Solution:
  - For maps: Check referrer restrictions on Maps API key
  - For spatial/video: Ensure dev server is running
  - Check browser console for specific error
```

**3. Bounding Boxes Not Appearing**
```
Problem: Response parsing failure
Solution:
  - Check browser console for JSON parse errors
  - Verify response format matches expected schema
  - Try lower temperature for more consistent output
  - Check if model supports the requested feature
```

**4. Video Upload Fails**
```
Problem: Server not running or file too large
Solution:
  - Ensure Express server is running (npm run dev)
  - Check file size (max ~20MB recommended)
  - Verify supported format (MP4, WebM, etc.)
  - Check server logs for errors
```

**5. TypeScript Errors in Spatial**
```
Problem: Type mismatches
Solution:
  - Check Types.tsx for type definitions
  - Ensure atoms match expected types
  - Run `npm run lint` to see all errors
```

### Debug Mode

**Enable verbose logging:**
```typescript
// Add to any component
useEffect(() => {
  console.log('Current state:', {
    detectType,
    imageSrc,
    boundingBoxes2D
  });
}, [detectType, imageSrc, boundingBoxes2D]);
```

**API Response Logging:**
```typescript
// In Prompt.tsx or api.js
const response = await api.call();
console.log('Raw API response:', response);
console.log('Parsed response:', JSON.parse(response.text()));
```

---

## Security Considerations

### API Key Protection

**Never commit API keys:**
```bash
# These files should be in .gitignore
.env
.env.local
.env.production
```

**Use environment variables:**
```typescript
// Good
const apiKey = import.meta.env.VITE_GEMINI_API_KEY;

// Bad - Never hardcode
const apiKey = "AIzaSy..."; // NO!
```

### Input Validation

**Validate user input:**
```typescript
// Image size limits
const MAX_IMAGE_SIZE = 10 * 1024 * 1024; // 10MB
if (file.size > MAX_IMAGE_SIZE) {
  throw new Error('Image too large');
}

// Prompt length limits
const MAX_PROMPT_LENGTH = 1000;
if (prompt.length > MAX_PROMPT_LENGTH) {
  prompt = prompt.substring(0, MAX_PROMPT_LENGTH);
}
```

### Content Safety

**Use safety settings:**
```typescript
// Already implemented in spatial/src/consts.tsx
export const safetySettings = new Map([
  ["harassment", "only_high"],
  ["hate_speech", "only_high"],
  ["sexually_explicit", "only_high"],
  ["dangerous_content", "only_high"],
  ["civic_integrity", "only_high"]
]);

// Apply in API call
const response = await model.generateContent({
  contents: [...],
  safetySettings: Array.from(safetySettings.entries()).map(
    ([category, threshold]) => ({category, threshold})
  )
});
```

---

## Best Practices for AI Assistants

### When Modifying Code

1. **Always read existing files first** before making changes
2. **Follow established patterns** in each applet
3. **Maintain consistency** with existing code style
4. **Test changes** by describing how to verify
5. **Update documentation** if changing functionality
6. **Preserve copyright headers** on Google files
7. **Don't remove comments** without good reason

### When Adding Features

1. **Check for similar existing code** to maintain patterns
2. **Update type definitions** if using TypeScript
3. **Add error handling** for new async operations
4. **Consider performance** impact of changes
5. **Update consts.tsx/modes.js** for configuration
6. **Add to relevant documentation** sections

### When Debugging

1. **Read error messages carefully** - they're usually accurate
2. **Check browser console** for client-side issues
3. **Check server logs** for video applet issues
4. **Verify API keys** are properly configured
5. **Test with simple cases** first
6. **Use console.log strategically** but remove before committing

### When Explaining Code

1. **Reference specific files and line numbers**
2. **Explain the "why" not just the "what"**
3. **Mention relevant patterns** used
4. **Point to related code** for context
5. **Suggest alternatives** when appropriate

---

## Maintenance Notes

### Dependencies

**Update regularly:**
```bash
# Check for updates
npm outdated

# Update minor/patch versions
npm update

# Update major versions carefully
npm install @google/generative-ai@latest
```

**Key dependencies to watch:**
- `@google/generative-ai`: Gemini API client
- `react`, `react-dom`: UI framework
- `vite`: Build tool
- `tailwindcss`: CSS framework (spatial)
- `jotai`: State management (spatial)
- `d3-*`: Visualization (video)

### Breaking Changes to Watch

1. **Gemini API versions**: Beta APIs may change
2. **Model names**: Models get updated/deprecated
3. **Response formats**: JSON schemas may evolve
4. **Function calling**: Schema format updates

---

## Quick Reference

### File Locations Cheat Sheet

| Need to...                    | File                               |
|-------------------------------|-------------------------------------|
| Add/modify detection modes    | `spatial/src/consts.tsx`            |
| Change API call logic         | `spatial/src/Prompt.tsx`            |
| Update visualization          | `spatial/src/Content.tsx`           |
| Add video analysis mode       | `video/src/modes.js`                |
| Modify function calling       | `video/src/functions.js`            |
| Change maps prompts           | `maps/presets.js`                   |
| Update maps function          | `maps/function-declarations.js`     |
| Configure Gemini models       | `*/consts.tsx` or `*/script.js`     |
| Set API keys                  | `*/.env` or `maps/script.js`        |

### Command Reference

```bash
# Spatial
cd spatial && npm run dev        # Dev server on :8000
cd spatial && npm run build      # Production build
cd spatial && npm run lint       # Run ESLint

# Video
cd video && npm run dev          # Dev server (Express)
cd video && npm run build        # Production build
cd video && npm run lint         # Run ESLint

# Maps
cd maps && npx serve .           # Static server
cd maps && python -m http.server # Alternative server
```

---

## Appendix: API Response Formats

### 2D Bounding Boxes
```json
[
  {
    "box_2d": [ymin, xmin, ymax, xmax],
    "label": "object name"
  }
]
```
Coordinates normalized to 0-1000.

### 3D Bounding Boxes
```json
[
  {
    "box_3d": [cx, cy, cz, width, height, depth, roll, pitch, yaw],
    "label": "object name"
  }
]
```
Center (cx,cy,cz), size, and rotation in degrees.

### Points
```json
[
  {
    "point": [y, x],
    "label": "point name"
  }
]
```
Coordinates normalized to 0-1000.

### Video Timecodes
```json
{
  "timecodes": [
    {
      "time": "HH:MM:SS",
      "text": "description"
    }
  ]
}
```

---

## Conclusion

This codebase follows modern JavaScript best practices with clear separation of concerns. Each applet is independent, making it easy to understand and modify one without affecting others.

**Key Takeaways:**
- Each applet has its own architecture optimized for its use case
- API integration follows consistent patterns
- Code is educational first, production-ready second
- Security and safety are built-in
- Documentation is crucial for open-source demos

When in doubt, follow existing patterns and ask questions!

---

**Questions or Issues?**
- Check the [UPDATES.md](UPDATES.md) for current status
- Review [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines
- Consult the [README.md](README.md) for overview
- See example code in each applet's source files
