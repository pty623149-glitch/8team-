---
name: Field Utility AI
colors:
  surface: '#f7f9ff'
  surface-dim: '#d5dae4'
  surface-bright: '#f7f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef4fd'
  surface-container: '#e9eef8'
  surface-container-high: '#e3e8f2'
  surface-container-highest: '#dde3ec'
  on-surface: '#161c23'
  on-surface-variant: '#42474e'
  inverse-surface: '#2b3138'
  inverse-on-surface: '#ecf1fa'
  outline: '#73777f'
  outline-variant: '#c3c6cf'
  surface-tint: '#3b618b'
  primary: '#002849'
  on-primary: '#ffffff'
  primary-container: '#123e67'
  on-primary-container: '#85aad9'
  inverse-primary: '#a4c9fa'
  secondary: '#a23f00'
  on-secondary: '#ffffff'
  secondary-container: '#fd6c19'
  on-secondary-container: '#581f00'
  tertiary: '#002d28'
  on-tertiary: '#ffffff'
  tertiary-container: '#00453f'
  on-tertiary-container: '#48b8ab'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#a4c9fa'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#204972'
  secondary-fixed: '#ffdbcd'
  secondary-fixed-dim: '#ffb595'
  on-secondary-fixed: '#360f00'
  on-secondary-fixed-variant: '#7c2e00'
  tertiary-fixed: '#89f5e7'
  tertiary-fixed-dim: '#6bd8cb'
  on-tertiary-fixed: '#00201d'
  on-tertiary-fixed-variant: '#005049'
  background: '#f7f9ff'
  on-background: '#161c23'
  surface-variant: '#dde3ec'
typography:
  display-lg:
    fontFamily: Noto Sans
    fontSize: 34px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Noto Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Sans
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-md:
    fontFamily: Noto Sans
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 30px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Noto Sans
    fontSize: 19px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.01em
  body-xl-prominent:
    fontFamily: Noto Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Noto Sans
    fontSize: 17px
    fontWeight: '500'
    lineHeight: 25px
    letterSpacing: -0.005em
  body-md:
    fontFamily: Noto Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 22px
    letterSpacing: 0em
  label-lg:
    fontFamily: Noto Sans
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 22px
    letterSpacing: 0em
  label-md:
    fontFamily: Noto Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Noto Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  data-mono:
    fontFamily: Noto Sans
    fontSize: 18px
    fontWeight: '700'
    lineHeight: 24px
    letterSpacing: -0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1.25rem
  space-xs: 0.375rem
  space-sm: 0.625rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.25rem
---

## Brand & Style
This design system is tailored for on-site interior contractors, specialized technicians, and independent trade businesses operating in dynamic, high-glare, and physically demanding environments. The interface communicates functional reliability, instant clarity, and robust precision.

The visual direction combines **Industrial Utility** and **Tactile Modernism**:
- **Field-Ready Ergonomics**: Ample touch targets (minimum 52px for primary actions), oversized readable typography, and heavy visual contrast to support outdoor sunlight and one-handed operation.
- **Physical Metaphor**: Clear boundary lines, segmented physical cards, and solid press states that evoke physical field instruments rather than ethereal software.
- **Tone & Mood**: Direct, dependable, pragmatic, and unpretentious. The interface minimizes decorative friction to deliver automated AI cost breakdowns, itemized specs, and instant signature captures rapidly.

## Colors
The palette is calibrated for high luminance contrast, safety signaling, and decisive hierarchy under varied lighting conditions:

- **Primary (`#123E67` - Safety Steel Blue)**: Establishes a grounded, professional foundation. Used for navigation bars, primary structural headers, high-level estimate cards, and verified badge backgrounds.
- **Secondary (`#E65C00` - Signal Amber/Orange)**: Represents energetic field action, urgency, and high-visibility markers. Used for primary conversion triggers (e.g., "AI 견적 생성", "견적서 전송"), active status highlights, and calculation alerts.
- **Tertiary (`#0D9488` - Precision Teal)**: Signals calculation accuracy, automated AI completion tags, and confirmed profit margin metrics.
- **Neutral Palette**:
  - Background Base: `#F4F6F8` (Warm industrial off-white, anti-glare).
  - Surface Pure: `#FFFFFF` (High-contrast card and sheet background).
  - Border/Divider: `#D8DFE6` (Crisp structural delimiters).
  - Text Primary: `#181E24` (Deep slate, targeting WCAG AAA ratio on white).
  - Text Secondary: `#515E6C` (Muted technical details and dimensional units).

## Typography
Typography is configured using Noto Sans (interchangeable with Pretendard in production Korean implementations) to maximize legibility of Hangul glyphs, numbers, and construction dimensions (㎡, 평, EA, 개소).

