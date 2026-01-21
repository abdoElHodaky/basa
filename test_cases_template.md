# Test Cases & QA Scenarios
## Training Marketplace Platform

---

## Test Suite 1: User Authentication & Authorization

### TC-AUTH-001: Successful Student Registration
**Priority:** High | **Type:** Functional | **Automated:** Yes

**Preconditions:**
- Platform accessible
- Valid email address available

**Test Steps:**
1. Navigate to registration page
2. Select user type: "Student"
3. Enter valid data: Name, Email, Phone, Password
4. Check "Accept Terms" checkbox
5. Click "Register"
6. Check email inbox for verification link
7. Click verification link

**Expected Results:**
- Registration form validates all fields
- Confirmation message displayed
- Verification email received within 2 minutes
- Account activated after email verification
- User redirected to student dashboard

**Test Data:**
- Name: "Ahmed Mohamed"
- Email: "ahmed.test@example.com"
- Phone: "+201234567890"
- Password: "Test@12345" (meets complexity requirements)

---

### TC-AUTH-002: Registration with Duplicate Email
**Priority:** High | **Type:** Negative | **Automated:** Yes

**Test Steps:**
1. Attempt registration with email already in system
2. Submit form

**Expected Results:**
- Error message: "Email already registered"
- Offer "Forgot Password?" link
- Registration not completed

---

### TC-AUTH-003: Login with Valid Credentials
**Priority:** Critical | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Navigate to login page
2. Enter registered email and password
3. Click "Login"

**Expected Results:**
- User logged in successfully
- Session token created
- Redirected to appropriate dashboard based on role
- "Welcome back, [Name]" message displayed

---

### TC-AUTH-004: Role-Based Access Control (RBAC)
**Priority:** Critical | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Login as Student
2. Attempt to access Trainer dashboard URL directly
3. Attempt to access Admin panel URL

**Expected Results:**
- Access denied
- Error: "Unauthorized - Insufficient Permissions"
- Redirect to appropriate dashboard
- Security event logged

---

## Test Suite 2: Student Course Discovery

### TC-DISC-001: Browse Courses with Filters
**Priority:** High | **Type:** Functional | **Automated:** Partial

**Test Steps:**
1. Login as student
2. Navigate to "Browse Courses"
3. Apply filters:
   - City: "Cairo"
   - Category: "Technology"
   - Price range: "500-1000 EGP"
4. Click "Search"

**Expected Results:**
- Results load within 3 seconds
- Only courses matching all filters displayed
- Result count shown
- Pagination works correctly
- "Clear Filters" option available

**Performance Criteria:**
- Page load: < 3 seconds
- Search execution: < 1 second
- Results: Minimum 1, Maximum 50 per page

---

### TC-DISC-002: View Course Details
**Priority:** Medium | **Type:** Functional | **Automated:** No

**Test Steps:**
1. Select a course from search results
2. Click course card
3. Verify all details displayed

**Expected Results:**
- Course title, description, duration visible
- Trainer profile with photo and rating
- Venue information (if scheduled)
- Price breakdown clearly shown
- "Register Interest" button functional
- Related courses section present

---

### TC-DISC-003: Search with No Results
**Priority:** Low | **Type:** Edge Case | **Automated:** Yes

**Test Steps:**
1. Enter search criteria with no matching courses
2. Submit search

**Expected Results:**
- "No courses found" message displayed
- Suggestions provided: "Try different filters"
- Option to clear filters and view all courses
- No error thrown

---

## Test Suite 3: Booking & Registration

### TC-BOOK-001: Submit Course Registration Request
**Priority:** Critical | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Login as student
2. Select desired course
3. Click "Register Interest"
4. Fill registration form:
   - Preferred city: "Alexandria"
   - Preferred dates: Select from calendar
   - Additional notes: "Prefer morning sessions"
5. Click "Submit Request"

**Expected Results:**
- Form validation successful
- Confirmation popup: "Request submitted successfully"
- Email confirmation sent within 2 minutes
- Request appears in student dashboard (Status: Pending)
- Trainer notified immediately

