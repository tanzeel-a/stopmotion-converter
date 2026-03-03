# Verdant Pages Frontend Skill Reference

A complete reference for fonts, styles, animations, and patterns used in this blog website.

---

## Tech Stack

| Technology | Purpose |
|------------|---------|
| React 18 + TypeScript | UI Framework |
| Vite | Build Tool |
| Tailwind CSS | Utility-first CSS |
| shadcn/ui | Component Library |
| Framer Motion | Animations |
| Supabase | Backend (auth, database) |
| React Router | Navigation |

---

## Typography

### Font Families

| Font | CSS Variable | Tailwind Class | Usage |
|------|--------------|----------------|-------|
| **Manrope** | `--font-heading`, `--font-sans` | `font-heading`, `font-sans` | Headings, UI elements, body text |
| **Source Serif 4** | `--font-serif`, `--font-content` | `font-serif` | Blog content, blockquotes |

### Font Weights (Manrope)
- 400 (Regular)
- 500 (Medium)
- 600 (Semibold)
- 700 (Bold)
- 800 (Extra Bold)

### Font Weights (Source Serif 4)
- 400, 500, 600, 700

### Typography Scale (Blog Content - `.prose-nature`)

```css
h1: text-3xl md:text-4xl (font-weight: 600, line-height: 1.15)
h2: text-2xl md:text-3xl (font-weight: 600, line-height: 1.2)
h3: text-xl md:text-2xl (font-weight: 600, line-height: 1.3)
p:  text-lg leading-8 (line-height: 2rem)
```

---

## Color System

### Light Mode

| Variable | HSL Value | Usage |
|----------|-----------|-------|
| `--background` | 140 8% 96% | Page background |
| `--foreground` | 165 15% 11% | Primary text |
| `--card` | 40 24% 99% | Card backgrounds |
| `--primary` | 166 16% 12% | Primary buttons |
| `--secondary` | 165 12% 92% | Secondary elements |
| `--muted` | 165 15% 93% | Muted backgrounds |
| `--muted-foreground` | 165 9% 33% | Muted text |
| `--accent` | 146 42% 31% | Green accent (links, highlights) |
| `--border` | 165 14% 82% | Borders |
| `--destructive` | 0 84% 60% | Error states |

### Dark Mode

| Variable | HSL Value | Usage |
|----------|-----------|-------|
| `--background` | 160 25% 3% | Page background |
| `--foreground` | 38 16% 92% | Primary text |
| `--card` | 166 16% 10% | Card backgrounds |
| `--primary` | 38 16% 92% | Primary buttons |
| `--muted-foreground` | 40 10% 70% | Muted text |
| `--accent` | 146 35% 46% | Green accent |
| `--border` | 165 10% 25% | Borders |

### Nature Colors

| Variable | Light Mode | Dark Mode | Usage |
|----------|------------|-----------|-------|
| `--nature-leaf` | 145 45% 40% | 145 40% 35% | Leaf elements |
| `--nature-petal` | 350 60% 75% | 350 50% 60% | Petal elements |
| `--nature-butterfly` | 200 70% 60% | - | Butterfly (light) |
| `--nature-firefly` | - | 55 100% 70% | Firefly (dark) |

---

## Glass Morphism

### CSS Variables

```css
--glass-bg: 38 26% 99% / 0.88;      /* Light mode */
--glass-bg: 166 16% 10% / 0.9;      /* Dark mode */
--glass-border: 165 14% 80% / 0.8;
--glass-blur: 8px;
--glass-shadow: 0 10px 30px rgba(17, 24, 39, 0.05);
```

### Glass Classes

| Class | Description |
|-------|-------------|
| `.glass` | Standard glass effect (8px blur) |
| `.glass-thick` | Thick glass effect (12px blur) |
| `.glass-card` | Glass + rounded-2xl + p-6 + hover effect |

### GlassCard Component

```tsx
import { GlassCard } from "@/components/GlassCard";

<GlassCard variant="default" hover={true}>
  {children}
</GlassCard>

// Variants: "default" | "thick" | "subtle"
```

---

## Animations (Framer Motion)

### Import

```tsx
import {
  fadeInUp,
  fadeIn,
  staggerContainer,
  cardVariants,
  pageTransition,
  slideInRight,
  scaleIn
} from "@/lib/animations";
```

### Available Variants

| Variant | Duration | Description |
|---------|----------|-------------|
| `fadeInUp` | 0.4s | Fade in with upward movement (y: 20 -> 0) |
| `fadeIn` | 0.3s | Simple opacity fade |
| `staggerContainer` | 0.08s stagger | Container for staggered children |
| `cardVariants` | 0.4s | Card entrance with scale + hover lift |
| `pageTransition` | 0.4s | Page-level transition |
| `slideInRight` | 0.3s | Slide in from right (x: 20 -> 0) |
| `scaleIn` | 0.3s | Scale up from 0.95 |

### Usage Patterns

```tsx
// Page transition
<motion.div
  variants={pageTransition}
  initial="initial"
  animate="animate"
>

// Staggered list
<motion.div variants={staggerContainer} initial="initial" animate="animate">
  {items.map(item => (
    <motion.div key={item.id} variants={fadeInUp}>
      <Card />
    </motion.div>
  ))}
</motion.div>

// Card with hover
<motion.div variants={cardVariants} whileHover="hover">
```

