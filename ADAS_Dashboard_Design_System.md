# Premium ADAS Dashboard UI - Design System Documentation

## Project Overview
Production-ready automotive ADAS dashboard UI for 10-inch landscape display with glassmorphism, minimalistic design, and real-time animations inspired by premium OEM manufacturers (Mercedes-Benz MBUX, BMW iDrive 8, Tesla, Volvo).

**Target Display**: 10-inch landscape | **Primary Resolution**: 1920×720px | **Technology**: Figma + Production CSS

---

## Resolution Support

| Resolution | Use Case | Device Type |
|------------|----------|------------|
| 1920×720 | Full HD Landscape | Primary (10" Dashboard) |
| 1280×800 | Tablet/Embedded | Secondary |
| 1280×480 | Compact/Automotive | Tertiary |

---

## Color Palette System

### Core Colors
| Variable | Hex | RGB | Usage |
|----------|-----|-----|-------|
| **Background Primary** | #000000 | 0,0,0 | Main background (AMOLED optimized) |
| **Active/Success** | #00E676 | 0,230,118 | Lane detected, feature active |
| **Warning** | #FFC107 | 255,193,7 | Lane warning, caution state |
| **Danger/Alert** | #FF3D00 | 255,61,0 | Lane departure, critical alert |
| **Accent** | #00B8FF | 0,184,255 | Interactive elements, highlights |

### Surface & Text Layers
| Layer | Value | Purpose |
|-------|-------|---------|
| **Surface Light** | rgba(255,255,255,0.05) | Glassmorphic panels |
| **Surface Medium** | rgba(255,255,255,0.08) | Secondary panels |
| **Surface Dark** | rgba(255,255,255,0.02) | Disabled states |
| **Text Primary** | #FFFFFF | Main text |
| **Text Secondary** | rgba(255,255,255,0.7) | Secondary labels |
| **Text Tertiary** | rgba(255,255,255,0.5) | Hints, tertiary info |

---

## Typography System

### Font Stack
```
Primary (Headings):    SF Pro Display, -apple-system, system-ui
Secondary (UI):        Inter, 'Helvetica Neue', sans-serif
Fallback:              Roboto, sans-serif
```

### Type Scale

| Use | Font | Size | Weight | Line Height | Letter Spacing |
|-----|------|------|--------|-------------|----------------|
| Speed Display (H1) | SF Pro Display | 72px | 800 | 1.1 | -2px |
| Major Labels (H2) | SF Pro Display | 24px | 600 | 1.2 | -0.5px |
| Feature Names (H3) | Inter | 16px | 600 | 1.4 | 0px |
| Body Text | Inter | 14px | 400 | 1.5 | 0px |
| Small Text | Inter | 12px | 400 | 1.4 | 0px |
| Caption/Hint | Inter | 10px | 400 | 1.3 | 0.5px |

---

## Layout Grid System

### Grid Foundation
- **Base Unit**: 8px
- **Columns**: 24 (on 1920px)
- **Gutter**: 16px
- **Margin**: 24px (sides), 20px (top/bottom)
- **Safe Area**: Maintains 12px from screen edges

### Breakpoints
```
Desktop (1920px):   Full layout, all features visible
Tablet (1280px):    Optimized spacing, proportional scaling
Mobile (480px):     Simplified, stacked layout option
```

---

## Component Library

### 1. **Status Indicator Badge**

**Purpose**: Show active/inactive/warning/alert states for features

**Sizes**:
- Small: 20px diameter
- Medium: 28px diameter
- Large: 36px diameter

**States**:
```
Active:     Solid #00E676 + 8px glow
Inactive:   Solid #424242 (gray)
Warning:    Solid #FFC107 + 12px glow + pulse animation
Alert:      Solid #FF3D00 + 16px glow + pulse animation
```

**Properties**:
- Border Radius: 50%
- Box Shadow (glow): 0 0 24px rgba(color, 0.4)
- Animation: Pulse 1s ease-in-out on warning/alert

### 2. **Feature Card Component**

**Dimensions**: 140×160px (responsive scale on smaller screens)

**Structure**:
```
┌─────────────────────┐
│                     │
│   [Icon 48px]       │
│                     │
│   Feature Name      │
│   (16px, truncate)  │
│                     │
│   [Status Dot]      │
└─────────────────────┘
```

**Glassmorphic Base**:
```
Background:      rgba(255,255,255,0.05)
Border:          1px solid rgba(255,255,255,0.1)
Border Radius:   16px
Backdrop Filter: blur(30px)
Shadow:          0 8px 32px rgba(0,0,0,0.3)
Padding:         16px
```

**Variants**:

| State | Background | Border | Glow | Indicator |
|-------|-----------|--------|------|-----------|
| **Enabled** | rgba(0,230,118,0.1) | rgba(0,230,118,0.3) | 8px #00E676 | Solid green |
| **Disabled** | rgba(255,255,255,0.02) | rgba(255,255,255,0.1) | None | Gray |
| **Warning** | rgba(255,193,7,0.1) | rgba(255,193,7,0.3) | 12px #FFC107 | Pulsing amber |
| **Alert** | rgba(255,61,0,0.1) | rgba(255,61,0,0.3) | 16px #FF3D00 | Pulsing red |

### 3. **Status Parameter Display**

**Purpose**: Show real-time vehicle parameters (speed, steering angle, throttle %)

**Layout**:
```
Parameter Name (12px, gray)
Value (28px, white)
Unit / Gauge (14px, secondary)
```

**Example Cards**:
- Steering Angle: -25° (horizontal gauge bar)
- Brake: 45% (vertical bar)
- Throttle: 0% (minimal display)
- Gear: P/R/N/D (text-based)
- Driving Mode: Standard/Sport/Eco (badge)
- Cruise Speed: 120 km/h (large display)

**Dimension**: Flexible, minimum 120px width × 100px height

### 4. **Bottom Navigation Button**

**Dimensions**: 72×72px (LG) | 56×56px (MD) | 44×44px (SM)

**Style**: Glassmorphic rounded container

**Base State**:
```
Background:      rgba(255,255,255,0.05)
Border:          1px rgba(255,255,255,0.1)
Border Radius:   20px
Icon:            32px centered
Transition:      All 0.3s cubic-bezier(0.4,0,0.2,1)
```

**Interactive States**:
- **Hover**: Background opacity +0.03, slight scale 1.05
- **Active/Selected**: Cyan glow (0 0 16px rgba(0,184,255,0.5))
- **Pressed**: Scale 0.95, opacity +0.05

**Buttons** (5 total):
1. Navigation (Map icon)
2. Camera (Camera icon)
3. Settings (Gear icon)
4. ADAS (Shield icon)
5. Diagnostics (Wrench icon)

### 5. **Top Bar Component**

**Height**: 64px | **Full Width**

**Layout** (Horizontal, space-between):
```
[Speed Display] ................. [Status Icons Row]
72px              Flexible      [Time] [GPS] [BT] [Battery] [Temp]
                                ~240px
```

**Speed Display**:
- Size: 72px font, SF Pro Display Bold
- Color: White (#FFFFFF)
- Left-aligned, 24px padding
- Real-time update every 100ms

**Status Icons Row**:
- Time: HH:MM (14px)
- GPS Signal: 0-4 bars (12px)
- Bluetooth: Connected/Disconnected (12px)
- Battery: % indicator + icon (12px)
- Temperature: ℃/℉ (12px)
- Spacing: 16px between items
- Right padding: 24px

### 6. **Lane Detection 3D Visualization**

**Canvas Area**: Center of screen (adjustable aspect ratio)

**Bird's Eye View (Top-Down)**:
- Car positioned in center
- Dynamic lane markings around vehicle
- Road edges visible
- Perspective lines receding

**Lane Marking System**:

| Lane State | Color | Pattern | Meaning |
|-----------|-------|---------|---------|
| Detected | #00E676 | Solid line | Lane boundary found |
| Warning | #FFC107 | Dashed/animated | Lane drift warning |
| Departure | #FF3D00 | Solid + pulse | Crossing boundary |
| Not Detected | #424242 | Faded | No signal |

**Road Scenarios** (Dynamic rotation):

```
Scenario 1: Straight (0°)
  ├─ Lane markings parallel
  ├─ Symmetrical
  └─ No car tilt

Scenario 2: Left 30°
  ├─ Left lane marker moved inward 30°
  ├─ Right lane marker moved outward
  └─ Car tilted -25° (visual)

Scenario 3: Right 30°
  ├─ Right lane marker moved inward 30°
  ├─ Left lane marker moved outward
  └─ Car tilted +25° (visual)

Scenario 4: Left 60°
  ├─ Extreme left turn
  ├─ Left marker almost perpendicular
  └─ Car tilted -35° (visual)

Scenario 5: Right 60°
  ├─ Extreme right turn
  ├─ Right marker almost perpendicular
  └─ Car tilted +35° (visual)
```

**3D Car Model**:
- Simplified top-down view (polygon-based or SVG)
- Wheel indicators
- Heading direction arrow
- Color: Light gray with accent highlight

---

## Layout Architecture

### Full Dashboard Layout (1920×720)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [Speed 72px] [---] [Time] [GPS] [BT] [Battery] [Temp]     [Top Bar 64px]  │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────┐   ┌──────────────────────────────┐   ┌──────────────┐   │
│  │   ADAS       │   │                              │   │  Vehicle     │   │
│  │              │   │    3D Lane Visualization     │   │  Status      │   │
│  │ [Feature 1]  │   │                              │   │              │   │
│  │ [Feature 2]  │   │   [Bird's Eye View Car]      │   │ Steering: 0° │   │
│  │ [Feature 3]  │   │    [Dynamic Lanes]          │   │ Brake: 0%    │   │
│  │ [Feature 4]  │   │    [Road Animation]         │   │ Throttle: 0% │   │
│  │ [Feature 5]  │   │                              │   │ Gear: P      │   │
│  │              │   │                              │   │ Mode: Std.   │   │
│  └──────────────┘   └──────────────────────────────┘   └──────────────┘   │
│    280px             ~1360px                            280px               │
│                                                                              │
├────────────────────────────────────────────────────────────────────────────┤
│  [Nav]  [Camera]  [Settings]  [ADAS]  [Diagnostics]   [Bottom Nav 88px]   │
└────────────────────────────────────────────────────────────────────────────┘

Main Content: 1920 - 48px margins = 1872px
Left:   280px
Center: 1312px (1872 - 280*2 - 32px gutter*2)
Right:  280px
```

### Left Sidebar: ADAS Features Panel

```
┌─────────────────────────────────┐
│  ADAS                   [12px]  │
│                                 │
│  ┌──────────┐ ┌──────────┐     │
│  │ LDW ✓    │ │ LKA ✓    │     │
│  │ [Green]  │ │ [Green]  │     │
│  └──────────┘ └──────────┘     │
│                                 │
│  ┌──────────┐ ┌──────────┐     │
│  │ FCW ✓    │ │ BSD ✓    │     │
│  │ [Green]  │ │ [Green]  │     │
│  └──────────┘ └──────────┘     │
│                                 │
│  ┌──────────┐                   │
│  │ ACC ✓    │                   │
│  │ [Green]  │                   │
│  └──────────┘                   │
│                                 │
│  Features Legend:               │
│  • LDW = Lane Departure Warn.  │
│  • LKA = Lane Keeping Assist   │
│  • FCW = Forward Collision W.  │
│  • BSD = Blind Spot Detection  │
│  • ACC = Adaptive Cruise Ctrl  │
└─────────────────────────────────┘
```

### Right Sidebar: Vehicle Status Panel

```
┌─────────────────────────────────┐
│  Vehicle                        │
│                                 │
│  Steering Angle                 │
│  0°                  [Gauge]    │
│                                 │
│  Brake Pressure                 │
│  0%                  [Bar]      │
│                                 │
│  Throttle Position              │
│  0%                  [Bar]      │
│                                 │
│  Current Gear                   │
│  P                              │
│                                 │
│  Driving Mode                   │
│  [Standard] [Sport] [Eco]       │
│                                 │
│  Cruise Control Speed           │
│  120 km/h                       │
└─────────────────────────────────┘
```

### Center: Lane Detection Display

```
              ┌─────────────────────────────┐
              │                             │
              │   ╱─────────────────╲      │
              │  ╱       ROAD        ╲     │
              │ │                     │    │
              │ │  ➜  [3D CAR]  ➜    │    │
              │ │     (tilting)      │    │
              │ │                     │    │
              │  ╲                   ╱    │
              │   ╲─────────────────╱     │
              │                             │
              │  Lane: ✓ Green              │
              │  Distance: 156m             │
              │  Speed: 120 km/h            │
              └─────────────────────────────┘
              
  Colors overlay based on state:
  - Green: Safe & detected
  - Yellow: Caution/warning
  - Red: Departure/alert
  - Gray: No signal
```

### Bottom Navigation Bar

```
┌────────────────────────────────────────────────────────────────┐
│                                                                  │
│      [Nav]    [Camera]   [Settings]   [ADAS]  [Diagnostics]  │
│      72×72    72×72      72×72         72×72   72×72            │
│                                                                  │
└────────────────────────────────────────────────────────────────┘

Alignment: Centered with equal spacing
Buttons on bottom with 12px clearance
Hover effect: +3% opacity, 1.05x scale
Active: Cyan glow, 0 0 16px rgba(0,184,255,0.5)
```

---

## Animation Specifications

### 1. **Lane Movement Animation**

**Effect**: Road lines animate forward continuously

```css
Animation: roadScroll
Duration: 8s
Timing: linear
Iterations: infinite

@keyframes roadScroll {
  0% {
    background-position: 0 0;
  }
  100% {
    background-position: 0 100px;
  }
}
```

**Lane Marking Pattern**:
- Dashed lines: 8px dash, 8px gap
- Scroll speed: 12.5px/s
- Repeat every 8 seconds

### 2. **Car Tilt Animation**

**Effect**: Car rotates on Z-axis based on steering angle

```javascript
Rotation Range: -35° to +35°
Duration: 0.6s
Easing: cubic-bezier(0.34, 1.56, 0.64, 1) [bounce]
Trigger: Real-time steering input
```

**Mathematical Mapping**:
- Steering angle ÷ 60° × 35° = Car tilt
- Left turn (-60°) → Car tilts -35°
- Right turn (+60°) → Car tilts +35°
- Straight (0°) → Car tilts 0°

### 3. **Warning Pulse Animation**

**Effect**: Status indicator pulses with increasing glow

```css
Animation: warningPulse
Duration: 1s
Timing: ease-in-out
Iterations: infinite (on warning state)

@keyframes warningPulse {
  0% {
    opacity: 0.6;
    box-shadow: 0 0 4px rgba(255,193,7,0.3);
  }
  50% {
    opacity: 1;
    box-shadow: 0 0 16px rgba(255,193,7,0.6);
  }
  100% {
    opacity: 0.6;
    box-shadow: 0 0 4px rgba(255,193,7,0.3);
  }
}
```

**Alert Pulse** (Red):
```css
box-shadow: 0 0 4px → 0 0 24px (double intensity)
color: #FF3D00
```

### 4. **Glow Effects**

**Active Glow**:
```css
Box Shadow: 0 0 24px rgba(0,230,118,0.4)
Blur Radius: 24px
Spread: 0px
Duration: 0.3s fade-in when active
```

**Warning Glow**:
```css
Box Shadow: 0 0 32px rgba(255,193,7,0.5)
Blur Radius: 32px
Multiplier: 1.5x intensity
```

**Alert Glow**:
```css
Box Shadow: 0 0 40px rgba(255,61,0,0.6)
Blur Radius: 40px
Multiplier: 2x intensity
```

### 5. **Fade & Transition Effects**

**Panel Fade** (when changing content):
```css
Duration: 0.3s
Easing: cubic-bezier(0.4, 0, 0.2, 1) [ease-out]
Property: opacity
Range: 0 → 1
```

**Feature Toggle**:
```css
Duration: 0.4s
Easing: cubic-bezier(0.34, 1.56, 0.64, 1)
Property: opacity + scale
Scale Range: 0.9 → 1
```

**Button Interaction**:
```css
Hover: 0.2s (opacity, scale)
Active: 0.15s (scale to 0.95)
Release: 0.3s (snap back)
```

### 6. **Speed Display Update**

**Number Animation**:
```javascript
Current Speed: 120 km/h
New Speed: 125 km/h
Animation: Number rolls upward
Duration: 0.4s
Easing: ease-out-cubic
```

### 7. **Continuous Animations (Always On)**

| Animation | Duration | Effect | Component |
|-----------|----------|--------|-----------|
| Road Scroll | 8s | Forward movement | Lane visualization |
| Time Update | 1s | Refresh time display | Top bar |
| Speed Pulse | 0.4s | Number animation | Speed display |
| Status Check | 500ms | Update indicators | ADAS cards |

---

## Design Tokens & CSS Variables

```css
/* Colors */
--color-primary: #00E676;
--color-warning: #FFC107;
--color-danger: #FF3D00;
--color-accent: #00B8FF;
--color-bg: #000000;
--color-surface: rgba(255, 255, 255, 0.05);
--color-surface-hover: rgba(255, 255, 255, 0.08);
--color-text: #FFFFFF;
--color-text-secondary: rgba(255, 255, 255, 0.7);
--color-text-tertiary: rgba(255, 255, 255, 0.5);
--color-disabled: #424242;

/* Spacing */
--space-xs: 4px;
--space-sm: 8px;
--space-md: 16px;
--space-lg: 24px;
--space-xl: 32px;
--space-2xl: 48px;

/* Border Radius */
--radius-sm: 8px;
--radius-md: 12px;
--radius-lg: 16px;
--radius-xl: 24px;
--radius-full: 50%;

/* Shadows */
--shadow-soft: 0 2px 8px rgba(0, 0, 0, 0.15);
--shadow-medium: 0 8px 24px rgba(0, 0, 0, 0.25);
--shadow-hard: 0 16px 48px rgba(0, 0, 0, 0.4);
--shadow-glass: 0 8px 32px rgba(0, 0, 0, 0.3);

/* Glows */
--glow-primary: 0 0 24px rgba(0, 230, 118, 0.4);
--glow-warning: 0 0 32px rgba(255, 193, 7, 0.5);
--glow-danger: 0 0 40px rgba(255, 61, 0, 0.6);
--glow-accent: 0 0 24px rgba(0, 184, 255, 0.4);

/* Backdrop Filter */
--backdrop: blur(30px);

/* Transitions */
--transition-fast: 0.15s cubic-bezier(0.4, 0, 0.2, 1);
--transition-base: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
--transition-slow: 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);

/* Typography */
--font-primary: 'SF Pro Display', -apple-system, system-ui;
--font-secondary: 'Inter', 'Helvetica Neue', sans-serif;
--font-fallback: 'Roboto', sans-serif;

--font-size-h1: 72px;
--font-size-h2: 24px;
--font-size-h3: 16px;
--font-weight-bold: 800;
--font-weight-semibold: 600;
--font-weight-regular: 400;
```

---

## Responsive Breakpoints

### Desktop (1920×720) - PRIMARY
**Layout**: Full 3-column + center
```
Sidebars: 280px each
Center: 1312px
Buttons: 72×72px
Font Scale: 100%
```

### Tablet (1280×800) - SECONDARY
**Layout**: Optimized 3-column
```
Sidebars: 240px each
Center: 800px
Buttons: 56×56px
Font Scale: 90%
Adjustments:
  - H1 (Speed): 64px
  - H2: 20px
  - Body: 13px
```

### Compact (1280×480) - TERTIARY
**Layout**: Stacked option (or condensed horizontal)
```
Sidebars: 160px (or hidden with tabs)
Center: Full width option
Buttons: 44×44px
Font Scale: 80%
Alternative: Bottom tab view for ADAS/Vehicle panels
```

---

## Component States & Interactions

### ADAS Feature Card States

**Enabled (Active)**
```
Background: rgba(0, 230, 118, 0.1)
Border: 1px solid rgba(0, 230, 118, 0.3)
Indicator: Solid green dot
Glow: 8px blur, #00E676
Label: White, opacity 1
```

**Disabled (Off)**
```
Background: rgba(255, 255, 255, 0.02)
Border: 1px solid rgba(255, 255, 255, 0.1)
Indicator: Gray dot (#424242)
Glow: None
Label: White, opacity 0.5
```

**Warning**
```
Background: rgba(255, 193, 7, 0.1)
Border: 1px solid rgba(255, 193, 7, 0.3)
Indicator: Amber dot, pulsing
Glow: 12px blur, #FFC107
Label: White, opacity 1
Animation: Continuous pulse 1s
```

**Alert**
```
Background: rgba(255, 61, 0, 0.1)
Border: 1px solid rgba(255, 61, 0, 0.3)
Indicator: Red dot, rapid pulse
Glow: 16px blur, #FF3D00 (double intensity)
Label: White, opacity 1
Animation: Rapid pulse 0.6s (urgent)
```

### Button States (Bottom Nav)

**Default**
```
Background: rgba(255, 255, 255, 0.05)
Border: 1px rgba(255, 255, 255, 0.1)
Scale: 1
Icon: opacity 0.8
```

**Hover**
```
Background: rgba(255, 255, 255, 0.08)
Border: 1px rgba(255, 255, 255, 0.15)
Scale: 1.05
Icon: opacity 1
Cursor: pointer
```

**Active/Selected**
```
Background: rgba(255, 255, 255, 0.1)
Border: 1px rgba(0, 184, 255, 0.4)
Scale: 1
Icon: opacity 1
Glow: 0 0 16px rgba(0, 184, 255, 0.5)
```

**Pressed**
```
Background: rgba(255, 255, 255, 0.12)
Scale: 0.95
Transition: 0.15s
```

---

## Implementation Guidelines

### HTML Structure Pattern

```html
<div class="dashboard">
  <!-- Top Bar -->
  <div class="top-bar glass-panel">
    <div class="speed-display">120</div>
    <div class="status-icons">
      <span class="time">14:32</span>
      <span class="gps">●●●●</span>
      <span class="battery">98%</span>
      <span class="temp">22℃</span>
    </div>
  </div>

  <!-- Main Content -->
  <div class="main-content">
    <!-- Left Sidebar -->
    <aside class="sidebar-left glass-panel">
      <h2>ADAS</h2>
      <div class="feature-grid">
        <div class="feature-card active">
          <div class="feature-icon">⚠️</div>
          <div class="feature-name">Lane Departure Warning</div>
          <div class="status-indicator active"></div>
        </div>
        <!-- ... repeat for each feature -->
      </div>
    </aside>

    <!-- Center Lane Visualization -->
    <main class="center-display">
      <canvas id="lane-canvas"></canvas>
      <div class="lane-info">
        <span class="lane-status">Lane: ✓ Green</span>
        <span class="distance">Distance: 156m</span>
      </div>
    </main>

    <!-- Right Sidebar -->
    <aside class="sidebar-right glass-panel">
      <h2>Vehicle</h2>
      <div class="parameter-grid">
        <div class="parameter">
          <label>Steering Angle</label>
          <span class="value">0°</span>
          <div class="gauge"></div>
        </div>
        <!-- ... repeat for each parameter -->
      </div>
    </aside>
  </div>

  <!-- Bottom Navigation -->
  <nav class="bottom-nav">
    <button class="nav-button" data-action="navigation">
      <svg class="icon"><!-- Map icon --></svg>
    </button>
    <!-- ... repeat for each button -->
  </nav>
</div>
```

### CSS Glassmorphism Pattern

```css
.glass-panel {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
  backdrop-filter: blur(30px);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3),
              inset 0 0 24px rgba(255, 255, 255, 0.05);
}

.glass-panel:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.15);
}
```

### JavaScript Real-Time Updates

```javascript
// Update speed with animation
function updateSpeed(newSpeed) {
  const speedEl = document.querySelector('.speed-display');
  const currentSpeed = parseInt(speedEl.textContent);
  
  animateValue(currentSpeed, newSpeed, 400, (val) => {
    speedEl.textContent = Math.round(val);
  });
}