**Data Validation:**
- City: Required field
- Dates: Cannot be in the past
- Notes: Maximum 500 characters

---

### TC-BOOK-002: Trainer Views Student Requests
**Priority:** High | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Login as trainer
2. Navigate to "Student Requests" dashboard
3. Verify grouping by city and course type
4. View request details

**Expected Results:**
- Requests grouped correctly
- Total count per city displayed
- Student details visible (name, contact, preferences)
- Filter and sort options work
- Export to CSV functional

---

### TC-BOOK-003: Hall Booking Request Submission
**Priority:** Critical | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Login as trainer
2. Navigate to "Find Training Halls"
3. Search by city: "Cairo"
4. Select hall with capacity ≥ 20
5. Choose date and time slots
6. Select amenities: Projector, WiFi
7. Review pricing summary
8. Submit booking request

**Expected Results:**
- Available halls displayed with real-time availability
- Pricing calculated accurately (base + amenities)
- Booking summary shown before submission
- Confirmation: "Booking request sent to [Center Name]"
- Training center notified immediately
- Booking appears in trainer dashboard (Status: Pending Approval)

---

### TC-BOOK-004: Double Booking Prevention
**Priority:** Critical | **Type:** Negative | **Automated:** Yes

**Test Steps:**
1. Trainer A books Hall X for Date Y (9am-12pm)
2. Before approval, Trainer B attempts same booking

**Expected Results:**
- Trainer B sees "No longer available" for that slot
- Database lock prevents double booking
- Only first request goes through
- Second trainer suggested alternative times

---

## Test Suite 4: Training Center Operations

### TC-CENTER-001: Approve Booking Request
**Priority:** High | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Login as training center manager
2. Navigate to "Pending Requests"
3. Select booking request
4. Review details: trainer info, course details, dates
5. Click "Approve"
6. Confirm approval

**Expected Results:**
- Booking status changed to "Approved"
- Calendar automatically updated and blocked
- Trainer notified via email and in-app
- Students notified about scheduled course
- Payment collection triggered

---

### TC-CENTER-002: Reject with Alternative Suggestion
**Priority:** Medium | **Type:** Functional | **Automated:** No

**Test Steps:**
1. Login as training center
2. Select pending booking
3. Click "Reject"
4. Select reason: "Hall not available"
5. Suggest alternative dates
6. Submit rejection

**Expected Results:**
- Rejection recorded with reason
- Trainer notified with alternatives
- Booking status: "Rejected"
- Trainer can modify and resubmit

---

### TC-CENTER-003: Auto-Approve for Verified Trainers
**Priority:** Medium | **Type:** Business Logic | **Automated:** Yes

**Test Steps:**
1. Trainer with ≥5 past bookings and 4.5+ rating submits request
2. Wait for auto-approval window (2 minutes)

**Expected Results:**
- System automatically approves booking
- No manual intervention needed
- Notifications sent as per normal approval
- Auto-approval logged in audit trail

---

## Test Suite 5: Payment Processing

### TC-PAY-001: Successful Payment with Credit Card
**Priority:** Critical | **Type:** Integration | **Automated:** Yes (Sandbox)

**Test Steps:**
1. Student has approved course booking
2. Click "Pay Now" from dashboard
3. Review payment breakdown:
   - Course fee: 800 EGP
   - Venue fee: 150 EGP
   - Platform fee: 80 EGP
   - Total: 1,030 EGP
4. Select payment method: "Credit Card"
5. Enter test card details (Stripe test mode)
6. Click "Complete Payment"

**Expected Results:**
- Payment gateway loads securely (HTTPS)
- Card validation successful
- Payment processed within 10 seconds
- Receipt displayed on screen
- Receipt email sent immediately
- Booking status updated to "Paid"
- Funds held in escrow
- All parties notified

**Test Card (Stripe):**
- Number: 4242 4242 4242 4242
- Expiry: Any future date
- CVV: Any 3 digits

