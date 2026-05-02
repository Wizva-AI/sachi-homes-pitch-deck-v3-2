# Slides 10-11 CSS Normalization Summary

## Slide 10: Market Size

### Changes Applied:

1. **Header Section**
   - Removed inline flex/gap/alignment styles
   - Removed position hack (`top: -15px`)
   - Applied: `section-header`, `eyebrow`, `section-title section-title--md`, `body-md`

2. **Main Grid**
   - Replaced inline grid styles
   - Applied: `grid-2-col--sidebar`

3. **Beachhead Card**
   - Replaced inline background/border/padding styles
   - Applied: `card--accent-light`
   - Card title uses: `eyebrow eyebrow--sm`
   - Body text uses: `body-xs`

4. **TAM/SAM/SOM Stats**
   - Large dollar amounts now use: `stat-md`
   - Maintains visual hierarchy with graduated background opacity

## Slide 11: Go-to-Market

### Changes Applied:

1. **Header Section**
   - Applied: `section-header`, `eyebrow`, `section-title`, `body-md`
   - Custom font-size override kept for title

2. **Horizontal Funnel**
   - Container uses: `funnel-row`
   - Each stage uses: `funnel-stage`
   - Funnel boxes use: `funnel-box`
   - Final "Booking" stage uses: `funnel-box funnel-box--filled`
   - Arrows use: `funnel-arrow`

3. **Why This Wins Cards**
   - Grid container uses: `grid-3-col`
   - Individual cards use: `card`
   - Card labels use: `card-label card-label--accent`
   - Card body text uses: `body-sm`

4. **Bottom Tagline**
   - Applied: `tagline`

## CSS Classes Used:

### Layout
- `section-header` - Centered header with proper spacing
- `grid-2-col--sidebar` - Two-column grid with sidebar (290px + 1fr)
- `grid-3-col` - Three-column equal grid
- `funnel-row` - Horizontal funnel container
- `funnel-stage` - Individual funnel stage wrapper

### Cards
- `card` - Base card style
- `card--accent-light` - Light accent background card
- `funnel-box` - Funnel stage box
- `funnel-box--filled` - Filled funnel box (final stage)

### Typography
- `eyebrow` - Uppercase mono label
- `eyebrow--sm` - Smaller eyebrow
- `section-title` - Main slide title
- `section-title--md` - Medium-sized title
- `stat-md` - Medium stat number (26px)
- `body-md` - Medium body text (15px)
- `body-sm` - Small body text (14px)
- `body-xs` - Extra small body text (13px)
- `card-label` - Card label text
- `card-label--accent` - Accent-colored label
- `tagline` - Tagline text (22px)
- `funnel-arrow` - Funnel arrow styling

## Files Modified:
- `/Users/sreejithk/Desktop/Pitch Deck/propsense-pitch-deck-v8.html`

## Backup Created:
- `/Users/sreejithk/Desktop/Pitch Deck/propsense-pitch-deck-v8-backup.html`

## Result:
- Inline styles reduced significantly on Slides 10-11
- Consistent use of reusable CSS classes
- Maintained all visual design and positioning
- Position hacks removed where CSS classes provide proper spacing
