# PFC London - Premium Financial Consultancy Design Guidelines

## Design Approach
**Reference-Based**: Inspired by Blackstone.com's sophisticated corporate aesthetic - authoritative minimalism through stark black/white contrast, video-first storytelling, and thought leadership positioning. Trust built through elegant restraint and professional gravitas.

## Color Palette

### Monochromatic Foundation
- **Background Primary**: 0 0% 100% (pure white)
- **Background Deep**: 0 0% 4% (deep black for premium sections)
- **Surface Elevated**: 0 0% 8% (dark cards on black backgrounds)
- **Text Primary**: 0 0% 10% (near-black headlines on white)
- **Text Primary Inverse**: 0 0% 98% (white text on black)
- **Text Secondary**: 0 0% 45% (professional gray)
- **Border Subtle**: 0 0% 90% (light dividers)
- **Border Dark**: 0 0% 20% (dark dividers)
- **Accent Gold**: 43 80% 55% (sparingly for premium emphasis)

## Typography
- **Primary Font**: Palatino Linotype - classic, elegant serif
- **Headings**: Palatino - sophisticated and timeless
- **Subheadings**: Palatino - refined and professional
- **Body**: Palatino - excellent readability and elegance
- **Stats**: Palatino - elegant numerics
- **Size Scale**: text-sm (14px), text-base (16px), text-xl (20px), text-3xl (30px), text-5xl (48px), text-7xl (72px)
- **Note**: Palatino is a classic Renaissance serif typeface known for its elegance and excellent readability

## Layout System
**Spacing Primitives**: Tailwind units of 4, 8, 12, 16, 24, 32, 40, 48
- Video hero: min-h-screen
- Content sections: py-24 to py-40 (desktop), py-16 to py-20 (mobile)
- Premium spacing: py-32 for featured sections
- Container: max-w-7xl mx-auto px-8
- Grid gaps: gap-12 to gap-16

## Core Components

### Minimal Navigation
- Transparent on scroll with subtle backdrop-blur-sm, transitions to white/black based on scroll position
- Logo left, 3-4 essential links center (Services, Expertise, Insights), "Schedule Consultation" CTA right
- Text: text-sm tracking-wide uppercase
- Sticky with shadow-sm when scrolled
- CTA: bg-black text-white px-8 py-3 hover:bg-black/90

### Video Hero Section
- Full viewport (min-h-screen) with professional corporate video background (London financial district, executive meetings, global markets)
- Video overlay: gradient from transparent to black/20 for text contrast
- Centered content with max-w-4xl
- Headline: text-7xl font-bold tracking-tight mb-8 leading-tight
- Subhead: text-2xl font-light max-w-3xl mb-12 leading-relaxed
- Single prominent CTA: white text on black background px-12 py-4 with backdrop-blur-md, no hover effects on button itself
- Scroll indicator: subtle down arrow at bottom

### Thought Leadership Section
- Black background (bg-deep) with white text, py-40
- 2-column layout: Large stat/insight left (text-6xl font-light), editorial content right (max-w-2xl)
- Featured article cards: 3-column grid below, each with image, category tag, headline (text-2xl), excerpt, read time
- Cards: bg-elevated rounded-none border border-dark p-8 hover:border-gold/30 transition

### Services Overview
- White background, py-32
- Headline section: text-5xl font-bold mb-20
- 2-column grid (not 3) for premium feel, gap-16
- Service cards: minimalist with large icon or image header, title (text-3xl font-bold mb-6), description (text-lg text-secondary leading-relaxed)
- No borders, separation through white space
- Subtle shadow-sm on hover

### Expertise Showcase
- Alternating black/white sections for visual rhythm
- Large format: single-column content with full-width professional imagery
- Content block: max-w-3xl mx-auto, headline (text-5xl mb-8), body (text-xl leading-relaxed)
- Professional images: aspect-video with subtle shadow-lg, positioned between content blocks
- 3-4 expertise areas, each full-width section