---

### TC-PAY-002: Payment Failure - Insufficient Funds
**Priority:** High | **Type:** Negative | **Automated:** Yes

**Test Steps:**
1. Use test card that triggers "insufficient funds" error
2. Attempt payment

**Expected Results:**
- Error message: "Payment declined - Insufficient funds"
- Booking status remains "Payment Pending"
- Retry option available
- 48-hour grace period before auto-cancellation
- Student can update payment method

---

### TC-PAY-003: Payment Gateway Timeout
**Priority:** Medium | **Type:** Edge Case | **Automated:** Yes

**Test Steps:**
1. Simulate network delay/gateway timeout
2. Attempt payment

**Expected Results:**
- Loading indicator shown
- Timeout after 30 seconds
- Error: "Payment processing delayed, checking status..."
- System queries gateway for transaction status
- If successful: Confirm booking
- If failed: Allow retry
- No double-charging

---

### TC-PAY-004: Refund Processing
**Priority:** High | **Type:** Functional | **Automated:** Partial

**Test Steps:**
1. Student with paid booking requests cancellation
2. Cancellation date is 10 days before course
3. Admin approves refund

**Expected Results:**
- Refund policy applied: 100% refund (>7 days)
- Refund processed to original payment method
- Refund completed within 5-7 business days
- Confirmation email sent
- Booking status: "Refunded"
- Commission not charged

---

## Test Suite 6: Notifications & Communications

### TC-NOTIF-001: Email Notification Delivery
**Priority:** High | **Type:** Integration | **Automated:** Yes

**Test Steps:**
1. Trigger various events requiring email:
   - User registration
   - Booking approval
   - Payment confirmation
   - Course reminder (24h before)

**Expected Results:**
- All emails delivered within 2 minutes
- Correct recipient and personalization
- Email template renders correctly (HTML + plain text)
- Unsubscribe link present (except critical notifications)
- Branded with platform logo and colors
- No broken links or images

---

### TC-NOTIF-002: SMS Alert Sending
**Priority:** Medium | **Type:** Integration | **Automated:** Yes

**Test Steps:**
1. Trigger SMS-worthy event (payment confirmation)
2. Verify SMS sent to registered phone

**Expected Results:**
- SMS delivered within 1 minute
- Message within 160 characters
- Contains essential info: course name, date, venue
- Link to platform for details

---

### TC-NOTIF-003: In-App Notification Bell
**Priority:** Low | **Type:** UI | **Automated:** No

**Test Steps:**
1. Login as student
2. Trigger notification (trainer responds to request)
3. Check notification bell icon

**Expected Results:**
- Badge shows unread count
- Click opens notification panel
- Notifications listed chronologically
- "Mark as read" option works
- Clicking notification navigates to relevant page

---

## Test Suite 7: Reviews & Ratings

### TC-RATE-001: Submit Course Rating
**Priority:** Medium | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Student completes course
2. Receives rating request email (2 hours post-course)
3. Clicks rating link
4. Submits rating:
   - Course: 5 stars
   - Trainer: 5 stars
   - Venue: 4 stars
   - Review: "Excellent course, learned a lot!"

**Expected Results:**
- Rating form pre-filled with course details
- All fields required (except written review)
- Character limit enforced (50-500)
- Profanity filter active
- Confirmation: "Thank you for your feedback"
- Rating enters moderation queue

---

### TC-RATE-002: Verify Only Attendees Can Rate
**Priority:** High | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Student A attempts to rate course they didn't attend
2. Submit rating

**Expected Results:**
- Error: "You cannot rate courses you haven't attended"
- Rating not saved
- Attempt logged for fraud detection

---

### TC-RATE-003: Trainer Response to Rating
**Priority:** Low | **Type:** Functional | **Automated:** No

**Test Steps:**
1. Login as trainer
2. View received rating (3 stars)
3. Click "Respond"
4. Enter response: "Thank you for feedback, we'll improve!"
5. Submit

