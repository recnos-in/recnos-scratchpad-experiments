# Complete Use Cases: Travel Group Collection Platform

## **USER JOURNEY USE CASES**

### **1. USER REGISTRATION & ONBOARDING**

#### UC-U-001: New User Registration
**Actor:** Guest User  
**Precondition:** User is on the platform  
**Flow:**
1. User clicks "Sign Up"
2. User enters email, password, phone number, full name
3. System sends OTP to phone
4. User verifies phone with OTP
5. System sends email verification link
6. User clicks email verification link
7. System creates user account
8. User is redirected to profile completion page

**Postcondition:** User account created and verified  
**Alternative Flow:**
- A1: User signs up with Google/Facebook OAuth
- A2: Email already exists → Show login option
- A3: OTP verification fails → Resend OTP option

---

#### UC-U-002: Complete User Profile
**Actor:** New User  
**Precondition:** User registered but profile incomplete  
**Flow:**
1. System shows profile completion form
2. User uploads profile photo
3. User enters date of birth, gender
4. User enters address details (city, state, country)
5. User adds emergency contact details
6. User selects travel interests (adventure, beach, cultural, etc.)
7. User sets budget preferences (₹5k-10k, ₹10k-20k, etc.)
8. User saves profile
9. System shows personalized trip recommendations

**Postcondition:** Profile completed, personalization enabled

---

#### UC-U-003: Set Travel Preferences
**Actor:** Registered User  
**Precondition:** User logged in  
**Flow:**
1. User goes to Settings → Preferences
2. User selects preferred destinations (mountains, beaches, cities)
3. User selects travel style (solo-friendly, family, adventure, luxury)
4. User sets preferred trip duration (weekend, week, 2 weeks+)
5. User sets dietary preferences
6. User sets accessibility requirements (if any)
7. User saves preferences
8. System updates recommendation algorithm

**Postcondition:** Preferences saved, recommendations personalized

---

### **2. TRIP DISCOVERY & BROWSING**

#### UC-U-004: Browse Available Trips
**Actor:** User  
**Precondition:** User on platform  
**Flow:**
1. User lands on homepage
2. System shows featured trips based on location/preferences
3. User scrolls through trip cards showing:
    - Cover image
    - Trip name & destination
    - Price range
    - Dates
    - Available spots
    - Rating
4. User can sort by (price, date, popularity, rating)
5. User can filter by:
    - Destination
    - Date range
    - Price range
    - Trip duration
    - Group size
    - Activities/services included

**Postcondition:** User sees relevant trips

---

#### UC-U-005: Search Trips with Filters
**Actor:** User  
**Precondition:** User on platform  
**Flow:**
1. User enters destination in search bar
2. User selects date range (flexible/exact)
3. User selects number of travelers
4. User clicks "Search"
5. System queries Elasticsearch with filters
6. System shows matching trips with relevance scoring
7. User applies additional filters:
    - Price range slider
    - Trip type (adventure, leisure, cultural)
    - Amenities (meals included, transport, guide)
    - Rating (4+ stars, 3+ stars)
8. System updates results in real-time

**Postcondition:** User sees filtered search results  
**Alternative Flow:**
- A1: No results found → System suggests similar destinations
- A2: User uses "Flexible dates" → Shows trips ±3 days

---

#### UC-U-006: View Trip Details
**Actor:** User  
**Precondition:** User browsing trips  
**Flow:**
1. User clicks on trip card
2. System shows detailed trip page with:
    - Photo gallery (cover + additional photos)
    - Trip name & destination
    - Description (detailed)
    - Organizer information (name, rating, verified badge)
    - Price breakdown (with/without travel)
    - Dates (start, end, booking deadline)
    - Itinerary (day-by-day)
    - Services included (accommodation, meals, guide, etc.)
    - Route map with pickup points
    - Available spots (X/Y booked)
    - Reviews & ratings
    - Cancellation policy
3. User can:
    - View on map
    - Share trip
    - Save trip
    - Contact organizer
    - Book now

**Postcondition:** User has complete trip information

---

#### UC-U-007: Save Trip for Later
**Actor:** Registered User  
**Precondition:** User viewing trip details  
**Flow:**
1. User clicks "Save Trip" (heart icon)
2. System adds trip to user's saved trips list
3. System shows confirmation "Trip saved"
4. Icon changes to filled heart

**Postcondition:** Trip saved to user's wishlist  
**Alternative Flow:**
- A1: User not logged in → Redirect to login
- A2: User clicks again → Remove from saved trips

---

#### UC-U-008: Get Personalized Recommendations
**Actor:** Registered User  
**Precondition:** User has completed preferences  
**Flow:**
1. User goes to "Recommended for You" section
2. System analyzes:
    - User preferences (interests, budget, destinations)
    - Browsing history
    - Saved trips
    - Similar user patterns (collaborative filtering)
3. System uses ML/vector search (Milvus) to find matching trips
4. System shows personalized trip recommendations
5. User can provide feedback (interested/not interested)
6. System refines recommendations based on feedback

**Postcondition:** User sees personalized trips

---

### **3. TRIP BOOKING & PAYMENT**

#### UC-U-009: Book a Trip (Single Traveler)
**Actor:** Registered User  
**Precondition:** User viewing trip details  
**Flow:**
1. User clicks "Book Now"
2. System checks:
    - Trip availability (spots remaining)
    - Booking deadline not passed
3. System shows booking form:
    - Number of travelers (default: 1)
    - Traveler details (name, age, phone, email)
    - ID proof upload
    - Pickup location selection
    - Travel option (with transport / without transport)
4. User fills form
5. System calculates total amount
6. User reviews booking summary
7. User proceeds to payment
8. System shows payment options (UPI, Card, Net Banking, Wallet)
9. User completes payment
10. System creates booking with "pending confirmation"
11. System sends booking confirmation email
12. System updates available spots (decrement)
13. Organizer receives booking notification

**Postcondition:** Booking created, payment captured  
**Alternative Flow:**
- A1: No spots available → Show "Trip Full" with waitlist option
- A2: Payment fails → Retry payment or cancel booking
- A3: Booking deadline passed → Show "Booking Closed"

---

#### UC-U-010: Book a Trip (Multiple Travelers)
**Actor:** Registered User  
**Precondition:** User viewing trip details  
**Flow:**
1. User clicks "Book Now"
2. User selects number of travelers (e.g., 3)
3. System shows form for each traveler:
    - Primary traveler (user details auto-filled)
    - Additional traveler 1 (name, age, phone, ID proof)
    - Additional traveler 2 (name, age, phone, ID proof)
4. User selects single pickup location for all OR individual pickups
5. System calculates:
    - Price per person × number of travelers
    - Total amount
6. User proceeds to payment
7. System validates total spots available ≥ requested travelers
8. User completes payment
9. System creates single booking for all travelers
10. System updates available spots (decrement by 3)
11. All travelers receive confirmation email

**Postcondition:** Group booking created  
**Alternative Flow:**
- A1: Requested spots > available → Show error, reduce travelers
- A2: User wants to split payment → Future feature

---

#### UC-U-011: Apply Promo Code
**Actor:** User  
**Precondition:** User at payment page  
**Flow:**
1. User clicks "Have a promo code?"
2. User enters promo code
3. System validates code:
    - Check if code exists
    - Check if not expired
    - Check if applicable to this trip
    - Check usage limit not exceeded