### Video Insights Grid
- White background, py-32
- Section headline: text-5xl font-bold mb-20
- 3-column video thumbnail grid
- Each: video thumbnail with play overlay, category, title (text-xl font-semibold), speaker name, duration
- Hover: subtle scale transform, shadow-xl

### Client Trust Indicators
- Black background, py-24
- Centered headline: text-4xl font-light mb-16
- Logo wall: 6-8 prominent client logos in white/grayscale, opacity-60 hover:opacity-100
- Below: 4-column stats - large numbers (text-6xl font-light), small labels (text-sm uppercase tracking-widest)

### Team Leadership
- White background, py-32
- Grid: 3-column professional headshots
- Each: large portrait (aspect-square), name (text-2xl font-semibold), title (text-base text-secondary), 1-line expertise
- Hover: subtle shadow-lg, no transformation
- Minimal design, focus on professionalism

### Consultation Booking CTA
- Full-width black section, py-40
- Centered content: max-w-4xl
- Headline: text-6xl font-bold text-white mb-8
- Supporting text: text-xl font-light text-white/80 mb-12
- Form inline: email input + submit button in single row, max-w-2xl mx-auto
- Input: border border-white/20 bg-white/5 text-white px-6 py-4
- Submit: bg-white text-black px-12 py-4 hover:bg-white/90

### Contact Section
- White background, py-32
- 2-column: form left (55%), office information right (45%)
- Form inputs: border border-subtle px-6 py-4 text-lg focus:border-black focus:outline-none
- Submit: full-width bg-black text-white py-4
- Office info: address, phone, email in text-lg with generous line-height, professional office image below

### Premium Footer
- Black background, border-t border-dark, py-20
- 4-column: Services, Insights, Company, Legal
- Links: text-base text-white/60 hover:text-white
- Bottom row: Logo, regulatory text (text-xs text-white/40), social icons
- Newsletter: white input with black button, max-w-md

## Images

### Large Hero Video/Image
Primary: Looping professional video of London financial district at dusk, modern office interiors with floor-to-ceiling windows, executive team in conference room. Fallback: High-resolution cityscape with financial landmarks.

### Section Images
- **Expertise**: Executive portraits in professional settings, team collaboration in modern workspace
- **Thought Leadership**: Abstract financial graphics, data visualization, global markets imagery
- **Office/Contact**: London office exterior (prestigious address), interior workspace, meeting rooms
- **Team**: Professional headshots against neutral backgrounds, corporate style

### Video Content
- Hero section background video
- Insights section: 6-9 thought leadership video thumbnails
- Use high-quality professional footage throughout

## Special Design Elements
- **Flat Design**: No gradients, shadows used sparingly (shadow-sm for cards, shadow-lg for prominent images)
- **Typography Hierarchy**: Extreme size contrasts (text-7xl headlines vs text-base body)
- **White Space**: Generous py-32 to py-40, emphasize breathing room
- **Minimal Borders**: Use white space for separation, borders only when essential
- **Gold Accent**: Reserved for premium highlights, hover states, active navigation
- **Video Integration**: Background videos with subtle overlays, inline video players
- **No Glassmorphic Effects**: Except backdrop-blur-md on buttons overlaying images/videos

## Content Hierarchy
1. Full-screen video hero with bold headline and single CTA
2. Thought leadership feature (black background)
3. Services overview (2-column minimal cards)
4. Expertise showcase (alternating sections with large imagery)
5. Video insights grid
6. Client trust indicators (logo wall + stats on black)
7. Team leadership (professional headshots)
8. Booking CTA (full-width black with inline form)
9. Contact information (2-column)
10. Premium footer

**Design Principle**: Sophisticated authority through stark simplicity - black and white creates premium perception. Large typography, generous spacing, and video-first approach communicate thought leadership. Every element reinforces corporate gravitas through elegant minimalism.