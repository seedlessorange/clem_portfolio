# Personal Portfolio Website - Project Documentation

## Project Overview

This is a single-page personal portfolio website for Clementine Pouille, built as a standalone HTML file with embedded CSS and JavaScript. The site showcases professional experience, education, skills, and provides contact information for summer 2026 opportunities.

## Technology Stack

- **Pure HTML5** - No frameworks or build tools
- **Embedded CSS3** - All styles inline in `<style>` tag
- **Vanilla JavaScript** - Embedded in `<script>` tag
- **Google Fonts** - DM Sans (body) and Playfair Display (headings)

## File Structure

```
my_portfolio/
├── index.html                      # Main website (single file)
├── clem.jpg                        # Headshot photo
├── Clementine_Pouille_HEC_CV.docx  # Downloadable resume
└── claude.md                       # This documentation file
```

## Design System

### Color Palette

| Token | Hex Value | Usage |
|-------|-----------|-------|
| Surface Warm | `#F2EFEB` | Light backgrounds (hero, navbar) |
| Surface Dark | `#1A1A1A` | Dark backgrounds (most sections) |
| Dark Foreground | `#E5E0D9` | Primary text on dark backgrounds |
| Light Foreground | `#2B2926` | Primary text on light backgrounds |
| Muted Light | `#827D73` | Secondary text on light backgrounds |
| Sage Green | `#6B8F71` | Primary accent (buttons, progress bars) |
| Sage Hover | `#5B7D60` | Hover state for sage elements |
| Terracotta | `#C4704B` | Secondary accent (icons, numbers) |
| Terracotta Hover | `#B35F3B` | Hover state for terracotta elements |
| Light Border | `#E0DCD7` | Borders on light backgrounds |
| Dark Border | `rgba(255,255,255,0.1)` | Borders on dark backgrounds |

### Typography

**Fonts:**
- **Headings:** Playfair Display (serif) - elegant, professional
- **Body:** DM Sans (sans-serif) - clean, readable

**Scale:**
- h1 (Hero): 72px desktop / 48px mobile
- h2 (Sections): 48px desktop / 36px mobile
- h3 (Cards): 24px desktop / 20px mobile
- Body: 16px
- Small: 14px
- Extra Small: 12px

**Line Heights:**
- Headings: 1.1-1.3 (tight)
- Body: 1.6 (relaxed)

### Spacing

- Container max-width: 1152px
- Horizontal padding: 24px
- Section padding: 96px vertical (128px on large screens)
- Border radius: 8px (cards), 12px (rounded-xl), 9999px (pills)

## Page Sections

### 1. Navbar (Fixed)
- **Features:** Fixed positioning, backdrop blur, smooth scroll links
- **Mobile:** Hamburger menu with slide-down drawer
- **Desktop:** Horizontal navigation links
- **Links:** Journey, Experience, Education, Skills, Contact

### 2. Hero Section
- **Background:** Surface warm
- **Layout:** Two-column (text + image), stacks on mobile
- **Elements:**
  - Pulsing availability badge
  - Name heading with line break
  - Professional tagline
  - CTA button (scrolls to contact)
  - Circular headshot (320px desktop / 256px mobile)

### 3. Journey Section
- **Background:** Gradient from light to dark
- **Layout:** 3-column grid (1 column on mobile)
- **Cards:**
  1. Consulting (light card)
  2. Product (dark card)
  3. MBA (dark card)
- **Elements:** Number, icon, title, description

### 4. Experience Section
- **Background:** Surface dark
- **Layout:** Vertical timeline with left border
- **Roles:**
  1. Product Analyst (Jan 2023 – Jul 2025)
  2. Implementation Consultant (Feb 2021 – Jan 2023)
  3. Implementation Associate (Feb 2018 – Feb 2021)
- **Elements:** Timeline dots, title, date, team, bullets, client pills

### 5. Education Section
- **Background:** Surface dark
- **Layout:** 2-column grid (1 column on mobile)
- **Cards:**
  1. HEC Paris MBA with FORTE scholarship badge
  2. McGill University BA with Sciences Po study abroad

### 6. Skills Section
- **Background:** Surface dark
- **Layout:** 3-column grid (1 column on mobile)
- **Columns:**
  1. **Languages:** Animated progress bars (English 100%, French 85%, Spanish 70%)
  2. **Tech:** Pill tags (HTML/CSS, Python, AutoHotkey, Avature, Microsoft 365, Data Analysis)
  3. **Fun Facts:** Icon + text list (photography, sports, Formula 1)

### 7. Contact Section
- **Background:** Surface dark
- **Layout:** Centered, max-width 768px
- **Elements:**
  - Heading and intro text
  - Three action buttons: Email, LinkedIn, Download CV
  - Contact form (name, email, message)
  - Submit button (triggers mailto)
  - Copyright footer

## Interactive Features

### Animations

