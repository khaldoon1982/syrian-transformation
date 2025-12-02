# Bel Gits Foundation - Complete Design System Specification

## 🎨 Brand Identity

### Mission
Bel Gits Foundation is a humanitarian organization dedicated to providing hope, dignity, and sustainable support to communities in crisis. We focus on emergency relief, education, healthcare, and community rebuilding with transparency and respect at our core.

### Brand Values
- **Hope**: Uplifting and positive approach to humanitarian work
- **Respect**: Honoring human dignity in all our work
- **Stability**: Reliable, trustworthy, and consistent
- **Transparency**: Open reporting and accountability
- **Community**: Collaborative and inclusive approach
- **Human Dignity**: Person-centered care and support

---

## 🌈 Color Palette

### Primary Colors
```
Deep Royal Blue (Trust & Stability)
- Primary: #1E3A8A
- Light: #3B82F6
- Dark: #1E40AF
- Usage: Headers, primary buttons, navigation

Soft Turquoise (Hope & Freshness)
- Primary: #06B6D4
- Light: #67E8F9
- Dark: #0891B2
- Usage: Accents, highlights, hover states

Warm Sand (Human Warmth)
- Primary: #F59E0B
- Light: #FCD34D
- Dark: #D97706
- Usage: Call-to-action, warm accents
```

### Secondary Colors
```
White (Clarity & Transparency)
- Pure White: #FFFFFF
- Off White: #F9FAFB
- Light Gray: #F3F4F6

Dark Navy (Text)
- Primary Text: #0F172A
- Secondary Text: #475569
- Muted Text: #64748B

Coral/Warm Orange (CTA Buttons)
- Primary: #F97316
- Hover: #EA580C
- Light: #FDBA74
```

### Semantic Colors
```
Success Green: #10B981
Warning Yellow: #F59E0B
Error Red: #EF4444
Info Blue: #3B82F6
```

---

## 📝 Typography

### Font Families
```css
/* Headings - Rounded, modern, friendly */
--font-heading: 'Poppins', 'Nunito', 'Inter', sans-serif;

/* Body - Highly readable */
--font-body: 'Lato', 'Open Sans', 'Source Sans Pro', sans-serif;

/* Arabic Support */
--font-arabic: 'Cairo', 'Tajawal', sans-serif;
```

### Type Scale
```
Hero Title (Desktop): 64px / 4rem - Bold (700)
Hero Title (Mobile): 40px / 2.5rem - Bold (700)

H1: 48px / 3rem - Bold (700)
H2: 40px / 2.5rem - SemiBold (600)
H3: 32px / 2rem - SemiBold (600)
H4: 24px / 1.5rem - SemiBold (600)
H5: 20px / 1.25rem - Medium (500)
H6: 18px / 1.125rem - Medium (500)

Body Large: 20px / 1.25rem - Regular (400)
Body: 16px / 1rem - Regular (400)
Body Small: 14px / 0.875rem - Regular (400)
Caption: 12px / 0.75rem - Regular (400)

Line Height:
- Headings: 1.2 - 1.3
- Body: 1.6 - 1.8
```

---

## 🧩 Component Library

### 1. Buttons

#### Primary Button
```
Background: #F97316 (Coral Orange)
Hover: #EA580C
Text: White
Padding: 16px 32px
Border Radius: 8px
Font: 16px, SemiBold
Shadow: 0 4px 6px rgba(0,0,0,0.1)
Transition: all 0.3s ease
```

#### Secondary Button
```
Background: #1E3A8A (Royal Blue)
Hover: #1E40AF
Text: White
Padding: 16px 32px
Border Radius: 8px
```

#### Outline Button
```
Background: Transparent
Border: 2px solid #1E3A8A
Hover Background: #1E3A8A
Hover Text: White
Text: #1E3A8A
Padding: 14px 30px
Border Radius: 8px
```

### 2. Cards

#### Program Card
```
Background: White
Border: 1px solid #E2E8F0
Border Radius: 12px
Padding: 24px
Shadow: 0 4px 12px rgba(0,0,0,0.08)
Hover Shadow: 0 8px 24px rgba(0,0,0,0.12)
Transition: transform 0.3s, shadow 0.3s
Hover Transform: translateY(-4px)
```

#### Impact Story Card
```
Background: White
Border Radius: 16px
Overflow: hidden
Image Height: 240px
Padding: 24px
Shadow: 0 4px 16px rgba(0,0,0,0.1)
```

#### Testimonial Card
```
Background: #F9FAFB
Border-Left: 4px solid #06B6D4
Padding: 32px
Border Radius: 12px
```

### 3. Forms

#### Input Field
```
Background: White
Border: 2px solid #E2E8F0
Focus Border: #06B6D4
Padding: 12px 16px
Border Radius: 8px
Font Size: 16px
Transition: border-color 0.3s
```

