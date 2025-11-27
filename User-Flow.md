# User Flow & Sequence Diagrams

This page documents user journeys, system interactions, and design references for CarJai.

---

## Design Resources

### Figma Board

**User Flow & Sequence Diagrams**: [View on Figma](https://www.figma.com/board/stfn4Tn4hzJMxnZnrpvyYd/Carjai?node-id=0-1&t=vwNFDQstgyryw5vF-1)

The Figma board contains:
- User journey maps
- Sequence diagrams
- UI/UX flow diagrams
- Interaction patterns
- Wireframes and mockups

---

## User Roles

### Buyer

A **buyer** is a user who browses and purchases vehicles on CarJai.

**Capabilities:**
- Browse and search car listings
- View car details
- Save favorites
- Track recent views
- Contact sellers
- Report listings or sellers
- Create buyer profile

**Restrictions:**
- Cannot create car listings
- Cannot access seller features

### Seller

A **seller** is a user who creates and manages car listings.

**Capabilities:**
- Create car listings
- Upload vehicle documents
- Manage listing status
- View listing analytics
- Update listing details
- Delete listings

**Restrictions:**
- Cannot use favorites feature
- Cannot track recent views
- Cannot report own listings

### Admin

An **admin** manages the platform and moderates content.

**Capabilities:**
- Approve/reject listings
- Manage users
- Review reports
- Access admin dashboard
- Manage IP whitelist
- Upload market price data

**Restrictions:**
- Requires IP whitelist access
- Separate authentication system

---

## Key User Flows

### 1. User Registration & Authentication

```
User visits CarJai
    ↓
Choose: Sign Up or Sign In
    ↓
[Sign Up Flow]
    ↓
Enter: Email, Password, Username, Name
    ↓
System validates input
    ↓
System creates user account
    ↓
System creates buyer profile
    ↓
User redirected to home/dashboard
```

```
[Sign In Flow]
    ↓
Enter: Email, Password
    ↓
System validates credentials
    ↓
System generates JWT token
    ↓
System sets authentication cookie
    ↓
User redirected to dashboard
```

**Google OAuth Flow:**
```
User clicks "Sign in with Google"
    ↓
Redirected to Google OAuth
    ↓
User authorizes CarJai
    ↓
Google redirects back with code
    ↓
Backend exchanges code for token
    ↓
Backend creates/updates user account
    ↓
System generates JWT token
    ↓
User redirected to dashboard
```

---

### 2. Car Listing Creation (Seller)

```
Seller navigates to "Sell" page
    ↓
System checks: Is user a seller?
    ↓
[If not seller] Prompt to create seller profile
    ↓
Seller creates empty draft listing
    ↓
[Step 1] Upload Vehicle Registration Book
    ↓
System calls OCR API (Aigen)
    ↓
System extracts vehicle data
    ↓
System checks for duplicates
    ↓
[If duplicate] Show conflict resolution
    ↓
[Step 2] Upload Inspection Certificate
    ↓
Seller provides DLT inspection URL
    ↓
System scrapes inspection data
    ↓
System extracts inspection results
    ↓
[Step 3] Complete Listing Details
    ↓
Seller enters: Price, Mileage, Condition, Description
    ↓
Seller uploads car images
    ↓
Seller reviews listing
    ↓
[Step 4] Submit for Review
    ↓
Listing status: draft → pending
    ↓
Admin reviews listing
    ↓
[If approved] Listing status: pending → active
    ↓
[If rejected] Seller receives feedback
```

---

### 3. Car Browsing & Search (Buyer)

```
Buyer navigates to "Browse" page
    ↓
System loads car listings
    ↓
Buyer applies filters:
    - Brand, Model, Year
    - Price Range
    - Province
    - Body Type, Transmission, Drivetrain
    ↓
System filters listings
    ↓
Buyer views search results
    ↓
Buyer clicks on car listing
    ↓
System loads car details
    ↓
Buyer views:
    - Car information
    - Images
    - Seller profile
    - Inspection data
    - Price estimate
    ↓
[Optional] Buyer adds to favorites
    ↓
[Optional] Buyer contacts seller
    ↓
[Optional] Buyer reports listing
```

---

### 4. Favorites Management (Buyer)

```
Buyer views car listing
    ↓
Buyer clicks "Add to Favorites"
    ↓
System checks: Is user a buyer?
    ↓
System adds car to favorites
    ↓
Buyer navigates to "Favorites" page
    ↓
System loads favorite cars
    ↓
Buyer views favorite listings
    ↓
[Optional] Buyer removes from favorites
```

---

### 5. Recent Views (Buyer)

```
Buyer views car listing
    ↓
System records view in recent views
    ↓
Buyer navigates to "History" page
    ↓
System loads recent views (last 20)
    ↓
Buyer views browsing history
    ↓
Buyer clicks on recent view
    ↓
System navigates to car listing
```

---

### 6. Reporting (Buyer/Seller)

```
User views car listing or seller profile
    ↓
User clicks "Report"
    ↓
User selects report topic:
    - Harassment
    - Fraud
    - Scam
    - Contact Unreachable
    - No Show
    - Selling Fake Car
    - Impersonation
    - Other
    ↓
User enters description
    ↓
User submits report
    ↓
System checks: Duplicate report within 3 days?
    ↓
[If duplicate] Show error
    ↓
[If new] System creates report
    ↓
System notifies admin
    ↓
Admin reviews report
    ↓
Admin takes action (resolve/dismiss)
```

---

### 7. Admin Dashboard

```
Admin signs in
    ↓
System verifies IP whitelist
    ↓
System verifies admin credentials
    ↓
Admin redirected to dashboard
    ↓
Dashboard shows:
    - Total users, cars, reports
    - User activity chart
    - Top brands
    ↓
Admin navigates to sections:
    - User Management
    - Car Management
    - Reports Management
    - Market Price Management
    ↓
Admin performs actions:
    - Approve/reject listings
    - Ban users
    - Resolve reports
    - Upload market data
```

---

## Sequence Diagrams

### Car Listing Creation Sequence

```
Seller          Frontend         Backend         OCR API        Database
  │                │                │               │              │
  │──POST /cars───>│                │               │              │
  │                │──POST /api/cars──────────────>│              │
  │                │                │──Create Draft───────────────>│
  │                │<───────────────│<──────────────┘              │
  │<───────────────│                │                               │
  │                │                │                               │
  │──Upload Book──>│                │                               │
  │                │──POST /cars/{id}/book─────────>│              │
  │                │                │──OCR Request─────────────────>│
  │                │                │<──OCR Response─────────────────│
  │                │                │──Extract Data───────────────>│
  │                │                │──Check Duplicates───────────>│
  │                │<───────────────│<──────────────┘              │
  │<───────────────│                │                               │
  │                │                │                               │
  │──Upload Insp──>│                │                               │
  │                │──POST /cars/{id}/inspection───>│              │
  │                │                │──Scrape DLT─────────────────>│
  │                │                │<──Inspection Data─────────────│
  │                │                │──Extract Data───────────────>│
  │                │<───────────────│<──────────────┘              │
  │<───────────────│                │                               │
  │                │                │                               │
  │──Submit───────>│                │                               │
  │                │──PATCH /cars/{id}/status──────>│              │
  │                │                │──Update Status───────────────>│
  │                │<───────────────│<──────────────┘              │
  │<───────────────│                │                               │
```

### Price Estimation Sequence

```
Buyer           Frontend         Backend         Database        DLT Data
  │                │                │               │              │
  │──View Car─────>│                │               │              │
  │                │──GET /cars/{id}───────────────>│              │
  │                │<───────────────────────────────│              │
  │                │                │                               │
  │──Get Estimate─>│                │                               │
  │                │──GET /cars/{id}/estimate─────>│              │
  │                │                │──Get Car Data───────────────>│
  │                │                │──Get Market Price───────────>│
  │                │                │<──────────────────────────────│
  │                │                │──Calculate Estimate          │
  │                │<───────────────│                               │
  │<───────────────│                │                               │
```

---

## User Journey Maps

### Buyer Journey

1. **Discovery**: Buyer discovers CarJai
2. **Registration**: Buyer creates account
3. **Browse**: Buyer searches for cars
4. **Filter**: Buyer applies filters
5. **View**: Buyer views car details
6. **Compare**: Buyer compares options
7. **Favorite**: Buyer saves favorites
8. **Contact**: Buyer contacts seller
9. **Purchase**: Buyer negotiates and purchases

### Seller Journey

1. **Registration**: Seller creates account
2. **Profile Setup**: Seller creates seller profile
3. **Create Listing**: Seller creates car listing
4. **Upload Documents**: Seller uploads required documents
5. **Complete Details**: Seller fills listing information
6. **Submit**: Seller submits for review
7. **Wait Approval**: Seller waits for admin approval
8. **Listing Live**: Listing goes active
9. **Manage**: Seller manages listing
10. **Sell**: Seller completes sale

---

## Interaction Patterns

### Search & Filter

- **Real-time Search**: Results update as user types
- **Filter Persistence**: Filters saved in URL
- **Clear Filters**: Easy reset option
- **Sort Options**: Price, Year, Mileage, Date

### Image Viewing

- **Gallery View**: Multiple images in carousel
- **Thumbnail Navigation**: Click to view full image
- **Zoom**: Click to zoom on images
- **Image Ordering**: Sellers can reorder images

### Form Validation

- **Real-time Validation**: Immediate feedback
- **Error Messages**: Clear error descriptions
- **Required Fields**: Clearly marked
- **Auto-save**: Draft listings auto-saved

---

## Accessibility

### Design Considerations

- **Keyboard Navigation**: All features accessible via keyboard
- **Screen Reader Support**: Proper ARIA labels
- **Color Contrast**: WCAG AA compliance
- **Responsive Design**: Works on all screen sizes

---

*For detailed UI/UX designs, see [Figma Board](https://www.figma.com/board/stfn4Tn4hzJMxnZnrpvyYd/Carjai?node-id=0-1&t=vwNFDQstgyryw5vF-1)*  
*For API endpoints, see [API Documentation](API-Documentation)*