4. System applies discount
5. System recalculates total amount
6. User sees updated price with discount breakdown

**Postcondition:** Discount applied  
**Alternative Flow:**
- A1: Invalid code → Show error "Invalid promo code"
- A2: Expired code → Show error with alternative offers
- A3: Already used → Show "Code already used"

---

#### UC-U-012: Select Pickup Location
**Actor:** User  
**Precondition:** Trip has multiple pickup points  
**Flow:**
1. System shows available pickup locations on map
2. Each location shows:
    - Location name/address
    - Pickup time
    - Distance from user (if location shared)
3. User selects preferred pickup point
4. System stores pickup preference with booking

**Postcondition:** Pickup location selected  
**Alternative Flow:**
- A1: User location not shared → Show all pickups without distance
- A2: Starting point only → Auto-select starting point

---

#### UC-U-013: Payment Processing
**Actor:** User  
**Precondition:** User confirmed booking details  
**Flow:**
1. System shows payment gateway (Razorpay/Stripe)
2. User selects payment method:
    - UPI
    - Credit/Debit Card
    - Net Banking
    - Wallet (Paytm, PhonePe)
3. User completes payment authentication
4. Payment gateway processes payment
5. System receives payment confirmation webhook
6. System updates booking status to "Confirmed"
7. System updates payment record
8. System triggers events:
    - Send confirmation email
    - Send WhatsApp group invite
    - Create trip chat if not exists
    - Notify organizer
9. User redirected to booking confirmation page

**Postcondition:** Payment successful, booking confirmed  
**Alternative Flow:**
- A1: Payment declined → Show retry option
- A2: Payment timeout → Redirect to pending status, allow retry
- A3: Gateway error → Log error, show support contact

---

### **4. POST-BOOKING ACTIVITIES**

#### UC-U-014: View My Bookings
**Actor:** Registered User  
**Precondition:** User has made bookings  
**Flow:**
1. User goes to "My Trips" section
2. System shows bookings categorized:
    - Upcoming trips (confirmed, within 30 days)
    - Past trips (completed)
    - Cancelled trips
3. For each booking, show:
    - Trip name & destination
    - Cover image
    - Dates
    - Booking ID
    - Payment status
    - Number of travelers
    - Actions (view details, cancel, download invoice)
4. User can filter by status or date range
5. User clicks on booking to see full details

**Postcondition:** User sees all bookings

---

#### UC-U-015: Cancel Booking
**Actor:** Registered User  
**Precondition:** User has confirmed booking  
**Flow:**
1. User goes to booking details
2. User clicks "Cancel Booking"
3. System shows cancellation policy:
    - Full refund if >30 days before trip
    - 50% refund if 15-30 days before
    - No refund if <15 days before
4. System calculates refund amount
5. User confirms cancellation with reason (optional)
6. System updates booking status to "Cancelled"
7. System initiates refund process
8. System updates available spots (increment)
9. System sends cancellation confirmation email
10. System notifies organizer
11. Refund processed in 5-7 business days

**Postcondition:** Booking cancelled, refund initiated  
**Alternative Flow:**
- A1: Within no-refund window → User confirms, no refund issued
- A2: User cancels during trip → No refund, booking marked completed

---

#### UC-U-016: Join WhatsApp Group
**Actor:** User with confirmed booking  
**Precondition:** Organizer enabled WhatsApp for trip  
**Flow:**
1. User receives confirmation email with WhatsApp invite link
2. User clicks WhatsApp invite link
3. WhatsApp opens with group preview
4. User clicks "Join Group"
5. User added to trip WhatsApp group
6. User can view group members
7. User can communicate with organizer and fellow travelers

**Postcondition:** User joined WhatsApp group  
**Alternative Flow:**
- A1: Link expired → User requests new link from organizer
- A2: Group full (256 limit) → Organizer creates second group

---

#### UC-U-017: Download Booking Invoice
**Actor:** User with confirmed booking  
**Precondition:** Payment completed  
**Flow:**
1. User goes to booking details
2. User clicks "Download Invoice"
3. System generates PDF invoice with:
    - Booking ID, date
    - User details
    - Trip details
    - Price breakdown
    - Payment details
    - GST details (if applicable)
    - Organizer details
4. System downloads PDF to user's device

**Postcondition:** Invoice downloaded

---

#### UC-U-018: Contact Trip Organizer
**Actor:** User  
**Precondition:** User viewing trip or has booking  
**Flow:**
1. User clicks "Contact Organizer"
2. System shows contact options:
    - Send message (in-app)
    - Call phone number
    - Email
    - WhatsApp (if available)
3. User selects option
4. If in-app message:
    - User types message
    - System sends message to organizer
    - Organizer receives notification
    - User gets response in notifications

**Postcondition:** Message sent to organizer  
**Alternative Flow:**
- A1: Organizer offline → System shows "Organizer will respond within 24 hours"

---

### **5. TRIP EXPERIENCE & COMMUNICATION**

#### UC-U-019: Receive Trip Reminders
**Actor:** User with upcoming trip  
**Precondition:** Trip starts in 7/3/1 days  
**Flow:**
1. System scheduled job runs daily
2. System identifies trips starting soon
3. System sends reminder notifications:
    - 7 days before: "Your trip to [destination] is coming up!"
    - 3 days before: Packing checklist, weather info
    - 1 day before: Pickup location, time, organizer contact
    - Day of trip: "Have a great trip! Join WhatsApp group"
4. User receives notification via email + push notification

**Postcondition:** User reminded about trip

---

#### UC-U-020: View Trip Itinerary
**Actor:** User with confirmed booking  
**Precondition:** Organizer added detailed itinerary  
**Flow:**
1. User opens booking details
2. User clicks "View Itinerary"
3. System shows day-by-day itinerary:
    - Day 1: Activities, timings, meals, accommodation
    - Day 2: Activities, timings, meals
    - ...
4. User can download itinerary as PDF
5. User can share itinerary with co-travelers

**Postcondition:** User views itinerary

---

#### UC-U-021: Access In-App Trip Chat
**Actor:** User with confirmed booking  
**Precondition:** Trip has in-app chat enabled  
**Flow:**
1. User goes to "My Trips"
2. User clicks on upcoming trip
3. User clicks "Group Chat"
4. System shows chat interface with:
    - All booked travelers
    - Trip organizer
    - Message history
5. User can:
    - Send text messages
    - Share photos
    - Share location
    - React to messages
6. Other members receive real-time messages

**Postcondition:** User communicates with group  
**Alternative Flow:**
- A1: WhatsApp used instead → Redirect to WhatsApp

---

### **6. POST-TRIP ACTIVITIES**

#### UC-U-022: Rate and Review Trip
**Actor:** User with completed trip  
**Precondition:** Trip completed, user participated  
**Flow:**
1. User receives "How was your trip?" email after trip ends
2. User clicks review link OR goes to booking
3. User clicks "Write Review"
4. System shows review form:
    - Overall rating (1-5 stars)
    - Category ratings:
        * Accommodation quality
        * Food quality
        * Transportation
        * Guide/organizer
        * Value for money
    - Written review (text)
    - Upload photos (optional, max 5)