**Expected Results:**
- Response published immediately
- Displayed under original rating
- Student notified of response
- Response editable within 24 hours

---

## Test Suite 8: Admin Panel

### TC-ADMIN-001: User Account Management
**Priority:** High | **Type:** Functional | **Automated:** Yes

**Test Steps:**
1. Login as admin
2. Navigate to "User Management"
3. Search for user by email
4. View user profile and activity
5. Suspend account temporarily

**Expected Results:**
- User search works (email, name, phone)
- Profile shows: registration date, activity log, bookings
- Suspend action requires reason (dropdown)
- Suspended user cannot login
- Notification sent to suspended user
- Action logged in audit trail

---

### TC-ADMIN-002: Commission Tracking
**Priority:** High | **Type:** Business Logic | **Automated:** Yes

**Test Steps:**
1. Login as admin
2. Navigate to "Revenue Dashboard"
3. Set date range: Last 30 days
4. View commission report

**Expected Results:**
- Total commission earned displayed
- Breakdown by: trainer, course category, city
- Chart showing daily/weekly trends
- Export to Excel functional
- Filters work correctly

---

### TC-ADMIN-003: Content Moderation Queue
**Priority:** Medium | **Type:** Functional | **Automated:** No

**Test Steps:**
1. Student submits rating with flagged content
2. Admin receives notification
3. Review flagged rating
4. Approve or reject with reason

**Expected Results:**
- Flagged items appear in moderation queue
- Admin can view full context
- One-click approve/reject
- Rejection reason sent to user
- Statistics tracked (approval rate, avg review time)

---

## Test Suite 9: Performance & Load Testing

### TC-PERF-001: Concurrent User Load
**Priority:** Critical | **Type:** Performance | **Automated:** Yes (JMeter)

**Test Scenario:**
- 1,000 concurrent users
- Mix: 60% browsing, 30% registering, 10% paying
- Duration: 10 minutes

**Expected Results:**
- Response time: < 3 seconds for 95% of requests
- Error rate: < 1%
- No server crashes or timeouts
- Database connections managed properly
- CPU usage: < 80%
- Memory usage: Stable, no leaks

---

### TC-PERF-002: Database Query Optimization
**Priority:** High | **Type:** Performance | **Automated:** Yes

**Test Steps:**
1. Execute complex search query (5 filters, 1000 results)
2. Measure execution time

**Expected Results:**
- Query execution: < 100ms
- Indexes utilized correctly
- No full table scans
- Query plan optimized

---

### TC-PERF-003: Page Load Speed
**Priority:** Medium | **Type:** Performance | **Automated:** Yes (Lighthouse)

**Test Steps:**
1. Run Google Lighthouse on key pages:
   - Homepage
   - Course listing
   - Student dashboard
   - Payment page

**Expected Results:**
- Performance score: ≥ 85/100
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3.5s
- Largest Contentful Paint: < 2.5s

---

## Test Suite 10: Security Testing

### TC-SEC-001: SQL Injection Prevention
**Priority:** Critical | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Attempt SQL injection in search field:
   - Input: `' OR '1'='1`
   - Input: `'; DROP TABLE users; --`
2. Submit form

**Expected Results:**
- Input sanitized before query
- No database error exposed
- Invalid input rejected with error message
- Security event logged
- No data exposed or modified

---

### TC-SEC-002: XSS Prevention
**Priority:** Critical | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Attempt XSS in review field:
   - Input: `<script>alert('XSS')</script>`
   - Input: `<img src=x onerror=alert('XSS')>`
2. Submit review

**Expected Results:**
- Script tags escaped or removed
- Alert does not execute
- Review saved safely
- Display shows escaped version

---

### TC-SEC-003: Authentication Token Security
**Priority:** Critical | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Login and capture session token
2. Logout
3. Attempt to use old token
4. Check token expiration (24 hours)

**Expected Results:**
- Token invalidated on logout
- Old tokens rejected
- Token expires after 24 hours
- New token issued on re-login
- Tokens use JWT with signature

---

