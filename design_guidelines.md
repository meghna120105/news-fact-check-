# Design Guidelines: News Fact-Check Browser Extension

## Design Approach

**Selected Approach**: Design System - Material Design Principles  
**Justification**: As a utility-focused browser extension requiring immediate clarity, trust, and efficient information display, Material Design's emphasis on visual feedback, elevation, and clear hierarchy serves the fact-checking use case perfectly. Drawing inspiration from productive browser extensions like Grammarly and Pocket while maintaining professional credibility.

**Core Principles**:
- Instant visual clarity for verification results
- Trust through professional, clean aesthetics
- Efficient information density within compact popup space
- Clear visual feedback for different credibility states

---

## Typography

**Font Family**: Inter (Google Fonts) - excellent readability at small sizes, professional appearance  
**Fallback**: system-ui, -apple-system, sans-serif

**Hierarchy**:
- **Extension Title/Header**: 16px, semibold (600)
- **Credibility Result**: 24px, bold (700) - needs to be immediately visible
- **Confidence Score**: 14px, medium (500)
- **Body Text/Findings**: 13px, regular (400)
- **Supporting Details**: 12px, regular (400)
- **Metadata/Timestamps**: 11px, regular (400)

**Line Heights**: 1.5 for body text, 1.2 for headings

---

## Layout System

**Extension Dimensions**: 420px width × dynamic height (max 600px)  
**Spacing Primitives**: Tailwind units of 2, 3, 4, 6, 8  
- Micro spacing: p-2, gap-2 (8px)
- Standard spacing: p-4, gap-4 (16px)
- Section breaks: p-6, gap-6 (24px)
- Major sections: p-8 (32px)

**Container Structure**:
- Popup padding: p-4 on all sides
- Content sections: mb-4 between major blocks
- Compact spacing for dense information: gap-3

---

## Component Library

### A. Extension Popup Structure

**Header Section**:
- Extension logo/icon (24×24px) + title aligned left
- Settings gear icon (20×20px) aligned right
- Bottom border separator (1px subtle divider)
- Padding: p-4

**URL Input Section**:
- Full-width input field with paste icon
- Rounded corners (rounded-lg)
- Clear button on right side when URL present
- "Analyze" primary button below input
- Quick action: "Check Current Tab" secondary button
- Spacing: p-4, gap-3

**Results Display Section**:
- **Credibility Badge**: Large circular or pill-shaped indicator
  - "REAL NEWS" (green semantic treatment)
  - "FAKE NEWS" (red semantic treatment)  
  - "UNCERTAIN" (yellow/orange semantic treatment)
- Confidence percentage displayed prominently
- Icon representation (checkmark, warning, question)
- Padding: p-6 for emphasis

**Findings Panel**:
- Expandable/collapsible sections
- Key points as bullet list with icons
- Source citations as links
- "Read More" expansion for detailed reasoning
- Spacing: p-4, gap-2 between items

**Footer Section**:
- Powered by Perplexity badge
- "Report Issue" link
- Analysis timestamp
- Padding: p-3, text-xs

### B. Interactive States

**Loading State**:
- Skeleton loaders for content areas
- Spinning indicator with "Analyzing article..." text
- Disabled input field during analysis

**Empty State**:
- Centered illustration placeholder
- "Paste a news URL to begin" instruction
- Example URL format shown

**Error State**:
- Warning icon with error message
- "Try Again" action button
- Helpful error context (e.g., "URL not accessible")

### C. Navigation Elements

**Tabs (if multi-view)**:
- "Analyze" | "History" | "Settings" tabs
- Active tab indicator (underline or filled)
- Icon + label for clarity

**History View** (if included):
- List of previously checked URLs
- Credibility badge mini-version
- Timestamp
- Click to re-view results
- Clear history button

### D. Form Elements

**Input Fields**:
- Clear label above field
- Placeholder text: "https://example.com/news-article"
- Focus state with subtle border highlight
- Paste icon positioned inside right of input
- Error state with red accent and helper text below

**Buttons**:
- **Primary Action** (Analyze): Full-width or prominent placement, rounded-lg, semibold text
- **Secondary Actions**: Outlined style or ghost style
- **Icon Buttons**: 32×32px touch target minimum
- No custom hover states needed (rely on browser defaults)

### E. Data Display Components

**Credibility Score Meter**:
- Progress bar or radial gauge visualization
- Percentage number large and centered
- Scale indicators (0-100%)

**Key Findings Cards**:
- Compact card design with left border accent
- Icon representing finding type (fact, claim, source)
- Concise text (2-3 lines max)
- Spacing: p-3, gap-2

**Source Citations**:
- Small link cards with favicon
- Source domain name visible
- External link icon
- Truncated URLs with ellipsis

**Confidence Indicators**:
- Badge design with percentage
- Visual icon system (stars, shields, checkmarks)
- Tooltips on hover explaining confidence levels

---

## Icons

**Library**: Heroicons (via CDN)  
**Usage**:
- Navigation: 20×20px
- In-content icons: 16×16px
- Large feature icons: 24×24px
- Credibility result icon: 32×32px

**Key Icons Needed**:
- Check circle (verified)
- Exclamation triangle (warning)
- Question mark circle (uncertain)
- External link (sources)
- Clock (timestamp)
- Cog (settings)
- Clipboard (paste)
- X mark (close/clear)

---

## Visual Treatment

**Elevation/Shadows**:
- Popup container: subtle shadow for depth
- Cards: minimal shadow (shadow-sm)
- Buttons: no shadow unless elevated state
- Results badge: moderate shadow (shadow-md) for emphasis

**Borders**:
- Input fields: 1px solid border
- Card separators: 1px dividers
- Section breaks: subtle gray divider lines

**Rounded Corners**:
- Buttons: rounded-lg (8px)
- Cards: rounded-md (6px)
- Input fields: rounded-md
- Badges: rounded-full for pills

**Semantic Indicators**:
- Verified/Real: Green accents, checkmark icon
- Fake/False: Red accents, warning icon
- Uncertain: Amber/Orange accents, question icon
- Neutral elements: Gray scale

---

## Accessibility

- Minimum 4.5:1 contrast ratio for all text
- Focus indicators on all interactive elements
- Keyboard navigation support throughout
- ARIA labels for icon-only buttons
- Clear error messaging with recovery paths
- Screen reader friendly semantic HTML structure

---

## Images

**No Hero Images Required**: As a browser extension popup, the interface prioritizes information density over decorative imagery.

**Icon/Logo Assets**:
- Extension icon: 128×128px for store, 48×48px for toolbar
- In-popup logo: 24×24px
- Use simple, recognizable shield or checkmark symbol representing verification/trust

---

## Animation Guidelines

**Minimal Animations**:
- Smooth transitions for state changes (200ms ease)
- Loading spinner for analysis in progress
- Subtle fade-in for results appearance
- Expand/collapse for detailed findings (300ms ease)
- No decorative animations to maintain utility focus