5. User submits review
6. System validates user actually completed trip
7. System publishes review on trip page
8. Organizer receives notification
9. System updates trip's overall rating

**Postcondition:** Review published  
**Alternative Flow:**
- A1: User cancelled trip → Cannot review
- A2: User already reviewed → Can edit review

---

#### UC-U-023: Report an Issue
**Actor:** User  
**Precondition:** User experienced problem  
**Flow:**
1. User goes to booking details
2. User clicks "Report Issue"
3. System shows issue categories:
    - Trip not as described
    - Organizer unprofessional
    - Safety concerns
    - Payment/refund issue
    - Service quality issue
    - Other
4. User selects category
5. User describes issue in detail
6. User uploads evidence (photos, screenshots)
7. User submits report
8. System creates support ticket
9. Admin receives notification
10. System sends acknowledgment email to user
11. Support team investigates within 48 hours

**Postcondition:** Issue reported, ticket created  
**Alternative Flow:**
- A1: Emergency during trip → Show emergency contact prominently

---

#### UC-U-024: Request Refund (Post-Trip)
**Actor:** User with completed trip  
**Precondition:** User had bad experience or trip didn't happen  
**Flow:**
1. User reports issue (UC-U-023)
2. User selects "Request Refund"
3. System shows refund request form:
    - Reason for refund
    - Expected refund amount
    - Supporting documents
4. User submits request
5. Admin reviews request
6. Admin investigates with organizer
7. Admin makes decision:
    - Approve full/partial refund
    - Deny refund with reason
8. User receives decision notification
9. If approved, refund processed in 7-10 days

**Postcondition:** Refund request processed

---

### **7. USER ACCOUNT MANAGEMENT**

#### UC-U-025: Update Profile
**Actor:** Registered User  
**Precondition:** User logged in  
**Flow:**
1. User goes to Profile Settings
2. User can update:
    - Profile photo
    - Full name
    - Phone number (requires OTP verification)
    - Email (requires email verification)
    - Address
    - Emergency contact
    - Date of birth
    - Bio (optional)
3. User saves changes
4. System validates changes
5. System updates profile
6. System shows success message

**Postcondition:** Profile updated

---

#### UC-U-026: Change Password
**Actor:** Registered User  
**Precondition:** User logged in  
**Flow:**
1. User goes to Security Settings
2. User clicks "Change Password"
3. User enters current password
4. User enters new password (twice)
5. System validates:
    - Current password correct
    - New password meets requirements (8+ chars, mix of chars)
    - Passwords match
6. System updates password
7. System sends email notification about password change
8. User logged out from other devices (security measure)

**Postcondition:** Password changed

---

#### UC-U-027: Manage Saved Trips
**Actor:** Registered User  
**Precondition:** User has saved trips  
**Flow:**
1. User goes to "Saved Trips" section
2. System shows all saved trips with:
    - Trip details
    - Current price
    - Available spots
    - "Book Now" button
3. User can:
    - Remove from saved trips
    - View trip details
    - Book trip
    - Share trip
4. System shows price changes since saving
5. System notifies if spots running out

**Postcondition:** User manages wishlist

---

#### UC-U-028: Enable Notifications
**Actor:** Registered User  
**Precondition:** User logged in  
**Flow:**
1. User goes to Notification Settings
2. User sees notification categories:
    - Trip recommendations
    - Price drops on saved trips
    - Booking confirmations
    - Trip reminders
    - Group messages
    - Promotional offers
3. User toggles each category ON/OFF
4. User selects delivery method (Email, Push, SMS, WhatsApp)
5. User saves preferences
6. System respects notification preferences

**Postcondition:** Notification preferences saved

---

#### UC-U-029: Delete Account
**Actor:** Registered User  
**Precondition:** User logged in, no active bookings  
**Flow:**
1. User goes to Account Settings
2. User clicks "Delete Account"
3. System shows warning:
    - All data will be deleted
    - Saved trips will be lost
    - Reviews will be anonymized
4. System checks for active bookings
5. If active bookings exist → Cannot delete
6. User confirms deletion with password
7. User selects reason (optional feedback)
8. System:
    - Anonymizes reviews
    - Deletes personal data
    - Retains transaction records (legal requirement)
    - Marks account as deleted
9. User receives confirmation email

**Postcondition:** Account deleted  
**Alternative Flow:**
- A1: Active bookings exist → Show error, complete trips first
- A2: User changes mind → Can cancel deletion

---

## **GROUP/ORGANIZER JOURNEY USE CASES**

### **1. ORGANIZER REGISTRATION & VERIFICATION**

#### UC-G-001: Organizer Registration
**Actor:** New Organizer  
**Precondition:** None  
**Flow:**
1. User clicks "Become an Organizer"
2. System shows organizer registration form:
    - Organization name
    - Organization type (Individual, Company, Travel Agency)
    - Contact email
    - Contact phone
    - Business address
    - Tax ID/GST number
    - Years in business
3. User fills form
4. User uploads verification documents:
    - Business registration certificate OR
    - PAN card (for individuals)
    - Address proof
    - Bank account details
5. User submits application
6. System creates pending organizer account
7. System sends verification email
8. Admin receives new organizer application notification

**Postcondition:** Organizer account pending verification  
**Alternative Flow:**
- A1: Organization already exists → Show error

---

#### UC-G-002: Organizer Verification by Admin
**Actor:** Admin  
**Precondition:** New organizer application submitted  
**Flow:**
1. Admin reviews organizer application
2. Admin checks:
    - Document authenticity
    - Business legitimacy (Google search, social media)
    - Tax ID validity
    - Bank account verification
3. Admin can:
    - Approve → Organizer activated
    - Reject → Email sent with reason
    - Request more info → Email sent asking for clarification
4. If approved:
    - System marks organizer as "Verified"
    - System sends approval email
    - Organizer can create trips
5. If rejected:
    - System marks application as rejected
    - System sends rejection email with reasons

**Postcondition:** Organizer verified or rejected

---

#### UC-G-003: Complete Organizer Profile
**Actor:** Verified Organizer  
**Precondition:** Organizer account approved  
**Flow:**
1. Organizer logs in first time
2. System shows profile completion wizard:
    - Upload organization logo
    - Write company description/bio
    - Add social media links (Instagram, Facebook, Website)
    - Upload past trip photos (portfolio)
    - Add team member details
    - Set operating regions
    - List certifications/awards
3. Organizer completes profile
4. System publishes organizer profile page
5. Organizer can share profile link

**Postcondition:** Organizer profile complete

---

### **2. TRIP CREATION & MANAGEMENT**

#### UC-G-004: Create New Trip
**Actor:** Verified Organizer  
**Precondition:** Organizer account verified  
**Flow:**
1. Organizer clicks "Create Trip"
2. System shows trip creation form with sections:

**Basic Information:**
- Trip name
- Destination
- Short description (100 chars, for cards)
- Detailed description (rich text editor)
- Trip type (Adventure, Leisure, Cultural, etc.)
- Difficulty level (Easy, Moderate, Hard)

**Dates & Capacity:**
- Start date & time
- End date & time
- Booking deadline
- Minimum participants (for trip to run)
- Maximum participants

**Pricing:**
- Price with travel (transport included)
- Price without travel (accommodation only)
- Currency (default: INR)
- Advance payment percentage
- Refund policy selection