#### Textarea
```
Min Height: 120px
Resize: vertical
```

### 4. Navigation

#### Desktop Navigation
```
Background: White
Height: 80px
Shadow: 0 2px 8px rgba(0,0,0,0.05)
Sticky: top
Z-index: 1000
```

#### Mobile Navigation
```
Hamburger Menu
Slide-in from right
Full height overlay
Background: White
```

---

## 📐 Layout System

### Grid System
```
Max Width: 1280px
Columns: 12
Gutter: 24px
Margin: 24px (mobile), 48px (desktop)
```

### Spacing Scale
```
xs: 4px
sm: 8px
md: 16px
lg: 24px
xl: 32px
2xl: 48px
3xl: 64px
4xl: 96px
5xl: 128px
```

### Breakpoints
```
Mobile: 320px - 767px
Tablet: 768px - 1023px
Desktop: 1024px - 1439px
Large Desktop: 1440px+
```

---

## 🎭 Visual Elements

### Shadows
```
Small: 0 2px 4px rgba(0,0,0,0.06)
Medium: 0 4px 12px rgba(0,0,0,0.08)
Large: 0 8px 24px rgba(0,0,0,0.12)
XLarge: 0 16px 48px rgba(0,0,0,0.16)
```

### Border Radius
```
Small: 4px
Medium: 8px
Large: 12px
XLarge: 16px
Full: 9999px (pills/circles)
```

### Transitions
```
Fast: 0.15s ease
Normal: 0.3s ease
Slow: 0.5s ease-in-out
```

---

## 🖼️ Imagery Guidelines

### Photography Style
- Human-centered: families, children, communities
- Warm lighting with natural colors
- Authentic, candid moments
- Diverse representation
- Dignified portrayal (no distressing images)
- Professional quality, high resolution

### Image Ratios
```
Hero Images: 16:9
Card Images: 4:3
Portrait Images: 3:4
Square Images: 1:1
```

### Image Overlays
```
Dark Overlay: rgba(0,0,0,0.4)
Gradient Overlay: linear-gradient(180deg, transparent, rgba(0,0,0,0.6))
```

---

## 🎯 Iconography

### Style
- Outline style icons
- Consistent stroke width: 2px
- Simple and recognizable
- Color: Primary Blue or Turquoise

### Common Icons
- Heart: Compassion
- Hands: Support
- Globe: Global reach
- Book: Education
- Medical Cross: Healthcare
- Home: Shelter
- Users: Community
- Shield: Protection
- Award: Impact

---

## ✨ Animation & Interactions

### Hover Effects
```
Buttons: Scale(1.02) + Shadow increase
Cards: TranslateY(-4px) + Shadow increase
Links: Color change + Underline
Images: Scale(1.05) + Brightness(1.1)
```

### Loading States
```
Skeleton screens with pulse animation
Loading spinner: Turquoise color
Progress bars: Gradient (Blue to Turquoise)
```

### Page Transitions
```
Fade in: 0.3s
Slide up: 0.5s with ease-out
Stagger animations for lists
```

---

## 📱 Responsive Design Principles

### Mobile-First Approach
1. Start with mobile layout
2. Progressive enhancement for larger screens
3. Touch-friendly targets (minimum 44px)
4. Readable fonts without zooming
5. Optimized images for mobile bandwidth

### Key Responsive Patterns
- Stacked layout on mobile → Grid on desktop
- Hamburger menu on mobile → Full nav on desktop
- Single column → Multi-column
- Full-width CTAs on mobile → Inline on desktop

---

## ♿ Accessibility Standards

### WCAG 2.1 Level AA Compliance
- Color contrast ratio minimum 4.5:1 for text
- Keyboard navigation support
- Screen reader friendly
- Alt text for all images
- ARIA labels where needed
- Focus indicators visible
- Skip to main content link
- Semantic HTML5 elements

---

## 🌍 Internationalization

### RTL Support (Arabic)
- Flip layout direction
- Mirror icons where appropriate
- Maintain visual hierarchy
- Use appropriate Arabic fonts

### Content Strategy
- Bilingual content (English/Arabic)
- Cultural sensitivity
- Localized imagery
- Date/number formatting

---

## 📊 Component Usage Examples

### Homepage Sections
1. Hero (Full-width, centered)
2. Mission Statement (Centered, max-width 800px)
3. Programs (3-4 column grid)
4. Impact Stats (4-column grid)
5. Success Stories (2-column grid)
6. Donation CTA (Full-width, gradient background)
7. Latest News (3-column grid)
8. Partners (Logo grid)

### Page Templates
- Standard Page: Header + Content + Footer
- Program Detail: Hero + Description + Gallery + CTA
- Blog Post: Header + Featured Image + Content + Sidebar
- Donation Flow: Multi-step form with progress indicator

---

This design system ensures consistency, accessibility, and emotional impact across all pages of the Bel Gits Foundation website.