- **High-Visibility Large Text Mode**: The system incorporates `body-xl-prominent` (20px) and `label-lg` (16px) for baseline data fields to support technicians wearing gloves or inspecting screens at arm’s length.
- **Data & Currencies**: Numerical values for quote estimates and square footage rely on tight tracking (`-0.02em`) with bold structural weights to prevent misreading digits.
- **Hierarchy Rules**: Every estimation line item couples a strong Korean descriptor with clear units and prices, avoiding sub-12px micro-type anywhere in the workflow.

## Layout & Spacing
The layout relies on a mobile-first fluid grid optimized for thumb-reach ergonomics:

- **Vertical Grid Rhythm**: 4-column layout on handheld screens with a permanent 1.25rem (20px) outer edge margin to isolate interactive cards from curved screen boundaries.
- **One-Handed Operational Zones**: Primary execution controls are anchored to bottom bars and bottom sheets within the lower 40% vertical zone of the screen.
- **Responsive Handling**:
  - **Phone (< 600px)**: Single-column vertical stacking for estimation categories (자재비, 노무비, 경비).
  - **Tablet (600px - 1024px)**: 8-column layout split into a 5-column live editor and a 3-column live estimate preview card.

## Elevation & Depth
In harsh exterior lighting, subtle blurry shadows lose definition. This design system pairs tonal depth with sharp structural outlines:

- **Surface Hierarchy**:
  - `Level 0 (Canvas)`: Flat `#F4F6F8` base canvas.
  - `Level 1 (Card)`: Pure `#FFFFFF` surface enclosed by a 1.5px solid border (`#D8DFE6`) and a crisp low-blur drop: `0px 2px 4px rgba(18, 62, 103, 0.06)`.
  - `Level 2 (Active/Tapped Card)`: 2px tinted border (`#123E67`) with zero blur displacement to mimic physical depression.
  - `Level 3 (Modal / Bottom Sheet)`: Elevated via dark high-density barrier: `0px -6px 20px rgba(18, 30, 42, 0.16)` paired with a 50% opacity backdrop overlay (`rgba(18, 30, 42, 0.5)`).
- **Physical Feedback**: Buttons and interactive cells shift background tone and outline weight instantly upon press, providing unmistakable tactile response.

## Shapes
A consistent `roundedness: 2` (0.5rem / 8px baseline) provides a functional, tool-like appearance that avoids the toy-like look of fully pill-shaped surfaces while remaining comfortable to touch:

- **Cards & Inputs**: 8px (`rounded-md`) corners to maintain compact information layout.
- **Modal Dialogues & Bottom Sheets**: 16px (`rounded-lg`) top corners to clearly differentiate sliding overlays from the background canvas.
- **Status Tags & Indicator Chips**: 6px (`rounded-sm`) to frame numerical data tightly.

## Components

### Buttons
- **Primary Action (CTA)**: High-contrast `#E65C00` surface, `#FFFFFF` text (`label-lg`), minimum height of 54px, 8px border-radius. Active state renders `#CC5200`.
- **Secondary Action**: `#123E67` surface or 1.5px `#123E67` outline with `#123E67` bold typography, minimum height 50px.
- **Destructive/Reset**: Ghost button with `#D32F2F` text and light-red pressed state.

### Bottom Sheets (현장 빠른 입력창)
- Anchored to bottom edge with high-contrast pull-handle (36px x 4px in `#9AA8B6`).
- Directly houses the numerical keyboard, AI voice-to-text prompt triggers, and itemized material select lists without obscuring total estimate tallies.

### Estimate Line Cards (견적 상세 카드)
- Contained white boxes with bold category badges (`자재`, `인건비`, `철거`).
- Contains oversized editable quantity tickers (`-` and `+` triggers sized 44px x 44px minimum).
- Clear unit display (e.g., `35,000원 / 3.3㎡`) using `data-mono` typography.

### Form Inputs & Quantity Selectors
- Background `#FFFFFF` with 1.5px `#D8DFE6` border, expanding to 2px `#123E67` on focus.
- 52px input height to prevent mis-taps on construction sites.
- Permanent visible labels positioned above inputs rather than floating placeholder labels.

### Chips & Badges
- **Status Chips**: 32px height, 6px radius.
- **AI Complete Tag**: Pale teal background (`#CCFBF1`) with `#0D9488` bold text and an automated computation icon.
- **Urgent/Pending Tag**: Pale amber background (`#FFEDD5`) with `#C2410C` text.

### Quick Camera/Photo Measurement Attachment
- Dotted structural card box with a high-contrast camera glyph and a bold "현장 사진 추가 / 실측 AI 분석" label.