**Location Details:**
- Starting point (address, lat/lng)
- Pickup points (multiple locations with times)
- Route map creation (Google Maps integration)

3. Organizer fills all fields
4. Organizer clicks "Save as Draft"
5. System validates and saves draft

**Postcondition:** Trip saved as draft  
**Alternative Flow:**
- A1: Validation error → Highlight missing fields
- A2: Organizer wants to save and continue later → Draft saved

---

#### UC-G-005: Upload Trip Photos
**Actor:** Organizer  
**Precondition:** Trip draft created  
**Flow:**
1. Organizer goes to trip draft
2. Organizer clicks "Add Photos"
3. System shows photo upload interface
4. Organizer can:
    - Drag and drop images
    - Select from computer
    - Upload up to 15 photos
5. For each photo:
    - System validates (JPEG/PNG, max 5MB each)
    - System uploads to S3
    - System generates thumbnail
6. Organizer sets one as cover photo
7. Organizer can reorder photos by drag-drop
8. Organizer can add captions (optional)
9. System saves photo order and metadata

**Postcondition:** Photos uploaded  
**Alternative Flow:**
- A1: Invalid file format → Show error
- A2: File too large → Compress or reject
- A3: No cover photo selected → Use first photo

---

#### UC-G-006: Define Trip Services/Inclusions
**Actor:** Organizer  
**Precondition:** Trip draft created  
**Flow:**
1. Organizer goes to "Services" tab
2. System shows common service categories:
    - Accommodation (hotel star, type)
    - Meals (breakfast, lunch, dinner)
    - Transportation (bus, train, flight)
    - Guide/tour leader
    - Entry tickets (monuments, parks)
    - Activities (trekking, rafting, etc.)
    - Insurance
    - Photography
3. For each service:
    - Organizer marks as Included/Excluded
    - Organizer adds description
    - Organizer can add custom services
4. Organizer saves services
5. System displays services on trip page

**Postcondition:** Services defined

---

#### UC-G-007: Create Trip Itinerary
**Actor:** Organizer  
**Precondition:** Trip draft created  
**Flow:**
1. Organizer goes to "Itinerary" tab
2. System calculates trip duration (from dates)
3. Organizer adds day-by-day itinerary:

**For each day:**
- Day number (auto-filled)
- Day title (e.g., "Arrival & City Tour")
- Activities timeline:
    * 9:00 AM - Breakfast at hotel
    * 10:00 AM - Visit Red Fort
    * 1:00 PM - Lunch at local restaurant
    * 3:00 PM - Shopping at Chandni Chowk
- Accommodation for the night
- Meals included

4. Organizer can:
    - Add multiple activities per day
    - Reorder activities
    - Delete/edit activities
5. System saves complete itinerary

**Postcondition:** Itinerary created

---

#### UC-G-008: Create Route Map
**Actor:** Organizer  
**Precondition:** Trip has starting point and pickups  
**Flow:**
1. Organizer goes to "Route Map" tab
2. System shows Google Maps integration
3. Organizer adds waypoints:
    - Starting point (already added)
    - Pickup location 1 (address, time)
    - Pickup location 2 (address, time)
    - Destination
4. System automatically calculates route
5. System shows:
    - Total distance
    - Estimated travel time
    - Route on map (blue line)
6. Organizer can:
    - Adjust route by dragging
    - Add more waypoints
    - Remove waypoints
7. Organizer saves route
8. System stores route as GeoJSON

**Postcondition:** Route map created  
**Alternative Flow:**
- A1: Single pickup point → Simple A to B route
- A2: No pickups → Just show destination on map

---

#### UC-G-009: Set Contact Details & WhatsApp
**Actor:** Organizer  
**Precondition:** Trip draft created  
**Flow:**
1. Organizer goes to "Contact & Communication" tab
2. Organizer enters:
    - Contact email (for bookings)
    - Contact phone (for queries)
    - WhatsApp number (if different)
3. Organizer selects:
    - ☑ Enable WhatsApp group for this trip
4. If WhatsApp enabled:
    - Organizer can:
        * Create group now (via API)
        * Add group link manually (if created outside)
5. Organizer sets auto-invite settings:
    - Auto-add users after booking confirmation
    - Send invite link via email
6. System saves contact preferences

**Postcondition:** Contact details set

---

#### UC-G-010: Submit Trip for Moderation
**Actor:** Organizer  
**Precondition:** Trip draft complete with all required fields  
**Flow:**
1. Organizer reviews trip draft
2. System validates trip has:
    - ✓ Basic information
    - ✓ At least 3 photos
    - ✓ Pricing
    - ✓ Dates
    - ✓ Services defined
    - ✓ Itinerary
    - ✓ Contact details
3. Organizer clicks "Submit for Review"
4. System shows preview of trip as users will see it
5. Organizer confirms submission
6. System:
    - Changes trip status to "Pending Moderation"
    - Creates moderation request
    - Notifies admin team
    - Sends confirmation email to organizer
7. Organizer sees "Under Review" status

**Postcondition:** Trip submitted for moderation  
**Alternative Flow:**
- A1: Validation fails → Show missing fields
- A2: Organizer wants to edit → Can save as draft again

---

#### UC-G-011: Edit Existing Trip
**Actor:** Organizer  
**Precondition:** Trip exists (draft or published)  
**Flow:**
1. Organizer goes to "My Trips"
2. Organizer clicks on trip to edit
3. Organizer clicks "Edit Trip"
4. System shows trip editor with current data
5. Organizer modifies any fields
6. Organizer saves changes
7. System checks trip status:
    - If draft → Save directly
    - If published (no bookings) → Save directly
    - If published (with bookings) → Requires re-moderation
8. System updates trip
9. If re-moderation needed:
    - Notify existing users of changes
    - Mark trip as "Under Review"

**Postcondition:** Trip updated  
**Alternative Flow:**
- A1: Major changes with bookings → Require cancellation/refund
- A2: Minor edits (typos) → Auto-approved

---

#### UC-G-012: Cancel Trip
**Actor:** Organizer  
**Precondition:** Trip published  
**Flow:**
1. Organizer goes to trip details
2. Organizer clicks "Cancel Trip"
3. System shows warning:
    - Number of active bookings
    - Refund liability
    - Cancellation cannot be undone
4. Organizer enters cancellation reason (required)
5. Organizer confirms cancellation
6. System:
    - Updates trip status to "Cancelled"
    - Processes full refunds for all bookings
    - Sends cancellation emails to all booked users
    - Sends notification to admin
    - Removes trip from search results
7. Organizer sees cancelled trip in archive

**Postcondition:** Trip cancelled, refunds processed  
**Alternative Flow:**
- A1: No bookings → Simple cancellation
- A2: Refunds fail → Admin intervention required

---

#### UC-G-013: Duplicate Trip
**Actor:** Organizer  
**Precondition:** Organizer has existing trip  
**Flow:**
1. Organizer viewing past/completed trip
2. Organizer clicks "Duplicate Trip"
3. System creates new draft with:
    - Same trip name + " (Copy)"
    - All trip details copied
    - Photos copied
    - Itinerary copied
    - Services copied
4. System clears:
    - Dates (organizer must set new dates)
    - Bookings
    - Reviews
