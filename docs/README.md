# Recnos TravelGroup Platform Wireframes

Complete set of 8 modern HTML wireframes for the travel group collection platform based on the flow.md specifications.

## Design System

### Color Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| **Deep Navy Blue** | `#002147` | Headings, primary text, navigation background |
| **Bright Royal Blue** | `#1E88E5` | Call-to-action buttons, links, active states |
| **Coral Red** | `#FF6B35` | Urgency alerts, warnings, important notifications |
| **Subtle Saffron** | `#FF9933` | Accents, badges, featured items |
| **Clean White** | `#FFFFFF` | Backgrounds, cards |
| **Light Gray** | `#F8F9FA` | Section backgrounds |

### Typography

- **Font Family**: Inter (Google Fonts)
- **Heading Weights**: 700-800 (Bold/Extra Bold)
- **Body Weights**: 400-600 (Regular/Semibold)
- **Font Sizes**:
  - Hero Title: 48-56px
  - Section Title: 28-36px
  - Card Title: 18-24px
  - Body Text: 14-16px
  - Small Text: 12-13px

### UI Components

- **Border Radius**: 8px (buttons), 12px (cards), 16px (sections), 24px (modals)
- **Shadows**:
  - Subtle: `0 2px 8px rgba(0, 0, 0, 0.04)`
  - Medium: `0 2px 12px rgba(0, 0, 0, 0.08)`
  - Elevated: `0 8px 24px rgba(0, 0, 0, 0.12)`
- **Spacing**: 4px base unit (8px, 16px, 24px, 32px, 40px)

## Wireframe Files

### 1. Homepage (01-homepage.html)
**Purpose**: Main landing page with trip discovery

**Features**:
- Hero section with search bar
- Featured trips carousel
- Filter system
- Trip cards with pricing and availability
- Category-based filtering
- Responsive grid layout

**Key Components**:
- Navigation header
- Search functionality
- Trip cards with:
  - High-quality images
  - Price display
  - Availability status
  - Quick actions (save, share)
  - Urgency indicators ("Only X spots left")

---

### 2. Trip Details (02-trip-details.html)
**Purpose**: Comprehensive trip information page

**Features**:
- Photo gallery (5+ images)
- Detailed trip description
- Day-by-day itinerary
- Services included/excluded
- Organizer information
- Reviews and ratings
- Sticky booking card

**Key Components**:
- Image gallery with lightbox
- Tabbed navigation (Overview, Itinerary, Inclusions, Reviews)
- Review summary with star ratings
- Booking widget with:
  - Price breakdown
  - Date selection
  - Guest counter
  - Urgency messaging
  - Feature highlights

---

### 3. Booking Flow (03-booking-flow.html)
**Purpose**: Multi-step booking process

**Features**:
- Progress indicator (4 steps)
- Traveler information form
- Multiple traveler support
- Pickup location selection
- Package options (with/without transport)
- Special requests field
- Booking summary sidebar

**Key Components**:
- Stepper progress bar
- Form validation
- File upload for ID proof
- Radio button selection for options
- Sticky price summary
- Promo code application

---

### 4. User Registration (04-user-registration.html)
**Purpose**: User sign-up page

**Features**:
- Split-screen design (benefits + form)
- Social login options (Google, Facebook)
- Password strength indicator
- Terms acceptance
- Marketing opt-in
- Call-to-action for organizers

**Key Components**:
- Feature highlights panel
- Social authentication buttons
- Password visibility toggle
- Real-time password strength meter
- Checkbox validation
- Gradient background

---

### 5. Organizer Dashboard (05-organizer-dashboard.html)
**Purpose**: Trip organizer management interface

**Features**:
- Statistics overview (trips, bookings, revenue, rating)
- Upcoming trips table
- Recent bookings list
- Revenue analytics
- Quick actions

**Key Components**:
- Sidebar navigation
- Stat cards with trend indicators
- Data table with actions
- Booking cards
- Chart placeholders
- Action buttons (view, edit, delete)

---

### 6. Admin Dashboard (06-admin-dashboard.html)
**Purpose**: Platform administration and moderation

**Features**:
- System-wide statistics
- Pending approvals queue
- User management
- Activity feed
- Quick actions
- Alert banners

**Key Components**:
- Advanced sidebar with notification badges
- Top search bar
- Multi-stat overview (6+ metrics)
- Moderation queue with approve/reject
- Activity timeline
- User list with status indicators

---

### 7. My Bookings (07-my-bookings.html)
**Purpose**: User's trip management page

**Features**:
- Tab-based filtering (Upcoming, Completed, Cancelled, Saved)
- Detailed booking cards
- Payment status tracking
- Countdown timers for upcoming trips
- Trip actions (view itinerary, join WhatsApp, contact organizer)
- Review prompts for completed trips

**Key Components**:
- Hero section with page title
- Tab navigation
- Horizontal booking cards with:
  - Trip image
  - Booking details
  - Traveler information
  - Payment status
  - Action buttons
  - Countdown timer
- Empty state design

---

### 8. Create Trip (08-create-trip.html)
**Purpose**: Multi-step trip creation workflow for organizers

**Features**:
- 7-step progress indicator
- Photo upload with drag & drop (up to 15 images)
- Comprehensive trip information form
- Interactive itinerary builder (day-by-day)
- Service inclusions checklist
- Multiple pickup locations
- Route map preview
- Live trip preview sidebar
- Auto-save draft functionality
- Photography tips and best practices