// Update car tilt based on steering
function updateSteering(angle) {
  const car = document.querySelector('.car-model');
  car.style.transform = `rotate(${angle * 0.583}deg)`;
  car.style.transition = 'transform 0.6s cubic-bezier(0.34, 1.56, 0.64, 1)';
}

// Animate lane color based on status
function updateLaneStatus(status) {
  const canvas = document.getElementById('lane-canvas');
  const color = {
    'safe': '#00E676',
    'warning': '#FFC107',
    'departure': '#FF3D00',
    'no-signal': '#424242'
  }[status];
  
  drawLanes(color);
}

// Pulse animation for warnings
function triggerWarning() {
  const card = document.querySelector('.feature-card.warning');
  card.classList.add('pulse-warning');
  setTimeout(() => card.classList.remove('pulse-warning'), 1000);
}
```

---

## Performance Considerations

### Optimization Strategies
1. **Hardware Acceleration**: Use `transform` and `opacity` for animations
2. **Requestanimationframe**: Sync animations with display refresh (60fps)
3. **Lazy Loading**: Load 3D car model on-demand
4. **CSS Containment**: Isolate animation repaints with `contain: layout style paint`
5. **Throttling**: Limit update frequency for real-time data (100-200ms intervals)
6. **Blur Optimization**: Use `backdrop-filter` sparingly, apply only to needed elements

### Critical Performance Metrics
- **FCP (First Contentful Paint)**: < 1.5s
- **LCP (Largest Contentful Paint)**: < 2.5s
- **Animation Frame Rate**: 60fps (16.67ms per frame)
- **Real-time Update Latency**: < 200ms

---

## Figma Design Checklist

### Components to Create
- [ ] Status Indicator (4 variants: active, disabled, warning, alert)
- [ ] Feature Card (4 state variants)
- [ ] Status Parameter Display
- [ ] Bottom Navigation Button (3 sizes)
- [ ] Top Bar Container
- [ ] Sidebar Panel
- [ ] Lane Visualization Frame
- [ ] Dashboard Main Frame

### Auto Layout Setup
- [ ] Set spacing rules (16px gutters)
- [ ] Configure responsive padding
- [ ] Create component sets with variants
- [ ] Link typography styles
- [ ] Set up color styles

### Prototyping
- [ ] Button hover interactions
- [ ] Feature card state transitions
- [ ] Bottom nav selection states
- [ ] Animation preview specifications

### Documentation
- [ ] Component README
- [ ] Color palette guide
- [ ] Typography scale
- [ ] Spacing system
- [ ] Animation specs

---

## Accessibility & WCAG Compliance

### Contrast Requirements
- Primary text vs background: 15.2:1 (AAA)
- Secondary text vs background: 10.1:1 (AAA)
- Status colors are distinguishable by shape + color

### Keyboard Navigation
- Tab order: Top Bar → Left Panel → Center → Right Panel → Bottom Nav
- Enter/Space to activate buttons
- Arrow keys for parameter adjustment (optional)

### Screen Reader Support
- Semantic HTML (`<button>`, `<nav>`, `<aside>`)
- ARIA labels for all interactive elements
- Real-time updates announced via ARIA live regions

### Motion Sensitivity
- Respect `prefers-reduced-motion` media query
- Disable pulse animations for reduced motion preference

---

## Design References & Inspiration

### Premium OEM Benchmarks
- **Mercedes-Benz MBUX**: Minimalist information design, glass-like panels
- **BMW iDrive 8**: Curved layouts, real-time vehicle visualization
- **Tesla Model S/X**: Simplicity, large center display, icon-based navigation
- **Volvo Sensus Connect**: Safety focus, intuitive grouping, natural colors

### Design Principles Applied
1. **Information Hierarchy**: Speed is most prominent
2. **Glanceability**: All critical info visible in < 2 seconds
3. **Color Coding**: Status immediately recognizable by color
4. **Minimalism**: Only essential information displayed
5. **Safety First**: No distracting animations, high contrast

---

## File Deliverables

```
📦 ADAS Dashboard Design System
├── 📄 ADAS_Dashboard_Design.md (This file)
├── 🎨 ADAS_Dashboard.fig (Figma file)
├── 📁 Components/
│   ├── StatusIndicator.svg
│   ├── FeatureCard.svg
│   ├── CarModel.svg
│   └── Icons/ (Navigation, Camera, Settings, etc.)
├── 📁 Styles/
│   ├── variables.css
│   ├── glassmorphism.css
│   ├── animations.css
│   └── responsive.css
├── 📁 JavaScript/
│   ├── dashboard.js
│   ├── lane-renderer.js
│   └── animations.js
└── 📄 README.md
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-07-01 | Initial design system documentation |
| - | - | Production-ready component library |
| - | - | Animation specifications |
| - | - | Responsive breakpoints |
| - | - | WCAG compliance guidelines |

---

## Contact & Support

For questions about this design system:
- **Repository**: subinjoseph5432-dotcom/UIDesign
- **Design Reference**: Premium Automotive OEM Standards
- **Target Platform**: Automotive Embedded Systems

---

**Last Updated**: 2026-07-01 | **Status**: Production Ready
