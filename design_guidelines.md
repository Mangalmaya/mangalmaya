# Design Guidelines: Shree Mangalmaya Saving and Credit Cooperative Website

## Design Approach

**Selected Approach:** Reference-Based (Financial Institution Pattern)  
**Primary References:** NCBL Cooperative Bank, traditional banking institutions  
**Rationale:** Cooperative banking requires established trust patterns and professional credibility. Drawing from proven financial institution designs ensures user confidence while maintaining modern web standards.

**Core Principles:**
- Trust and Credibility: Professional, stable visual language
- Information Accessibility: Clear hierarchy for services and notices
- Bilingual Support: Seamless Nepali/English language switching
- Service-Oriented: Banking products take visual priority

## Color Palette

**Primary Colors (Professional Blue Scheme):**
- Primary Blue: 210 85% 45% (Trust, stability, financial security)
- Deep Navy: 215 40% 25% (Headers, important text, authority)
- Light Blue: 210 100% 95% (Backgrounds, subtle highlights)

**Accent Colors:**
- Cooperative Green: 145 60% 42% (Success states, CTAs, growth indicators)
- Alert Red: 0 75% 50% (Important notices, alerts - use sparingly)
- Warm Gold: 45 90% 60% (Achievements, awards, highlights)

**Neutral Palette:**
- Dark: 220 15% 20% (Body text, primary content)
- Medium Gray: 220 10% 60% (Secondary text, borders)
- Light Gray: 220 10% 95% (Backgrounds, cards)
- White: Pure white for clean surfaces

**Dark Mode:** Light backgrounds with dark text for readability; avoid pure dark mode for financial content (maintains professionalism)

## Typography

**Font Families:**
- Primary: 'Inter' - Clean, modern, excellent for financial data and bilingual support
- Nepali/Devanagari: 'Noto Sans Devanagari' - Optimal for Nepali language content
- Accent: 'Poppins' - Headers and emphasis elements

**Hierarchy:**
- Hero Headings: text-4xl md:text-5xl lg:text-6xl font-bold
- Section Headings: text-2xl md:text-3xl lg:text-4xl font-semibold
- Subsection Headings: text-xl md:text-2xl font-medium
- Body Text: text-base leading-relaxed
- Small Text/Meta: text-sm
- Financial Numbers: text-lg md:text-xl font-semibold tabular-nums

## Layout System

**Spacing Primitives:** Use Tailwind units of 4, 6, 8, 12, 16, 20, 24 (focus on 4, 8, 16, 24 for consistency)

**Grid Structure:**
- Container: max-w-7xl mx-auto px-4 md:px-6 lg:px-8
- Section Padding: py-12 md:py-16 lg:py-20
- Card Spacing: gap-6 md:gap-8
- Component Margins: mb-8 md:mb-12

**Responsive Breakpoints:**
- Mobile: base (full-width stacking)
- Tablet: md: (2-column grids for services/features)
- Desktop: lg: (3-4 column layouts, expanded navigation)

## Component Library

**Navigation:**
- Top bar with language toggle (EN/नेपाली), quick links (Interest Rate, Branches)
- Main navigation with dropdown menus for Services, About, Resources
- Sticky header with cooperative logo, transparent to solid on scroll
- Mobile: Hamburger menu with full-screen overlay

**Hero Section:**
- Full-width image slider (3-5 rotating banners)
- Overlay text with cooperative tagline and key statistics
- Primary CTA buttons: "Become a Member" and "Our Services"
- Trust indicators below: "Established 2065 B.S." | "1436+ Members" | "Trusted Since 17 Years"

**Service Cards:**
- Icon-based grid (2-col mobile, 3-col tablet, 6-col desktop)
- Services: Deposit, Loan, Remittance, Insurance, Training, Member Benefits
- Hover effect: subtle lift with shadow increase
- Icon colors match service type (blue for deposit, green for loan, gold for benefits)

**Statistics Dashboard:**
- Prominent number display with animated counters
- Key metrics: Total Members, Female Members, Total Deposits, Loan Portfolio
- Background: Light blue gradient with decorative patterns
- Grid layout: 2x2 mobile, 4-col desktop

**Notice Board:**
- Tabbed interface: Notices | News | Events
- Card-based list with date, title, download icon
- Color-coded by type (red border for urgent, blue for general)
- "View All" link to dedicated pages

**Leadership Section:**
- Card layout with professional photos
- Info: Name, Position (Nepali/English), Contact Email
- Grid: 1-col mobile, 2-col tablet, 3-col desktop
- Subtle hover effect revealing additional info

**Footer:**
- Multi-column layout (4-col desktop, stack mobile)
- Columns: About Us, Quick Links, Services, Contact Info
- Social media icons (Facebook, LinkedIn)
- Newsletter signup form
- Copyright and regulatory information
- Partner/Affiliation logos carousel

**Forms:**
- Clean input fields with floating labels
- Primary buttons: bg-blue-600 hover:bg-blue-700
- Success states: green checkmark, error states: red border
- Responsive: full-width mobile, max-w-md desktop

**Data Tables:**
- Striped rows for financial reports
- Sticky header on scroll
- Responsive: horizontal scroll mobile, full table desktop
- Export buttons: PDF, Excel icons

## Images

**Hero Slider Images (3-5 images):**
1. Modern cooperative office building exterior - professional, welcoming atmosphere
2. Members at AGM meeting - community gathering, engagement
3. Staff serving customers at counter - service quality, personal touch
4. Digital banking/mobile app interface - modern technology
5. Community development project - social impact

**Service Section Icons:**
- Use consistent icon library (Heroicons or custom cooperative-themed icons)
- Colored backgrounds matching service category

**Leadership Photos:**
- Professional headshots with neutral background
- Consistent size and framing (square format preferred)

**About Section:**
- Historical photo of cooperative establishment (if available)
- Timeline visualization with milestone images
- Team group photo

**Background Patterns:**
- Subtle geometric patterns in light blue for section dividers
- Wave patterns in footer for visual interest
- Avoid overly decorative elements that reduce credibility

## Special Considerations

**Bilingual Implementation:**
- Language toggle prominent in header (flag icons or EN/ने labels)
- All content in both Nepali and English
- RTL considerations for Devanagari script
- Consistent spacing for both languages

**Financial Trust Elements:**
- Display regulatory certifications/licenses
- Security badges (SSL, data protection)
- Audit report accessibility
- Member testimonials with real photos

**Accessibility:**
- High contrast ratios for text (WCAG AA minimum)
- Focus states for keyboard navigation
- Screen reader friendly table structures
- Clear error messaging in forms

**Performance:**
- Lazy loading for images below fold
- Optimized hero slider (compress images)
- Minimal animations (subtle fades only)
- Fast-loading financial calculators

This design creates a trustworthy, professional cooperative banking website that balances modern web design with the conservative expectations of financial institutions, ensuring member confidence and regulatory compliance.