### TC-SEC-004: Password Complexity Enforcement
**Priority:** High | **Type:** Security | **Automated:** Yes

**Test Steps:**
1. Attempt registration with weak passwords:
   - "12345678"
   - "password"
   - "qwerty123"

**Expected Results:**
- Error: "Password must contain: uppercase, lowercase, number, special char"
- Minimum length: 8 characters
- Cannot be common password
- Registration blocked until valid password

---

## Test Suite 11: Mobile Responsiveness

### TC-MOBILE-001: Responsive Design Testing
**Priority:** High | **Type:** UI/UX | **Automated:** No

**Test Steps:**
1. Access platform on various devices:
   - iPhone 12 (iOS 15)
   - Samsung Galaxy S21 (Android 12)
   - iPad Pro (iOS 15)
2. Navigate through key flows

**Expected Results:**
- All pages render correctly
- Touch targets ≥ 44x44px
- Text readable without zoom
- Forms usable on mobile
- No horizontal scrolling
- Images scale appropriately

---

### TC-MOBILE-002: Mobile Payment Flow
**Priority:** Critical | **Type:** Integration | **Automated:** Partial

**Test Steps:**
1. Complete booking flow on mobile
2. Proceed to payment
3. Use mobile wallet (Apple Pay / Google Pay)

**Expected Results:**
- Payment sheet displays correctly
- Biometric authentication works
- Payment completes successfully
- Receipt viewable on mobile

---

## Test Suite 12: Edge Cases & Boundary Testing

### TC-EDGE-001: Maximum Capacity Booking
**Priority:** Medium | **Type:** Boundary | **Automated:** Yes

**Test Steps:**
1. Hall capacity: 50 people
2. Trainer books for exactly 50 students
3. 51st student attempts registration

**Expected Results:**
- 50th registration accepted
- 51st registration rejected: "Course full"
- Waitlist option offered
- Trainer notified when capacity reached

---

### TC-EDGE-002: Booking on Last Day Before Course
**Priority:** Medium | **Type:** Boundary | **Automated:** Yes

**Test Steps:**
1. Course scheduled for tomorrow
2. Student attempts registration and payment today

**Expected Results:**
- Registration allowed (within 24h policy)
- Urgent notification to trainer
- Express payment processing
- Confirmation process expedited

---

### TC-EDGE-003: Simultaneous Approval by Two Admins
**Priority:** Low | **Type:** Concurrency | **Automated:** Yes

**Test Steps:**
1. Admin A clicks "Approve" on pending booking
2. Simultaneously, Admin B clicks "Reject"
3. Both submit

**Expected Results:**
- Database lock prevents race condition
- First action processed
- Second admin sees "Already processed"
- No conflicting states
- Audit log shows both attempts

---

## Test Execution Summary

### Test Coverage Metrics

| Module | Total Tests | Automated | Manual | Priority High | Priority Critical |
|--------|------------|-----------|---------|---------------|-------------------|
| Authentication | 12 | 10 | 2 | 8 | 4 |
| Course Discovery | 8 | 5 | 3 | 5 | 0 |
| Booking | 15 | 12 | 3 | 10 | 5 |
| Payment | 10 | 7 | 3 | 8 | 2 |
| Notifications | 6 | 4 | 2 | 4 | 0 |
| Reviews | 5 | 3 | 2 | 3 | 0 |
| Admin | 8 | 6 | 2 | 6 | 0 |
| Performance | 6 | 6 | 0 | 4 | 2 |
| Security | 8 | 8 | 0 | 4 | 4 |
| Mobile | 4 | 2 | 2 | 3 | 1 |
| Edge Cases | 6 | 5 | 1 | 3 | 0 |
| **TOTAL** | **88** | **68 (77%)** | **20 (23%)** | **58** | **18** |

### Recommended Testing Schedule

**Week 1:** Unit testing (developer-led)  
**Week 2:** Integration testing  
**Week 3:** System testing + Performance  
**Week 4:** UAT + Security testing  
**Week 5:** Regression + Bug fixes