1. **Fade-in on scroll:**
   - Uses IntersectionObserver API
   - Triggers when element enters viewport
   - 0.7s ease-out transition
   - One-time animation (doesn't reset on scroll up)

2. **Pulsing dot:**
   - CSS keyframe animation
   - 2s infinite loop
   - Opacity fade (100% → 50% → 100%)

3. **Progress bars:**
   - Animate on scroll into view
   - 0.7s width transition
   - Only animates once per page load

4. **Hover effects:**
   - All buttons and links: 0.2s color/background transitions
   - Client pills: border and text change to terracotta
   - Nav links: muted to dark color
   - CTA buttons: sage to sage-hover

### JavaScript Functionality

1. **Hamburger menu toggle:**
   - Opens/closes mobile navigation
   - Animates icon to X when open
   - Auto-closes when link clicked

2. **Smooth scroll:**
   - CSS `scroll-behavior: smooth`
   - All nav links use `#id` anchors

3. **Form submission:**
   - Prevents default form action
   - Constructs mailto link with form data
   - Opens email client with pre-filled content

4. **Scroll animations:**
   - IntersectionObserver for fade-ins
   - Separate observer for progress bars
   - Threshold: 0.1 (10% visible)

## Responsive Design

### Breakpoint: 768px

**Mobile (<768px):**
- Single column layouts
- Hamburger menu
- Smaller typography (48px → 36px for h2)
- Smaller headshot (256px)
- Hero image below text

**Desktop (≥768px):**
- Multi-column grids (2-3 columns)
- Horizontal navigation
- Larger typography
- Larger headshot (320px)
- Hero side-by-side layout
- Timeline title + date on same row

## Contact Information

- **Email:** clementine.pouille@hec.edu
- **LinkedIn:** linkedin.com/in/clementinepouille
- **CV:** Downloadable .docx file

## Browser Compatibility

- **Modern browsers:** Chrome, Firefox, Safari, Edge (latest versions)
- **Features used:**
  - CSS Grid
  - Flexbox
  - CSS Custom Properties (variables)
  - IntersectionObserver API
  - backdrop-filter (with fallback opacity)

## Customization Guide

### Changing Colors

Update CSS custom properties in the `:root` selector:
```css
:root {
  --sage-green: #6B8F71;    /* Change primary accent */
  --terracotta: #C4704B;     /* Change secondary accent */
  --surface-dark: #1A1A1A;   /* Change dark background */
}
```

### Updating Content

All content is in the HTML `<body>` section. Search for:
- **Experience:** Look for `<section class="experience">`
- **Education:** Look for `<section class="education">`
- **Skills:** Look for `<section class="skills">`
- **Contact email:** Search for `clementine.pouille@hec.edu`

### Adding Sections

1. Add new `<section>` with unique `id` attribute
2. Add corresponding navigation link in navbar
3. Apply `fade-in-section` class for scroll animation
4. Use existing section structure as template

### Updating Images

Replace files in the directory:
- `clem.jpg` - Headshot (recommended: 640x640px, circular crop)
- `Clementine_Pouille_HEC_CV.docx` - Resume file

## Performance Optimizations

1. **Single file:** No HTTP requests for CSS/JS
2. **Font preconnect:** Faster Google Fonts loading
3. **Image optimization:** Single headshot image only
4. **Minimal JavaScript:** Only essential interactions
5. **CSS transitions:** Hardware-accelerated when possible
6. **IntersectionObserver:** Efficient scroll detection

## Accessibility Features

- Semantic HTML5 elements (`<nav>`, `<section>`, `<article>`)
- Alt text on images
- Proper heading hierarchy (h1 → h2 → h3)
- Keyboard navigation support
- Focus states on interactive elements
- Sufficient color contrast (WCAG AA compliant)

## SEO Considerations

- Descriptive `<title>` tag
- Semantic HTML structure
- Mobile-responsive design
- Fast loading (no external dependencies except fonts)
- Meaningful heading structure

## Deployment Options

### Option 1: Static Hosting
Upload to any static hosting service:
- **GitHub Pages:** Free, custom domain support
- **Netlify:** Free tier, drag-and-drop deployment
- **Vercel:** Free tier, automatic deployments
- **AWS S3:** Static website hosting

### Option 2: Traditional Hosting
Upload via FTP to any web hosting provider:
1. Upload `index.html`, `clem.jpg`, and `Clementine_Pouille_HEC_CV.docx`
2. Point domain to hosting directory
3. No server-side configuration needed

### Deployment Steps

1. Ensure all three files are in the same directory
2. Upload to hosting service
3. Verify images and CV download work correctly
4. Test responsive design on multiple devices
5. Update contact email if needed

## Maintenance

### Regular Updates

- Update availability status badge as needed
- Add new experience/education entries chronologically
- Refresh CV file when updated
- Update copyright year in footer
- Add new skills/technologies as learned

### Content Updates

All content is in a single HTML file, making updates straightforward:
1. Open `index.html` in text editor
2. Locate section to update
3. Modify HTML content
4. Save and refresh browser to preview
5. Upload updated file to hosting

## Future Enhancement Ideas

- Add a Projects/Portfolio section
- Include blog post links
- Add testimonials/recommendations
- Implement dark/light mode toggle
- Add more interactive animations
- Include downloadable PDF resume version
- Add Google Analytics tracking
- Implement newsletter signup
- Add case studies for key projects

## Credits

- **Design:** Custom design system
- **Typography:** Google Fonts (DM Sans, Playfair Display)
- **Icons:** Inline SVG (Heroicons style)
- **Development:** Pure HTML/CSS/JavaScript
- **Built with:** Claude Code by Anthropic

## Version History

- **v1.0** (March 2025) - Initial portfolio launch
  - Single-page design
  - Responsive layout
  - Contact form
  - CV download functionality
  - Scroll animations

---

**Last Updated:** March 11, 2026
**Maintained by:** Clementine Pouille
