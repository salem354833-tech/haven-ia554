# Haven AI Platform - Design Guidelines

## Design Approach: Existing System Documentation

**Selected Approach:** Design System (Material Design inspired with custom Haven AI branding)
**Justification:** The platform currently implements a comprehensive, consistent design system optimized for a professional AI learning environment. We are **preserving the existing design** while enhancing security and AI capabilities.

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Default):**
- Background: 222 47% 11% (slate-900 #0F172A)
- Surface: 222 47% 17% (slate-800 #1E293B)
- Surface Secondary: 215 25% 27% (slate-700 #334155)
- Text Primary: 210 40% 98% (slate-50 #F8FAFC)
- Text Secondary: 214 17% 65% (slate-400 #94A3B8)
- Border: 215 25% 27% with 30% opacity

**Light Mode:**
- Background: 0 0% 100% (white)
- Surface: 210 40% 98% (slate-50)
- Surface Secondary: 214 32% 96% (slate-100)
- Text Primary: 222 47% 11% (slate-900)
- Text Secondary: 215 16% 47% (slate-500)

**Brand Colors:**
- Primary: 239 84% 67% (indigo-500 #6366F1)
- Secondary: 258 90% 66% (purple-500 #8B5CF6)
- Accent: 217 91% 60% (blue-500 #3B82F6)

**Status Colors:**
- Success: 160 84% 39% (emerald-500 #10B981)
- Warning: 38 92% 50% (amber-500 #F59E0B)
- Error: 0 72% 60% (red-500 #EF4444)

### B. Typography

**Font Families:**
- Primary: 'Inter', sans-serif (body text, UI)
- Mono: 'JetBrains Mono', monospace (code, technical content)

**Scale:**
- xs: 0.75rem / 1rem line-height
- sm: 0.875rem / 1.25rem
- base: 1rem / 1.5rem
- lg: 1.125rem / 1.75rem
- xl: 1.25rem / 1.75rem
- 2xl: 1.5rem / 2rem
- 3xl: 1.875rem / 2.25rem
- 4xl: 2.25rem / 2.5rem
- 5xl: 3rem / 1
- 6xl: 3.75rem / 1

### C. Layout System

**Spacing Primitives:** Use Tailwind spacing units: 2, 3, 4, 6, 8, 12, 16, 20, 24, 32
- Micro spacing (p-2, p-3, p-4): Component internal padding
- Standard spacing (p-6, p-8): Section padding
- Large spacing (p-12, p-16, p-20): Page sections
- Extra large (p-24, p-32): Hero sections

**Container Widths:**
- max-w-7xl: Main content areas
- max-w-6xl: Narrower content sections
- Full width with inner constraints for hero sections

### D. Component Library

**Navigation:**
- Fixed header with backdrop-blur-md
- Height: h-16 (4rem)
- Logo: Gradient background (primary to secondary) with icon
- Mobile hamburger menu below md breakpoint

**Buttons:**
- Primary: bg-primary hover:bg-primary-600, rounded-lg, px-4 py-2
- Secondary: border border-border hover:border-primary
- Icon buttons: p-2 rounded-lg bg-surface hover:bg-surface-secondary

**Cards:**
- Background: bg-surface
- Border: border border-border
- Rounded: rounded-2xl (1rem)
- Padding: p-6 to p-8
- Hover effects: hover:scale-105 transition-layout

**Forms:**
- Inputs: bg-background border border-border rounded-lg px-4 py-3
- Focus: focus:ring-2 focus:ring-primary focus:border-primary
- Labels: text-sm font-medium mb-2

**Modals/Overlays:**
- Background blur: backdrop-blur-md
- Surface: bg-surface rounded-2xl
- Shadow: shadow-elevation-4
- z-index: z-60 to z-100

**AI Specialization Cards:**
- Icon containers: w-16 h-16, gradient backgrounds per domain
  - Teacher: blue-500 to blue-600
  - Doctor: green-500 to green-600
  - Developer: orange-500 to orange-600
  - Consultant: pink-500 to pink-600
  - General: purple-500 to purple-600
- Hover: group-hover:shadow-glow

### E. Animations & Transitions

**Motion Philosophy:** Minimal, purposeful animations only

**Core Transitions:**
- transition-micro: 150ms ease-out (buttons, small UI)
- transition-layout: 300ms cubic-bezier(0.4, 0, 0.2, 1) (layout changes)
- transition-theme: 300ms for color mode switching

**Animations (Use Sparingly):**
- animate-fade-in: Hero content entrance
- animate-pulse-subtle: Loading indicators only
- No scroll-triggered or continuous animations

### F. Elevation System

- elevation-0: none
- elevation-1: 0 1px 2px rgba(0,0,0,0.05)
- elevation-2: 0 1px 3px rgba(0,0,0,0.1)
- elevation-3: 0 4px 6px rgba(0,0,0,0.1) - Cards
- elevation-4: 0 10px 15px rgba(0,0,0,0.1) - Modals, dropdowns

### G. Accessibility Features

- Dark mode default with light mode toggle
- Focus rings: 2px primary color offset
- Scrollbar: Thin, custom styled (6px width)
- RTL support: Built-in directional utilities
- Reduced motion: @media (prefers-reduced-motion: reduce)
- ARIA labels on interactive elements

---

## Page-Specific Guidelines

**Landing Page:**
- Hero: Full viewport height with gradient background, centered content
- Stats grid: 2x2 on mobile, 4 columns on desktop
- Feature cards: 3-column grid on desktop, stacked on mobile
- Pricing: Comparison layout with highlighted recommended plan

**Authentication:**
- Split-screen on desktop (login left, register right)
- Mobile tabs for switching between forms
- Floating background elements with blur effects

**Chat Interface:**
- Left sidebar (w-80): Conversation list with search
- Main area: Message feed with streaming support
- AI avatar: Gradient circles matching specialization colors
- Input: Fixed bottom with file upload capabilities

**Code Editor:**
- Monaco editor integration
- File explorer sidebar (w-64)
- Output panel: Collapsible bottom panel
- Syntax highlighting per language

**Settings:**
- Left navigation sidebar (sticky)
- Tabbed content area
- Toggle switches for preferences
- Premium badge: Gradient (purple-500 to pink-500)

---

## Images Strategy

**Hero Section:** Large background gradient with floating blur elements (no photo)
**Feature Icons:** SVG icons with gradient containers
**User Avatars:** Circular, 32px to 64px depending on context
**AI Specialization Icons:** Custom SVG per domain type
**No stock photos required** - design uses gradients, icons, and abstract elements

---

## Critical Constraints

1. **Preserve all existing visual designs exactly**
2. **Maintain dark mode as default theme**
3. **Keep existing color palette and gradients**
4. **No new UI components** - only security enhancements
5. **AI integration must use existing chat interface styling**
6. **All security features must be invisible to users** (backend focused)