### Tailwind Animations

| Animation | Duration | Description |
|-----------|----------|-------------|
| `animate-fade-in` | 0.5s | Fade in with slight Y movement |
| `animate-scale-in` | 0.2s | Scale from 0.95 |
| `animate-slide-in-right` | 0.3s | Slide from right |
| `animate-float` | 6s infinite | Floating effect |
| `animate-sway` | 4s infinite | Swaying rotation |
| `animate-drift` | 15s infinite | Drifting movement |
| `animate-glow` | 3s infinite | Pulsing glow |

---

## Responsive Breakpoints

| Breakpoint | Width | Usage |
|------------|-------|-------|
| `sm` | 640px | Small tablets |
| `md` | 768px | Tablets |
| `lg` | 1024px | Laptops |
| `xl` | 1280px | Desktops |
| `2xl` | 1400px | Large screens |

### Testing Widths
- Mobile: 375px
- Tablet: 768px
- Desktop: 1440px

---

## Border Radius

| Token | Value |
|-------|-------|
| `rounded-sm` | calc(0.75rem - 4px) |
| `rounded-md` | calc(0.75rem - 2px) |
| `rounded-lg` | 0.75rem |
| `rounded-2xl` | 1.5rem |
| `rounded-3xl` | 2rem |

---

## Layout Components

### Page Shell

```tsx
<motion.div
  className="min-h-screen flex flex-col"
  variants={pageTransition}
  initial="initial"
  animate="animate"
>
  <Navbar />
  <main className="flex-1 px-4">
    {/* content */}
  </main>
  <Footer />
</motion.div>
```

### Editorial Shell

```tsx
<div className="editorial-shell">
  {/* max-width: 76rem, responsive padding */}
</div>
```

### Card Grid

```tsx
<motion.div
  className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 2xl:grid-cols-4 gap-4"
  variants={staggerContainer}
>
  {items.map(item => (
    <motion.div key={item.id} variants={fadeInUp}>
      <Card />
    </motion.div>
  ))}
</motion.div>
```

---

## Utility Classes

### Focus Ring
```css
.focus-ring {
  @apply focus:outline-none focus:ring-2 focus:ring-ring
         focus:ring-offset-2 focus:ring-offset-background;
}
```

### Text Balance
```css
.text-balance { text-wrap: balance; }
```

### Custom Scrollbar
```css
.custom-scrollbar {
  scrollbar-width: thin;
  scrollbar-color: hsl(var(--border)) transparent;
}
```

### Reading Progress Bar
```css
.reading-progress {
  @apply fixed top-0 left-0 h-1 z-50;
  background: linear-gradient(90deg, hsl(var(--accent)), hsl(var(--accent) / 0.65));
}
```

---

## Component Library (shadcn/ui)

Available components in `@/components/ui/`:

- **Layout**: accordion, aspect-ratio, card, resizable, separator, tabs
- **Forms**: button, checkbox, form, input, label, radio-group, select, slider, switch, textarea
- **Feedback**: alert, alert-dialog, dialog, drawer, progress, skeleton, toast, tooltip
- **Navigation**: breadcrumb, dropdown-menu, menubar, navigation-menu, pagination, sidebar
- **Data Display**: avatar, badge, calendar, carousel, chart, hover-card, popover, table
- **Utility**: collapsible, command, context-menu, scroll-area, sheet, toggle, toggle-group

### Import Pattern
```tsx
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
```

---

## Custom Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `GlassCard` | `@/components/GlassCard` | Glass morphism card wrapper |
| `Navbar` | `@/components/Navbar` | Site navigation |
| `Footer` | `@/components/Footer` | Site footer |
| `BlogCard` | `@/components/BlogCard` | Blog post card |
| `ReadingProgress` | `@/components/ReadingProgress` | Scroll progress bar |
| `TableOfContents` | `@/components/TableOfContents` | Blog TOC sidebar |
| `ThemeToggle` | `@/components/ThemeToggle` | Dark/light mode toggle |
| `SEO` | `@/components/SEO` | Meta tags component |
| `ParallaxBackground` | `@/components/ParallaxBackground` | Animated background |
| `HeroVideoSection` | `@/components/HeroVideoSection` | Hero with video |
| `ProfileSidebar` | `@/components/ProfileSidebar` | Author profile sidebar |

---

## Utility Functions

### cn() - Class Name Merger
```tsx
import { cn } from "@/lib/utils";

<div className={cn("base-class", condition && "conditional-class", className)} />
```

---

## File Structure

```
src/
  components/
    ui/              # shadcn/ui components
    editor/          # Blog editor components
  pages/             # Route pages
  hooks/             # Custom hooks (useTypewriter, use-mobile, use-toast)
  lib/               # Utilities (utils.ts, animations.ts, pdfExtractor.ts)
  config/            # Configuration (blogs.ts)
  integrations/      # Supabase integration
  content/           # Markdown blog posts
```

---

## Best Practices

1. **Import Order**: React > third-party > local components > utils > types
2. **Mobile First**: Start with mobile styles, add breakpoint overrides
3. **Animations**: Keep durations between 0.2-0.4s
4. **Accessibility**: WCAG AA contrast (4.5:1 for text)
5. **Performance**: Use `will-change` sparingly, prefer CSS transforms
6. **Typography**: Use `font-heading` for titles, `font-serif` for blog content