5. Organizer modifies as needed
6. Organizer saves draft

**Postcondition:** New trip draft created

---

### **3. BOOKING MANAGEMENT**

#### UC-G-014: View All Bookings
**Actor:** Organizer  
**Precondition:** Organizer has published trips  
**Flow:**
1. Organizer goes to "Bookings" dashboard
2. System shows all bookings across all trips:
    - Booking ID
    - User name & contact
    - Trip name
    - Booking date
    - Number of travelers
    - Total amount
    - Payment status
    - Booking status
3. Organizer can filter by:
    - Trip
    - Status (pending, confirmed, cancelled)
    - Date range
    - Payment status
4. Organizer can export bookings as CSV/Excel

**Postcondition:** Organizer views bookings

---

#### UC-G-015: View Booking Details
**Actor:** Organizer  
**Precondition:** User made booking  
**Flow:**
1. Organizer clicks on booking
2. System shows full booking details:
    - User information (name, email, phone)
    - Traveler details (all travelers' info)
    - ID proofs uploaded
    - Pickup location selected
    - Payment breakdown
    - Payment transaction details
    - Special requests (if any)
3. Organizer can:
    - Contact user (call, email, WhatsApp)
    - Confirm booking (if pending)
    - Cancel booking (with reason)
    - Download booking details
    - Print manifest

**Postcondition:** Organizer views booking details

---

#### UC-G-016: Confirm Booking Manually
**Actor:** Organizer  
**Precondition:** Booking in pending status  
**Flow:**
1. Organizer reviews booking details
2. Organizer verifies:
    - Payment received
    - ID proofs valid
    - Information correct
3. Organizer clicks "Confirm Booking"
4. System:
    - Updates booking status to "Confirmed"
    - Sends confirmation email to user
    - Sends WhatsApp group invite (if enabled)
    - Adds user to trip chat
5. User receives confirmation

**Postcondition:** Booking confirmed  
**Alternative Flow:**
- A1: Payment not received → Contact user
- A2: Invalid documents → Request reupload

---

#### UC-G-017: Cancel User Booking
**Actor:** Organizer  
**Precondition:** Valid booking exists  
**Flow:**
1. Organizer views booking
2. Organizer clicks "Cancel Booking"
3. System prompts for:
    - Cancellation reason (required)
    - Refund amount (auto-calculated per policy, can adjust)
4. Organizer confirms cancellation
5. System:
    - Updates booking to "Cancelled"
    - Initiates refund
    - Updates trip capacity (increment spots)
    - Sends cancellation email to user
    - Logs cancellation reason
6. User receives refund in 5-7 days

**Postcondition:** Booking cancelled  
**Alternative Flow:**
- A1: Organizer cancels for misconduct → Full refund not mandatory
- A2: Force majeure (natural disaster) → Special handling

---

#### UC-G-018: Manage Trip Capacity
**Actor:** Organizer  
**Precondition:** Trip published  
**Flow:**
1. Organizer views trip dashboard
2. System shows capacity metrics:
    - Maximum capacity: 20
    - Confirmed bookings: 15
    - Available spots: 5
    - Waitlist: 3
3. Organizer can:
    - Increase max capacity (if vehicle/accommodation allows)
    - Decrease capacity (if no overbooking)
    - Manage waitlist (confirm waitlist bookings)
4. System updates trip capacity
5. If increased → Notify waitlist users

**Postcondition:** Capacity updated

---

#### UC-G-019: Export Traveler Manifest
**Actor:** Organizer  
**Precondition:** Trip has confirmed bookings  
**Flow:**
1. Organizer goes to trip details
2. Organizer clicks "Export Traveler List"
3. System generates Excel/PDF with:
    - All confirmed travelers
    - Name, age, gender
    - Contact details
    - Emergency contacts
    - Pickup locations
    - ID proof numbers
    - Medical conditions (if shared)
    - Dietary restrictions
4. System downloads file
5. Organizer uses for:
    - Hotel bookings
    - Transportation planning
    - Emergency contact list

**Postcondition:** Manifest exported

---

### **4. TRIP OPERATIONS**

#### UC-G-020: Create WhatsApp Group
**Actor:** Organizer  
**Precondition:** Trip has confirmed bookings  
**Flow:**
1. Organizer goes to trip details
2. Organizer clicks "Create WhatsApp Group"
3. System calls WhatsApp Business API:
    - Creates group with trip name
    - Adds organizer as admin
    - Generates invite link
4. System stores group link
5. Organizer can:
    - Auto-invite all confirmed users
    - Share link manually
    - Set group rules/description
6. System sends group link to all booked users

**Postcondition:** WhatsApp group created  
**Alternative Flow:**
- A1: Group already created → Show existing group
- A2: API limit reached → Create manually, paste link

---

#### UC-G-021: Send Trip Updates/Announcements
**Actor:** Organizer  
**Precondition:** Trip has bookings  
**Flow:**
1. Organizer clicks "Send Announcement"
2. System shows announcement composer:
    - Subject
    - Message body
    - Delivery method (Email, WhatsApp, Push, All)
    - Target audience:
        * All booked users
        * Specific users
        * Waitlist users
3. Organizer writes update (e.g., "Weather forecast: Pack umbrellas")
4. Organizer sends announcement
5. System delivers to selected channels:
    - Email → All users
    - WhatsApp → Group message
    - Push → Mobile notification
6. Users receive announcement

**Postcondition:** Announcement sent  
**Alternative Flow:**
- A1: WhatsApp group not created → Email only

---

#### UC-G-022: Mark Trip as Completed
**Actor:** Organizer  
**Precondition:** Trip end date passed  
**Flow:**
1. System auto-detects trip end date passed
2. System sends reminder to organizer: "Mark trip as completed?"
3. Organizer reviews trip
4. Organizer clicks "Mark Completed"
5. System:
    - Updates trip status to "Completed"
    - Triggers review requests to all travelers
    - Finalizes payment settlement
    - Archives trip
6. System sends "How was your trip?" emails to users

**Postcondition:** Trip completed  
**Alternative Flow:**
- A1: Trip extended → Organizer updates end date
- A2: Trip cancelled mid-way → Different workflow

---

#### UC-G-023: Handle Trip During Execution
**Actor:** Organizer  
**Precondition:** Trip is ongoing (started, not ended)  
**Flow:**
1. Organizer has active trip dashboard
2. Organizer can:
    - Mark attendance at pickup points
    - Share live location with group
    - Send real-time updates
    - Handle emergencies (call ambulance, police)
    - Report incidents
    - Upload live trip photos
3. System provides:
    - Quick contact list (all travelers)
    - Emergency service numbers
    - Hospital/police nearby
    - Weather updates
4. Organizer logs activities in trip log

**Postcondition:** Trip executed smoothly

---

### **5. FINANCIAL MANAGEMENT**

#### UC-G-024: View Earnings Dashboard
**Actor:** Organizer  
**Precondition:** Organizer has bookings  
**Flow:**
1. Organizer goes to "Earnings" section
2. System shows financial overview:
    - Total bookings value (all time)
    - Completed trips revenue
    - Pending settlements
    - Total earnings (after platform fee)
    - Platform commission deducted
3. Organizer can filter by:
    - Date range
    - Trip
    - Status (pending, settled)
4. System shows charts:
    - Monthly revenue trend
    - Trip-wise earnings
    - Booking conversion rate

**Postcondition:** Organizer views financials

---

#### UC-G-025: Request Payout
**Actor:** Organizer  
**Precondition:** Trip completed, funds settled  
**Flow:**
1. Organizer goes to "Payouts"
2. System shows available balance (after platform fee)
3. Organizer clicks "Request Payout"
4. System shows:
    - Available amount
    - Bank account on file
    - Estimated transfer time
5. Organizer confirms payout request
6. System:
    - Creates payout transaction
    - Initiates bank transfer
    - Sends confirmation email
7. Payout processed in 3-5 business days
8. Organizer receives funds

**Postcondition:** Payout requested  
**Alternative Flow:**
- A1: Minimum payout not reached → Show error
- A2: Bank details not verified → Prompt to verify

---

#### UC-G-026: Download Financial Reports
**Actor:** Organizer  
**Precondition:** Has transaction history  
**Flow:**
1. Organizer goes to "Reports"
2. Organizer selects report type:
    - Booking report (all bookings)
    - Revenue report (earnings)
    - Tax report (for GST filing)
    - Cancellation report
3. Organizer selects date range
4. System generates report (CSV/PDF)
5. System includes:
    - Transaction details
    - Platform fees
    - Tax breakdown (GST)
    - Net earnings
6. Organizer downloads report

**Postcondition:** Report downloaded

---

### **6. REVIEWS & REPUTATION**

#### UC-G-027: View Reviews
**Actor:** Organizer  
**Precondition:** Trips have reviews  
**Flow:**
1. Organizer goes to "Reviews" section
2. System shows all reviews across trips:
    - Overall rating (average)
    - Review count
    - Rating distribution (5★: 50, 4★: 30, etc.)
    - Recent reviews
3. For each review:
    - User name (can be anonymous)
    - Trip name
    - Rating (stars)
    - Review text
    - Photos
    - Date
4. Organizer can filter by:
    - Rating (5★, 4★, etc.)
    - Trip
    - Date range

**Postcondition:** Organizer views feedback

---

#### UC-G-028: Respond to Reviews
**Actor:** Organizer  
**Precondition:** User left review  
**Flow:**
1. Organizer viewing review
2. Organizer clicks "Respond"
3. Organizer writes response (addressing feedback)
4. Organizer submits response
5. System:
    - Publishes response below review
    - Notifies user of response
    - Shows "Organizer responded" badge
6. Public sees organizer's professionalism

**Postcondition:** Review responded  
**Alternative Flow:**
- A1: Negative review → Professional, empathetic response

---

#### UC-G-029: Report Inappropriate Review
**Actor:** Organizer  
**Precondition:** Review violates guidelines  
**Flow:**
1. Organizer viewing review
2. Organizer clicks "Report Review"
3. System shows report reasons:
    - Fake/fraudulent review
    - Abusive language
    - Not about this trip
    - Spam
    - Personal attack
4. Organizer selects reason and provides details
5. Organizer submits report
6. System:
    - Creates review moderation ticket
    - Notifies admin
    - Temporarily hides review (if severe)
7. Admin investigates and takes action

**Postcondition:** Review reported

---

### **7. ANALYTICS & INSIGHTS**

#### UC-G-030: View Trip Performance Analytics
**Actor:** Organizer  
**Precondition:** Trip published  
**Flow:**
1. Organizer goes to trip details
2. Organizer clicks "Analytics" tab
3. System shows metrics:
    - Total views
    - View-to-booking conversion rate
    - Booking timeline (when people booked)
    - Average booking value
    - Source (organic, ads, referral)
    - Saved by X users
    - Shared Y times
4. System shows charts:
    - Daily views trend
    - Booking funnel (viewed → saved → booked)
5. Organizer identifies areas to improve

**Postcondition:** Organizer sees analytics

---

#### UC-G-031: Receive Performance Recommendations
**Actor:** Organizer  
**Precondition:** Trip has data  
**Flow:**
1. System analyzes trip performance
2. System generates AI recommendations:
    - "Add more photos to increase conversions"
    - "Price 15% higher than similar trips"
    - "Best booking rate at ₹8,000-₹10,000"
    - "Users drop off at payment page - simplify?"
3. Organizer views recommendations
4. Organizer can:
    - Accept and implement
    - Dismiss
    - Learn more (detailed insights)

**Postcondition:** Organizer gets actionable insights

---

## **ADMIN JOURNEY USE CASES**

### **1. PLATFORM MANAGEMENT**

#### UC-A-001: Admin Dashboard Overview
**Actor:** Admin  
**Precondition:** Admin logged in  
**Flow:**
1. Admin logs into admin panel
2. System shows dashboard with:
    - Total users (active, new this month)
    - Total organizers (verified, pending)
    - Total trips (published, pending, cancelled)
    - Total bookings (confirmed, pending)
    - Revenue (this month, all time)
    - Platform health metrics
3. Admin sees alerts:
    - Pending moderations (trips, reviews, reports)
    - Payment failures
    - System errors
    - User complaints
4. Admin navigates to specific sections

**Postcondition:** Admin has platform overview

---

### **2. ORGANIZER MODERATION**

#### UC-A-002: Review Organizer Applications
**Actor:** Admin  
**Precondition:** New organizer applied  
**Flow:**
1. Admin goes to "Pending Organizers"
2. System shows list of applications with:
    - Organization name
    - Application date
    - Documents status
3. Admin clicks on application
4. System shows full details:
    - Business information
    - Uploaded documents
    - Verification status
5. Admin reviews documents
6. Admin can:
    - Approve → Activate organizer
    - Reject → Send rejection email
    - Request more info → Email organizer
7. Admin adds notes (internal)
8. Admin makes decision

**Postcondition:** Organizer verified or rejected  
**(Covered in UC-G-002 from organizer side)**

---

#### UC-A-003: Suspend Organizer Account
**Actor:** Admin  
**Precondition:** Organizer violating policies  
**Flow:**
1. Admin reviews complaints about organizer
2. Admin goes to organizer profile
3. Admin clicks "Suspend Account"
4. System shows suspension form:
    - Reason (required)
    - Suspension duration (temp/permanent)
    - Notify users with active bookings
5. Admin confirms suspension
6. System:
    - Suspends organizer login
    - Hides all trips from search
    - Notifies affected users
    - Processes refunds for active bookings
    - Sends suspension notice to organizer
7. Organizer cannot create/manage trips

**Postcondition:** Organizer suspended  
**Alternative Flow:**
- A1: Temporary suspension → Auto-reactivate after duration
- A2: Organizer appeals → Admin reviews appeal

---

### **3. TRIP MODERATION**

#### UC-A-004: Review Pending Trips
**Actor:** Admin  
**Precondition:** Organizer submitted trip  
**Flow:**
1. Admin goes to "Pending Trips" queue
2. System shows trips awaiting moderation
3. Admin clicks on trip
4. System shows trip preview as users will see
5. Admin checks:
    - ✓ Content appropriateness (no misleading info)
    - ✓ Photos quality (min 3, high quality)
    - ✓ Price reasonableness (not scam pricing)
    - ✓ Complete itinerary
    - ✓ Valid contact details
    - ✓ Proper route map
    - ✓ Services clearly listed
    - ✓ Refund policy set
6. Admin can:
    - Approve → Publish trip
    - Reject → Send feedback to organizer
    - Request changes → Email specific issues
7. Admin adds moderation notes
8. Admin makes decision

**Postcondition:** Trip approved or rejected

---

#### UC-A-005: Approve Trip
**Actor:** Admin  
**Precondition:** Trip reviewed and acceptable  
**Flow:**
1. Admin clicks "Approve Trip"
2. System confirms approval
3. System:
    - Updates trip status to "Published"
    - Indexes trip in Elasticsearch
    - Makes trip visible in search
    - Sends approval email to organizer
    - Notifies users who saved similar trips
4. Trip goes live

**Postcondition:** Trip published

---

#### UC-A-006: Reject Trip
**Actor:** Admin  
**Precondition:** Trip violates guidelines  
**Flow:**
1. Admin clicks "Reject Trip"
2. System shows rejection form:
    - Rejection reasons (checkboxes):
        * Inappropriate content
        * Misleading information
        * Poor quality photos
        * Incomplete itinerary
        * Pricing issues
        * Safety concerns
        * Other (specify)
    - Detailed feedback (text)
3. Admin selects reasons and provides feedback
4. Admin confirms rejection
5. System:
    - Updates trip status to "Rejected"
    - Sends rejection email with feedback
    - Allows organizer to edit and resubmit
6. Organizer can fix issues and resubmit

**Postcondition:** Trip rejected with feedback

---

#### UC-A-007: Request Trip Changes
**Actor:** Admin  
**Precondition:** Trip needs minor edits  
**Flow:**
1. Admin reviewing trip
2. Admin clicks "Request Changes"
3. System shows change request form:
    - Specific issues to fix:
        * "Add more photos of accommodation"
        * "Clarify meal inclusions"
        * "Update route map - missing waypoint"
        * etc.
4. Admin submits change request
5. System:
    - Keeps trip in "Pending" status
    - Sends detailed email to organizer
    - Sets deadline (e.g., 7 days)
6. Organizer makes changes and resubmits
7. Admin re-reviews

**Postcondition:** Change request sent

---

#### UC-A-008: Flag Problematic Trip
**Actor:** Admin  
**Precondition:** Published trip has issues  
**Flow:**
1. Admin or user reports issue with live trip
2. Admin reviews trip
3. Admin clicks "Flag Trip"
4. System shows flag options:
    - Hide from search (immediate)
    - Mark for review
    - Contact organizer
    - Suspend bookings
5. Admin selects action and provides reason
6. System executes action
7. System notifies organizer
8. Admin investigates further

**Postcondition:** Trip flagged/hidden  
**Alternative Flow:**
- A1: Severe issue → Immediate suspension, refunds

---

### **4. USER MANAGEMENT**

#### UC-A-009: View User Details
**Actor:** Admin  
**Precondition:** User exists on platform  
**Flow:**
1. Admin searches for user (by email, phone, name)
2. Admin clicks on user profile
3. System shows:
    - User information (name, email, phone, joined date)
    - Verification status
    - Account status (active, suspended)
    - Booking history
    - Review history
    - Reported issues
    - Support tickets
4. Admin can take actions:
    - Suspend account
    - Reset password
    - Verify manually
    - View audit log

**Postcondition:** Admin views user details

---

#### UC-A-010: Suspend User Account
**Actor:** Admin  
**Precondition:** User violating policies  
**Flow:**
1. Admin reviews user violations (e.g., fake bookings, abuse)
2. Admin clicks "Suspend Account"
3. System shows suspension form:
    - Reason (required)
    - Duration (temp/permanent)
    - Cancel active bookings? (yes/no)
4. Admin confirms suspension
5. System:
    - Suspends user login
    - Cancels active bookings (if selected)
    - Processes refunds
    - Sends suspension notice
6. User cannot login

**Postcondition:** User suspended  
**Alternative Flow:**
- A1: User appeals → Admin reviews

---

### **5. BOOKING & PAYMENT MANAGEMENT**

#### UC-A-011: View All Bookings
**Actor:** Admin  
**Precondition:** Platform has bookings  
**Flow:**
1. Admin goes to "Bookings" section
2. System shows all bookings across platform:
    - Booking ID
    - User name
    - Organizer name
    - Trip name
    - Amount
    - Status
    - Date
3. Admin can filter by:
    - Status (pending, confirmed, cancelled)
    - Date range
    - Organizer
    - Amount range
4. Admin can export data

**Postcondition:** Admin views bookings

---

#### UC-A-012: Handle Payment Disputes
**Actor:** Admin  
**Precondition:** User/organizer raised payment issue  
**Flow:**
1. Admin receives dispute notification
2. Admin views dispute details:
    - Booking information
    - Payment transaction
    - User claim
    - Organizer response
    - Evidence (screenshots, emails)
3. Admin investigates:
    - Checks payment gateway logs
    - Verifies booking status
    - Reviews communication
4. Admin makes decision:
    - Refund user (full/partial)
    - Side with organizer (no refund)
    - Partial resolution (negotiate)
5. Admin processes resolution
6. System executes action
7. Both parties notified

**Postcondition:** Dispute resolved

---

#### UC-A-013: Process Manual Refund
**Actor:** Admin  
**Precondition:** Refund needed outside normal flow  
**Flow:**
1. Admin receives refund request
2. Admin verifies refund eligibility
3. Admin clicks "Process Refund"
4. System shows refund form:
    - Booking ID
    - Original amount
    - Refund amount (editable)
    - Reason
5. Admin confirms refund
6. System:
    - Initiates payment reversal
    - Updates booking status
    - Sends confirmation to user
    - Logs transaction
7. Refund processed

**Postcondition:** Refund issued

---

### **6. CONTENT MODERATION**

#### UC-A-014: Review Reported Content
**Actor:** Admin  
**Precondition:** User/organizer reported content  
**Flow:**
1. Admin goes to "Reports" queue
2. System shows reported items:
    - Type (trip, review, user, photo)
    - Reporter
    - Reason
    - Date reported
    - Status (pending, resolved)
3. Admin clicks on report
4. System shows:
    - Reported content
    - Reporter's complaint
    - Context (trip/user details)
5. Admin reviews content against policies
6. Admin takes action:
    - Remove content
    - Warn user/organizer
    - No action (invalid report)
    - Ban user/organizer
7. Admin closes report with notes

**Postcondition:** Report resolved

---

#### UC-A-015: Moderate Reviews
**Actor:** Admin  
**Precondition:** Review flagged/reported  
**Flow:**
1. Admin sees flagged review
2. Admin reviews:
    - Review content
    - Flagging reason
    - Reviewer's history
    - Trip organizer's response
3. Admin checks for:
    - Fake review (no actual booking)
    - Abusive language
    - Spam
    - Irrelevant content
4. Admin decides:
    - Keep review (dismiss report)
    - Remove review
    - Edit review (remove offensive parts)
    - Warn reviewer
5. System executes action
6. Parties notified

**Postcondition:** Review moderated

---

#### UC-A-016: Remove Inappropriate Photos
**Actor:** Admin  
**Precondition:** Photo violates guidelines  
**Flow:**
1. Admin or system detects inappropriate photo
2. Admin views photo and context
3. Admin checks against policies:
    - Nudity/explicit content
    - Violence
    - Misleading images
    - Copyright violation
    - Poor quality
4. Admin clicks "Remove Photo"
5. System:
    - Deletes photo from S3
    - Removes from trip page
    - Notifies organizer
    - Logs action
6. Organizer must replace photo

**Postcondition:** Photo removed

---

### **7. ANALYTICS & REPORTING**

#### UC-A-017: View Platform Analytics
**Actor:** Admin  
**Precondition:** Platform has data  
**Flow:**
1. Admin goes to "Analytics" dashboard
2. System shows comprehensive metrics:
    - **User Metrics:**
        * Total users
        * Active users (last 30 days)
        * New signups trend
        * User retention rate
    - **Organizer Metrics:**
        * Total organizers
        * Active organizers (with published trips)
        * Average trips per organizer
    - **Trip Metrics:**
        * Total trips (published, draft, completed)
        * Average trip price
        * Most popular destinations
        * Trip completion rate
    - **Booking Metrics:**
        * Total bookings
        * Conversion rate (views to bookings)
        * Average booking value
        * Cancellation rate
    - **Revenue Metrics:**
        * Total GMV (Gross Merchandise Value)
        * Platform revenue (commission)
        * Revenue growth trend
3. Admin can:
    - Filter by date range
    - Export reports
    - View detailed breakdowns

**Postcondition:** Admin sees platform health

---

#### UC-A-018: Generate Custom Reports
**Actor:** Admin  
**Precondition:** Need specific data  
**Flow:**
1. Admin goes to "Reports" section
2. Admin selects report type:
    - User growth report
    - Revenue report
    - Trip performance report
    - Organizer performance report
    - Payment reconciliation
    - Tax report (GST)
3. Admin sets parameters:
    - Date range
    - Filters (region, category, etc.)
    - Grouping (daily, weekly, monthly)
    - Format (CSV, Excel, PDF)
4. System generates report
5. Admin downloads report

**Postcondition:** Report generated

---

### **8. SYSTEM CONFIGURATION**

#### UC-A-019: Manage Platform Settings
**Actor:** Super Admin  
**Precondition:** Admin has super admin role  
**Flow:**
1. Admin goes to "Settings"
2. Admin can configure:
    - **General:**
        * Platform name
        * Support email
        * Default currency
        * Time zone
    - **Fees:**
        * Platform commission (%)
        * Payment gateway fee
        * Organizer payout schedule
    - **Policies:**
        * Default refund policy
        * Cancellation windows
        * Moderation rules
    - **Features:**
        * Enable/disable WhatsApp integration
        * Enable/disable reviews
        * Enable/disable in-app chat
    - **Integrations:**
        * Payment gateway keys
        * Email service (SendGrid, AWS SES)
        * SMS provider
        * WhatsApp Business API
3. Admin saves settings
4. System applies configurations

**Postcondition:** Settings updated

---

#### UC-A-020: Manage Categories & Tags
**Actor:** Admin  
**Precondition:** Admin logged in  
**Flow:**
1. Admin goes to "Categories" management
2. System shows existing categories:
    - Adventure
    - Beach
    - Mountain
    - Cultural
    - Luxury
    - Budget
    - Weekend Getaway
3. Admin can:
    - Add new category
    - Edit category name/description
    - Delete category (if no trips using it)
    - Reorder categories
    - Set category icon/image
4. Admin saves changes
5. System updates trip filters

**Postcondition:** Categories updated

---

#### UC-A-021: Create Admin Users
**Actor:** Super Admin  
**Precondition:** Need to add admin  
**Flow:**
1. Super Admin goes to "Admin Users"
2. Super Admin clicks "Add Admin"
3. System shows form:
    - Admin name
    - Email
    - Role:
        * Super Admin (full access)
        * Moderator (content moderation only)
        * Support (user support only)
        * Finance (payments/payouts only)
    - Permissions (custom)
4. Super Admin fills form
5. System sends invitation email
6. New admin sets password
7. New admin can login

**Postcondition:** Admin user created

---

### **9. SUPPORT & COMMUNICATION**

#### UC-A-022: Handle Support Tickets
**Actor:** Admin  
**Precondition:** User created support ticket  
**Flow:**
1. Admin views support queue
2. System shows tickets:
    - Ticket ID
    - User name
    - Category (booking, payment, account, etc.)
    - Priority (high, medium, low)
    - Status (open, in-progress, closed)
    - Assigned to
3. Admin clicks on ticket
4. System shows:
    - User's issue description
    - Conversation history
    - Related booking/trip
    - User details
5. Admin responds via:
    - Email
    - In-app message
    - Phone call (logs call)
6. Admin resolves issue
7. Admin closes ticket with resolution notes

**Postcondition:** Support ticket resolved

---

#### UC-A-023: Send Platform Announcements
**Actor:** Admin  
**Precondition:** Need to inform users  
**Flow:**
1. Admin goes to "Announcements"
2. Admin clicks "Create Announcement"
3. System shows form:
    - Title
    - Message body
    - Target audience:
        * All users
        * All organizers
        * Specific segment (location, activity)
    - Delivery method (Email, Push, In-app banner)
    - Schedule (now or later)
4. Admin composes announcement
5. Admin previews
6. Admin sends/schedules
7. System delivers to selected audience

**Postcondition:** Announcement sent  
**Examples:**
- "New feature: Video calls with organizers"
- "Platform maintenance on Sunday 2 AM"
- "Holiday season sale - 20% off"

---

### **10. FRAUD DETECTION & SECURITY**

#### UC-A-024: Detect Fraudulent Activity
**Actor:** System (automated) + Admin  
**Precondition:** Platform monitoring enabled  
**Flow:**
1. System continuously monitors for:
    - Multiple bookings from same IP/device
    - Unusual payment patterns
    - Fake reviews (never booked)
    - Organizer price manipulation
    - Stolen credit card usage
2. System flags suspicious activity
3. Admin receives alert
4. Admin investigates:
    - Reviews transaction details
    - Checks user history
    - Verifies payment source
5. If fraud confirmed:
    - Admin suspends account
    - Admin refunds legitimate users
    - Admin reports to authorities (if needed)
    - Admin blocks IP/device
6. System learns from patterns

**Postcondition:** Fraud prevented/mitigated

---

#### UC-A-025: Review Safety Incidents
**Actor:** Admin  
**Precondition:** Safety incident reported  
**Flow:**
1. Organizer/user reports safety incident:
    - Accident during trip
    - Medical emergency
    - Natural disaster
    - Security threat
    - Missing person
2. Admin receives high-priority alert
3. Admin takes immediate action:
    - Contact local authorities
    - Inform insurance provider
    - Coordinate with organizer
    - Support affected users
4. Admin documents incident
5. Admin follows up post-incident:
    - Gather details
    - Process insurance claims
    - Provide counseling support
    - Review organizer practices
6. Admin updates safety protocols

**Postcondition:** Incident handled

---

## **Summary of Use Cases**

**User Journey:** 29 use cases  
**Group/Organizer Journey:** 31 use cases  
**Admin Journey:** 25 use cases

**Total:** **85 comprehensive use cases**



This comprehensive list covers all major journeys and edge cases for your travel group platform! 🚀