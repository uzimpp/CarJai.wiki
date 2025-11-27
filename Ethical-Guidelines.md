# Ethical Guidelines

CarJai is committed to maintaining a safe, transparent, and trustworthy marketplace. These guidelines ensure user protection, data privacy, and fraud prevention.

---

## Data Privacy

### Personal Information Protection

**Seller Contact Information** must be protected from all unregistered users.

- **Unauthorized users** (not logged in) **cannot** see seller contact details
- Only **authenticated buyers** can view seller contact information
- Contact information includes:
  - Phone numbers
  - Email addresses
  - Social media links
  - Physical addresses (if provided)

### Implementation

- API endpoints enforce authentication for contact information
- Frontend hides contact details for unauthenticated users
- Database queries filter contact data based on user authentication status

### Data Collection

- Only collect necessary information
- Clearly communicate data usage
- Provide data deletion options
- Comply with data protection regulations

---

## Fraud Prevention

### Document Verification Requirements

To ensure listing authenticity and prevent fraud, sellers **must** provide **2 main pieces of information** for each vehicle listing:

#### 1. Vehicle Inspection Certificate (ใบตรวจสภาพรถ)

- **Status**: **MANDATORY** - Must be entered by seller
- **Purpose**: Verify vehicle condition and safety
- **Source**: Department of Land Transport (DLT) inspection website
- **Verification**: Admin review required before listing goes live

#### 2. Vehicle Registration Book (เล่มทะเบียนรถ)

- **Status**: **MANDATORY** - Must be uploaded by seller
- **Purpose**: Verify vehicle ownership and authenticity
- **Source**: Physical document uploaded by seller
- **Processing**: OCR extraction via Aigen API
- **Verification**: Admin review required before listing goes active

### Verification Process

1. **Seller Uploads Documents**
   - Registration book: Upload image → OCR extraction
   - Inspection certificate: Provide DLT URL → Web scraping

2. **System Validation**
   - Extract and validate data from documents
   - Check for duplicate chassis numbers
   - Verify document authenticity

3. **Admin Review**
   - Admin reviews extracted data
   - Admin verifies document authenticity
   - Admin approves or rejects listing

4. **Listing Activation**
   - Only approved listings go live
   - Rejected listings require seller correction

### Duplicate Detection

- **Chassis Number**: System detects duplicate chassis numbers
- **License Plate**: System detects duplicate license plates
- **Action**: Prevent duplicate listings or merge with existing listing

---

## Transparency

### Seller Responsibilities

Sellers must provide **accurate car details**. False listings will result in:

- **Warning**: First offense
- **Temporary Ban**: Repeated offenses
- **Permanent Ban**: Severe violations

### Required Information Accuracy

- **Vehicle Details**: Brand, model, year, mileage must be accurate
- **Condition Rating**: Must reflect actual vehicle condition
- **Price**: Must be reasonable and negotiable
- **Images**: Must show actual vehicle
- **Documents**: Must be authentic and current

### Reporting System

- Buyers can report inaccurate listings
- Buyers can report fraudulent sellers
- Admin reviews all reports
- Action taken based on report severity

### Listing Status

- **Draft**: Seller is still editing
- **Pending**: Awaiting admin approval
- **Active**: Live and visible to buyers
- **Sold**: Vehicle has been sold
- **Deleted**: Removed by seller or admin

---

## User Safety

### Communication Guidelines

- **Respectful Communication**: No harassment or abuse
- **Professional Conduct**: Maintain professional tone
- **Privacy Respect**: Don't share personal information publicly

### Reporting Mechanisms

Users can report:
- **Harassment**: Inappropriate behavior
- **Fraud**: Suspicious listings or sellers
- **Scam**: Attempted scams
- **Impersonation**: Fake accounts
- **Contact Unreachable**: Seller not responding
- **No Show**: Seller didn't show for meeting
- **Selling Fake Car**: Misrepresented vehicle

### Report Handling

- Reports are reviewed by admins
- Action taken within 24-48 hours
- Users notified of resolution
- Repeat offenders face stricter penalties

---

## Content Moderation

### Prohibited Content

- **False Information**: Misleading vehicle details
- **Stolen Vehicles**: Vehicles reported as stolen
- **Illegal Modifications**: Vehicles with illegal modifications
- **Inappropriate Images**: Non-vehicle or inappropriate content
- **Spam**: Repetitive or irrelevant listings

### Moderation Actions

- **Warning**: First offense notification
- **Listing Removal**: Remove problematic listing
- **Account Suspension**: Temporary account suspension
- **Account Ban**: Permanent account ban

---

## Price Transparency

### Price Estimation

- CarJai provides **price estimation** based on DLT market data
- Estimates are **guidelines only**, not binding
- Actual sale price is negotiated between buyer and seller
- Sellers can set their own asking price

### Market Data Source

- **DLT Market Price Data**: Department of Land Transport (Thailand)
- **Reference**: [DLT Price Data](https://www.dlt-inspection.info/dlt/news/price2568.pdf)
- **Usage**: Used for tax calculation and price estimation

---

## Data Security

### Security Measures

- **Encryption**: All sensitive data encrypted
- **Authentication**: Secure JWT-based authentication
- **Authorization**: Role-based access control
- **Input Validation**: All inputs validated and sanitized
- **SQL Injection Prevention**: Parameterized queries
- **XSS Protection**: Content Security Policy headers

### Incident Response

- Report security issues immediately
- Investigate and resolve promptly
- Notify affected users if necessary
- Document and learn from incidents

---

## Compliance

### Legal Compliance

- Comply with Thai data protection laws
- Comply with consumer protection regulations
- Comply with e-commerce regulations

### Terms of Service

- Users must agree to Terms of Service
- Terms outline user responsibilities
- Terms outline platform responsibilities
- Terms can be updated with notice

---

## Ethical AI Usage

### OCR & Data Extraction

- **Aigen OCR API**: Used for document extraction
- **Purpose**: Extract vehicle information from registration books
- **Privacy**: Document data stored securely
- **Accuracy**: Human review required for verification

### Web Scraping

- **DLT Inspection Data**: Scraped from public DLT websites
- **Purpose**: Extract inspection certificate information
- **Ethics**: Only public data, respectful of website resources
- **Rate Limiting**: Implemented to avoid overloading servers

---

## User Rights

### Right to Information

- Users can request their data
- Users can view their listings
- Users can access their transaction history

### Right to Deletion

- Users can delete their accounts
- Users can delete their listings
- Data deletion follows retention policies

### Right to Appeal

- Users can appeal moderation actions
- Appeals reviewed by admin team
- Fair and transparent appeal process

---

## Reporting Violations

If you encounter violations of these guidelines:

1. **Report via Platform**: Use the in-app reporting feature
2. **Contact Admin**: Email admin team (if contact provided)
3. **Document Evidence**: Provide screenshots or evidence
4. **Be Specific**: Describe the violation clearly

---

## Continuous Improvement

- Guidelines reviewed regularly
- Updates based on user feedback
- Improvements based on incident learnings
- Community input welcomed

---

*For technical implementation details, see [Architecture & Design](Architecture-Design)*  
*For API security, see [API Documentation](API-Documentation)*