**Key Components**:
- Progress stepper (7 steps):
  1. Basic Information (name, destination, type, description)
  2. Photos Upload (with reordering and cover selection)
  3. Pricing & Dates (with/without transport options)
  4. Itinerary Builder (day-by-day activities)
  5. Services & Inclusions (checkboxes with details)
  6. Route & Pickup Locations (map integration)
  7. Review & Submit
- Sticky preview card showing completion status
- Form validation and hints
- Photo grid with cover badge
- Dynamic day/activity addition
- Pro tips sidebar
- Save as draft option

---

## Responsive Design

All wireframes are responsive with breakpoints at:
- **Desktop**: 1400px+ (optimal viewing)
- **Tablet**: 768px - 1024px (adjusted layouts)
- **Mobile**: < 768px (stacked layouts, simplified navigation)

### Mobile Optimizations:
- Collapsible navigation menus
- Stacked card layouts
- Touch-friendly button sizes (minimum 44px)
- Simplified tables to cards
- Bottom navigation for key actions

## Interactive Elements

### Hover States:
- Cards: Elevate with increased shadow
- Buttons: Slight upward translation + shadow
- Links: Color change to primary blue
- Images: Subtle zoom effect

### Active States:
- Tabs: Background color change + shadow
- Filters: Border color change
- Form inputs: Border color + shadow ring

### Animations:
- Smooth transitions (0.3s)
- Pulse animation for urgency badges
- Fade-in for modals
- Slide-in for sidebars

## Accessibility Features

- **Color Contrast**: All text meets WCAG AA standards
- **Font Sizes**: Minimum 14px for body text
- **Interactive Elements**: Minimum 44x44px touch targets
- **Keyboard Navigation**: Proper tab order
- **ARIA Labels**: Semantic HTML structure
- **Focus Indicators**: Visible focus rings

## Usage Patterns

### Card Patterns:
1. **Trip Card**: Image + title + metadata + price + CTA
2. **Stat Card**: Icon + value + label + trend
3. **Booking Card**: Horizontal layout with image, details, actions
4. **Moderation Card**: Content + metadata + action buttons

### Button Hierarchy:
1. **Primary**: Main actions (Book Now, Submit, Create)
2. **Outline**: Secondary actions (View, Edit, Cancel)
3. **Danger**: Destructive actions (Delete, Cancel Booking)
4. **Icon**: Compact actions (Edit, Delete, More)

### Form Patterns:
1. **Single Column**: Simple forms, mobile-first
2. **Two Column**: Desktop forms for efficiency
3. **Stepped**: Multi-page flows (booking, registration)
4. **Inline**: Quick edits, filters

## Implementation Notes

### CSS Framework Compatibility:
- Can be integrated with Tailwind CSS
- Compatible with Bootstrap grid system
- Uses CSS Grid and Flexbox
- Custom properties for theming

### JavaScript Requirements:
- No dependencies for static wireframes
- Recommended libraries for production:
  - Form validation: Formik / React Hook Form
  - Date picker: react-datepicker
  - Image gallery: react-image-lightbox
  - Charts: Chart.js / Recharts

### Performance Considerations:
- Lazy load images below the fold
- Optimize images (WebP format)
- Minimize CSS (critical path)
- Defer non-critical JavaScript
- Use CDN for fonts and assets

## Design Patterns by Use Case

### User Journey (UC-U-001 to UC-U-029):
- **Registration**: `04-user-registration.html`
- **Browse Trips**: `01-homepage.html`
- **Trip Details**: `02-trip-details.html`
- **Booking**: `03-booking-flow.html`
- **My Trips**: `07-my-bookings.html`

### Organizer Journey (UC-G-001 to UC-G-031):
- **Dashboard**: `05-organizer-dashboard.html`
- **Create Trip**: `08-create-trip.html` (UC-G-004 to UC-G-010)
- **Upload Photos**: `08-create-trip.html` (UC-G-005)
- **Define Itinerary**: `08-create-trip.html` (UC-G-007)
- **Set Pricing**: `08-create-trip.html` (UC-G-004)
- **Manage Bookings**: Table patterns from organizer dashboard

### Admin Journey (UC-A-001 to UC-A-025):
- **Admin Panel**: `06-admin-dashboard.html`
- **Moderation**: Queue patterns in admin dashboard
- **Trip Approval**: `06-admin-dashboard.html` (UC-A-004 to UC-A-007)
- **Analytics**: Stat cards and charts

## Browser Support

- **Chrome/Edge**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Mobile Safari**: 14+
- **Samsung Internet**: 14+

## Future Enhancements

1. **Dark Mode**: Add dark theme variant
2. **Animations**: Add micro-interactions
3. **Accessibility**: ARIA labels and screen reader support
4. **Internationalization**: RTL support, multi-language
5. **Progressive Web App**: Offline support, install prompts
6. **Advanced Filters**: Faceted search, map view
7. **Social Features**: Share trip on social media, invite friends
8. **Real-time Updates**: Live availability, booking notifications

## Credits

- **Design System**: Based on Airbnb, Booking.com patterns
- **Icons**: Unicode emojis (production should use icon library)
- **Images**: Unsplash (placeholder images)
- **Fonts**: Google Fonts - Inter

---

**Created**: December 2024
**Version**: 1.0
**License**: MIT
**Contact**: For questions or feedback, please refer to the main project documentation.
