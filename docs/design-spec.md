# Soc Ops – Design Specification
**Stranger Things Aesthetic: Supernatural 80s Retro with Neon & VHS Vibes**

---

## Design Philosophy

**Soc Ops** embraces the **Stranger Things** visual language: deep nostalgia, supernatural atmosphere, and neon-soaked 80s retro aesthetics combined with slight unease and wonder.

Core pillars:
- **Color Palette**: Deep blacks, dark crimsons/reds, purples, electric blues, bright neon accents
- **Typography**: Bold, slightly condensed 80s arcade/sci-fi lettering
- **Mood**: Otherworldly and atmospheric, slightly eerie but playful and fun
- **Effects**: Neon glows, subtle VHS degradation, geometric grids, layered shadows and depth
- **Details**: Wear/decay textures, glitch possibilities, retro grid patterns, arcade energy

---

## Color Palette

### Primary Colors
- **Infinite Black**: `#0A0E27` – Deep supernatural darkness, primary background
- **Neon Electric Blue**: `#00D9FF` – Bright cyan/electric, main neon accent
- **Deep Crimson**: `#8B0000` – Dark red, secondary accent, danger/urgency
- **Neon Purple**: `#9D00FF` – Electric purple, glitch/supernatural element
- **Bright Neon Yellow**: `#FFFF00` – High-contrast accent, retro arcade
- **Decay White**: `#E8E8E8` – Off-white, slightly aged/VHS feel

### Neon Glows (Box-shadow layers)
- **Cyan Glow**: `0 0 20px rgba(0, 217, 255, 0.6)` – Electric blue neon
- **Purple Glow**: `0 0 20px rgba(157, 0, 255, 0.6)` – Purple neon
- **Red Glow**: `0 0 20px rgba(139, 0, 0, 0.6)` – Crimson glow
- **Yellow Glow**: `0 0 15px rgba(255, 255, 0, 0.4)` – Softer yellow

### Secondary/Overlay Colors
- **Grid Gray**: `#1A1F3A` – Dark grid lines, slightly above black
- **Marked State**: Bright neon cyan (#00D9FF) with purple shadow
- **Winning State**: Neon purple (#9D00FF) with electric glow
- **Disabled/Free Space**: Deep crimson (#8B0000) with subtle glow

---

## Typography

### Font Stack
```
'Press Start 2P', 'Orbitron', 'VT323', monospace
Fallback: monospace (system font)
```

**Primary**: 'Press Start 2P' (arcade 8-bit, ultra-80s retro)  
**Secondary**: 'Orbitron' (geometric sci-fi, constructivist feel)  
**Detail**: 'VT323' (VT100 terminal, computer retro)

### Scale & Usage

| Level | Size | Font | Weight | Usage |
|-------|------|------|--------|-------|
| Hero | 48px | Press Start 2P | Bold | Main title "SOC OPS" |
| Title | 32px | Press Start 2P | Bold | Screen headings |
| Subhead | 24px | Orbitron | Bold | Secondary titles |
| Body Large | 18px | Orbitron | 600 | Instructions, flavor text |
| Body | 14px | Orbitron | 400 | Square text, content |
| Label | 12px | VT323 | 400 | Small caps, metadata |

---

## Components

### Start Screen
- **Background**: Gradient from `#0A0E27` (top) → `#1A1F3A` (bottom), subtle animated geometric pattern overlay
- **Title**: "SOC OPS" in Press Start 2P, electric cyan neon glow, large (48px)
- **Subtitle**: "SUPERNATURAL BINGO" or similar, neon purple glow
- **Entry Form**: Dark backgrounds with neon borders (cyan or purple), text in decay white
- **Start Button**: Deep crimson background with bright neon cyan border (8px), cyan glow, hover = stronger glow + purple inner shadow
- **Instructions**: Neon-bordered card, semi-transparent dark background, decay white text
- **Entrance Animation**: Staggered fade-in with subtle scale, glitch effect on title

### Game Screen Header
- **Background**: Same dark gradient as start screen
- **Title/Logo**: Smaller "SOC OPS" with neon cyan glow
- **Back Button**: Neon purple text/border, cyan glow on hover
- **Status Text**: Decay white on transparent dark (with subtle text-shadow for glow)

### Bingo Board
- **Container**: Dark grid background (`#1A1F3A`), slight geometric pattern overlay
- **Grid Cells**: 5×5 with 4px gaps showing grid color underneath
- **Unmarked Square**: 
  - Background: `#1A1F3A` (grid color)
  - Border: 3px neon electric cyan (#00D9FF)
  - Text: Decay white
  - Hover: 4px border, stronger cyan glow
- **Marked/Active Square**:
  - Background: `#0A0E27` with neon cyan border (4px) + cyan glow
  - Border: Neon cyan (#00D9FF)
  - Text: Neon cyan
  - Checkmark: Neon purple glow
- **Winning Square**:
  - Background: `#0A0E27`
  - Border: 4px neon purple (#9D00FF) + thick purple glow
  - Text: Neon purple
  - Effect: Pulsing glow animation
- **Free Space**:
  - Background: Deep crimson (#8B0000)
  - Border: 3px decay white
  - Text: "FREE" in decay white + crimson glow

### BINGO Banner (Win State)
- **Background**: Deep background darkened
- **Modal**: Neon purple border (8px) with purple glow, dark background
- **Text**: "BINGO!" in Press Start 2P, bright yellow with purple/cyan glitch layers
- **Buttons**: Neon cyan background, dark borders, decay white text
- **Animation**: Pulsing scale, glitch text effect, spark/burst particles

---

## Animations & Effects

### Entrance Animations (Page Load)
- **Title fade-in**: Staggered 300ms animation with glitch effect (duplicate text layers)
- **Cards/Elements**: Cascade down with 50–100ms stagger, fade-in + slide-up

### Micro-interactions
- **Button Hover**: 
  - Glow intensifies (shadow expands 5px)
  - Inner shadow adds opposite color (complementary neon)
  - Border thickens slightly (3px → 4px)
  - Transition: 100ms ease-out

- **Square Toggle**:
  - Scale: 0.95 → 1.0 (100ms spring bounce)
  - Glow expands during toggle
  - Checkmark fades in with cyan glow

- **Marked Square (Idle)**:
  - Subtle pulsing glow (animation: pulse-glow 2s infinite)
  - Opacity of glow: 0.4 → 0.7 → 0.4

- **Winning Line Animation**:
  - Squares pulse with purple glow (1s infinite)
  - Each square offset by 100ms
  - Neon purple wash across grid

### VHS/Glitch Effects
- **Text Glitch**: Pseudo-elements duplicate text offset by 1–2px in complementary neon colors
- **Subtle Scan Lines**: Overlay SVG pattern or CSS repeating-linear-gradient (horizontal lines, 0.5px, 2px spacing, 5% opacity)
- **Horizontal Shift**: Occasional very subtle horizontal jitter (1–2px max, rare)

---

## Layout & Spacing

### Grid System
- **Base Unit**: 8px
- **Square Size**: 60px (responsive: min 50px, max 80px)
- **Grid Gap**: 4px (shows grid color between squares)
- **Container Padding**: 16–24px
- **Button Padding**: 16px horizontal, 12px vertical

### Responsive Breakpoints
- **Mobile** (< 480px): Reduced square size (50px), smaller text, full-width containers
- **Tablet** (480–768px): Medium squares (60px), standard spacing
- **Desktop** (768px+): Full-size squares (80px), optimized for space

---

## Key Details & Polish

### Borders & Shadows
- **Neon Glow Box Shadows**: Layered for depth
  ```
  box-shadow: 
    inset 0 0 10px rgba(0, 217, 255, 0.2),
    0 0 20px rgba(0, 217, 255, 0.6),
    0 0 40px rgba(0, 217, 255, 0.3);
  ```
- **Focus States**: All interactive elements have visible neon focus ring
- **Active States**: Glow pulses, border thickens

### Background Patterns
- **Geometric Grid Pattern**: SVG or CSS, subtle lines across entire background
- **Subtle Gradient Overlay**: Deep black (top) to slightly lighter grid color (bottom)
- **Optional**: Animated scan lines (very faint, rarely noticeable)

### Text Effects
- **Text Shadow (Neon Glow)**: 
  ```
  text-shadow: 0 0 10px rgba(0, 217, 255, 0.8), 0 0 20px rgba(157, 0, 255, 0.4);
  ```
- **Glitch Effect on Title** (Start Screen):
  - Secondary layer offset +1px right in neon purple
  - Tertiary layer offset -1px left in neon cyan
  - Occasional jitter animation (100ms, 1s intervals)

---

## State Matrix

| State | Background | Border | Text Color | Glow | Example |
|-------|-----------|--------|-----------|------|---------|
| Unmarked Square | Grid color | Cyan 3px | Decay white | Subtle cyan | Playing |
| Marked Square | Dark with glow | Cyan 4px | Cyan | Strong cyan | Active square |
| Winning Square | Dark | Purple 4px | Purple | Strong purple pulse | Line hit |
| Free Space | Crimson | White 3px | White | Red aura | Center square |
| Button (Idle) | Crimson | Cyan 4px | Decay white | Subtle | Hover ready |
| Button (Hover) | Crimson | Cyan 5px | Decay white | Strong | Mouse over |
| Button (Active) | Crimson darker | Cyan 6px | Yellow | Max glow | Clicking |

---

## Implementation Priority

**Iteration 1: CSS Foundation** ✓
- CSS variables for Stranger Things palette
- Font imports and typography utilities
- Neon glow effects library
- Base body and container styles
- Entrance animations keyframes

**Iteration 2: Start Screen**
- Dramatic title with glitch effect
- Player input form with neon styling
- Start button with interactive glow
- Instructions card with atmospheric background
- Entrance fade-in cascade

**Iteration 3: Game Screen**
- Header styling with neon accents
- Board grid container styling
- Unmarked/marked/winning square states
- Free space styling
- Hover/active interactions

**Iteration 4: Animations & Polish**
- Pulsing glow animations for marked squares
- Win state animations (BINGO banner)
- Button glow intensification
- Glitch effects and VHS textures
- Final polish and refinements

---

## Rationale

This Stranger Things aesthetic achieves several goals:
1. **Immersive**: Players enter a supernatural, mysterious world from the start
2. **Nostalgic**: 80s fonts and neon colors evoke the show's time period and vibe
3. **Interactive**: Neon glows and glitch effects respond to player actions, creating agency
4. **Accessible**: High contrast (neon on dark) improves readability despite atmospheric style
5. **Distinctive**: Committed aesthetic stands apart from generic AI output

---

## CSS Implementation Notes

### Color Palette Variables
```css
:root {
    /* Primary Neons */
    --color-black-deep: #0A0E27;
    --color-blue-neon: #00D9FF;
    --color-crimson: #8B0000;
    --color-purple-neon: #9D00FF;
    --color-yellow-neon: #FFFF00;
    --color-white-decay: #E8E8E8;
    
    /* Grid & Secondary */
    --color-grid-dark: #1A1F3A;
    
    /* Glows */
    --glow-blue: 0 0 20px rgba(0, 217, 255, 0.6);
    --glow-purple: 0 0 20px rgba(157, 0, 255, 0.6);
    --glow-red: 0 0 20px rgba(139, 0, 0, 0.6);
    --glow-yellow: 0 0 15px rgba(255, 255, 0, 0.4);
}
```

### Font Imports
```css
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap');
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');
```

---

## Design Decisions Log

**v2.0 – Stranger Things Complete Redesign (April 22, 2026)**
- Moved from Brutalist + Memphis + Constructivist to full Stranger Things supernatural 80s aesthetic
- Primary palette: Infinite Black (#0A0E27) foundation, Neon Electric Blue (#00D9FF), Deep Crimson (#8B0000), Neon Purple (#9D00FF)
- Typography: Press Start 2P for heroes, Orbitron for body, VT323 for details (full 80s arcade/computer retro)
- Committed to neon glows + layered box-shadows for depth and atmospheric supernatural feel
- High contrast (neon on dark) preserves accessibility while delivering immersive VHS-retro vibe
- Animations: Smooth fade-ins, glitch effects, pulsing glows for interactivity and otherworldly atmosphere
- Grid gaps show dark background color, enhancing sense of depth and geometry

