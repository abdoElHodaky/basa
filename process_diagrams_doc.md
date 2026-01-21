# Business Process Flows & Diagrams
## Training Marketplace Platform

---

## Process Flow 1: Student Course Enrollment

### Overview
This process covers the complete journey from course discovery to enrollment confirmation.

### Process Steps

```
START
  ↓
[1] Student browses courses
  ↓
[2] Student filters by city, category, date
  ↓
[3] Student views course details
  ↓
Decision: Interested?
  ↓ No → END
  ↓ Yes
[4] Student views trainer profile
  ↓
Decision: Satisfied with trainer?
  ↓ No → Return to [1]
  ↓ Yes
[5] Student submits registration request
  ├─ Input: Name, email, phone, preferred city, dates
  ├─ Validation: Email format, phone format
  └─ Store in database
  ↓
[6] System sends confirmation email to student
  ↓
[7] System notifies trainer of new request
  ↓
[8] Student dashboard updated with "Pending" status
  ↓
END (Wait for trainer to schedule course)
```

### Business Rules
- **BR-SE-01:** Students must verify email before registration
- **BR-SE-02:** Minimum age requirement: 16 years
- **BR-SE-03:** Student can register for maximum 5 courses simultaneously
- **BR-SE-04:** Registration expires after 30 days if course not scheduled

### Exception Handling
- **Exception 1:** Duplicate registration → Show error, offer to view existing request
- **Exception 2:** Course reached capacity → Add to waitlist, notify when available
- **Exception 3:** Invalid email → Request correction before proceeding

---

## Process Flow 2: Trainer Hall Booking

### Overview
Trainer reviews student demand, searches for venues, and books training halls.

### Process Steps

```
START (Trainer logged in)
  ↓
[1] Trainer views dashboard
  ├─ Display: Student requests grouped by city/course
  ├─ Metrics: Total interested students per location
  └─ Visual: Demand heat map
  ↓
[2] Trainer selects city with sufficient demand
  ↓
Decision: Enough students to proceed? (Min threshold: 5)
  ↓ No → Notify trainer, suggest promotion
  ↓ Yes
[3] Trainer searches training halls in selected city
  ↓
[4] System displays available halls
  ├─ Filter options: capacity, price, amenities
  ├─ Sort by: price, rating, distance
  └─ Show: photos, features, availability calendar
  ↓
[5] Trainer selects preferred hall
  ↓
[6] Trainer views availability calendar
  ↓
[7] Trainer selects date/time slots
  ↓
[8] System calculates pricing
  ├─ Base hall rate
  ├─ + Selected amenities (projector, catering, etc.)
  ├─ + Duration multiplier
  └─ = Total estimated cost
  ↓
[9] Trainer reviews booking summary
  ↓
Decision: Confirm booking?
  ↓ No → Return to [3]
  ↓ Yes
[10] Trainer submits booking request
  ├─ Input: Course details, student count, special requests
  └─ Store in database (Status: Pending)
  ↓
[11] System sends notification to training center
  ↓
[12] System sends confirmation to trainer
  ↓
[13] Trainer dashboard updated (Status: Awaiting approval)
  ↓
END (Wait for training center approval)
```

### Business Rules
- **BR-TB-01:** Minimum booking duration: 2 hours
- **BR-TB-02:** Maximum booking duration per day: 10 hours
- **BR-TB-03:** Bookings must be made minimum 7 days in advance
- **BR-TB-04:** Trainer can have maximum 3 pending bookings simultaneously
- **BR-TB-05:** Cancellation allowed up to 48 hours before scheduled date

### Data Flow
```
INPUT: Trainer_ID, City, Date_Range, Student_Count
  ↓
PROCESS: Query available halls matching criteria
  ↓
OUTPUT: List of halls with availability and pricing
  ↓
INPUT: Hall_ID, Selected_Date, Duration, Amenities[]
  ↓
PROCESS: Calculate total cost, check conflicts
  ↓
OUTPUT: Booking confirmation (Pending status)
```

---

## Process Flow 3: Training Center Approval

### Overview
Training center reviews booking requests and approves or rejects them.

### Process Steps

```
START (Notification received)
  ↓
[1] Training Center Manager opens dashboard
  ↓
[2] System displays pending booking requests
  ├─ Sort by: date submitted, course date, priority
  └─ Highlight: Urgent requests (course starting soon)
  ↓
[3] Manager selects booking request
  ↓
[4] System displays full request details
  ├─ Trainer info: name, rating, past bookings
  ├─ Course details: type, duration, student count
  ├─ Requested hall: name, capacity, amenities
  ├─ Dates/times requested
  └─ Special requests/notes
  ↓
[5] Manager checks internal calendar
  ↓
Decision: Hall available for requested dates?
  ↓ No → Go to [11]
  ↓ Yes
[6] Decision: Trainer meets requirements?
  ├─ Check: Minimum rating threshold (>3.5 stars)
  ├─ Check: No past violations
  └─ Check: Payment history
  ↓ No → Go to [11]
  ↓ Yes
[7] Manager reviews pricing and amenities
  ↓
[8] Decision: Approve booking?
  ↓ No → Go to [11]
  ↓ Yes
[9] Manager clicks "Approve"
  ├─ System marks booking as "Approved"
  ├─ Calendar updated automatically
  └─ Hall blocked for selected dates
  ↓
[10] System sends notifications
  ├─ Trainer: "Booking approved" with details
  ├─ Students: "Course scheduled" with venue info
  └─ Admin: Booking confirmed for commission tracking
  ↓
[12] Booking locked and confirmed
  ↓
END (Proceed to payment collection)

[11] REJECTION PATH
  ↓
Manager clicks "Reject" and provides reason
  ├─ Reason required: dropdown + optional text
  └─ Options: Not available, Trainer issue, Capacity concerns
  ↓
System sends rejection notification to trainer
  ├─ Include reason
  └─ Suggest alternative dates/halls if available
  ↓
Trainer can modify and resubmit
  ↓
END
```

### Business Rules
- **BR-TC-01:** Approval decision must be made within 48 hours
- **BR-TC-02:** Automatic approval for verified trainers (5+ past bookings, 4.5+ rating)
- **BR-TC-03:** Training center can set blackout dates up to 90 days in advance
- **BR-TC-04:** Rejection reasons must be documented
- **BR-TC-05:** Same hall cannot be double-booked (system enforces)

### Decision Matrix

| Criteria | Weight | Pass Threshold |
|----------|--------|----------------|
| Trainer Rating | 30% | ≥ 3.5 stars |
| Payment History | 25% | No defaults |
| Booking Lead Time | 20% | ≥ 7 days |
| Student Count vs Capacity | 15% | ≤ 90% capacity |
| Past Cancellations | 10% | ≤ 2 in last 6 months |

**Auto-Approval Score:** ≥ 85%  
**Manual Review:** 60-84%  
**Auto-Reject:** < 60%

---

## Process Flow 4: Payment & Commission Distribution

### Overview
End-to-end payment processing from student to platform, trainer, and training center.

### Process Steps

```
START (After booking approval)
  ↓
[1] Student receives "Course Confirmed" notification
  ├─ Email with payment link
  ├─ SMS reminder
  └─ In-app notification
  ↓
[2] Student clicks "Pay Now"
  ↓
[3] System displays payment page
  ├─ Course details and total amount
  ├─ Breakdown: Course fee + Venue fee + Platform fee
  └─ Available payment methods
  ↓
[4] Student selects payment method
  ├─ Option A: Credit/Debit Card
  ├─ Option B: Digital Wallet
  └─ Option C: Bank Transfer
  ↓
[5] Student enters payment details
  ↓
[6] System validates payment information
  ↓
Decision: Validation successful?
  ↓ No → Show error, allow retry (max 3 attempts)
  ↓ Yes
[7] Payment gateway processes transaction
  ↓
Decision: Payment successful?
  ↓ No → Go to [15]
  ↓ Yes
[8] Platform holds funds in escrow
  ├─ Total amount received
  ├─ Status: Held pending course completion
  └─ Timestamp recorded
  ↓
[9] System sends payment confirmation
  ├─ To student: Receipt with transaction ID
  ├─ To trainer: Payment received, awaiting completion
  └─ To training center: Payment secured
  ↓
[10] Student enrollment finalized (Status: Paid)
  ↓
[11] Course date arrives, training conducted
  ↓
[12] System waits 48 hours post-course
  ├─ Grace period for dispute resolution
  └─ Student can request refund if course not delivered
  ↓
Decision: Any disputes raised?
  ↓ Yes → Go to [16]
  ↓ No
[13] System releases funds from escrow
  ↓
[14] Payment distribution calculated
  ├─ Trainer receives: Course fee - Platform commission
  ├─ Training Center receives: Venue rental fee
  ├─ Platform receives: Commission (%)
  └─ All parties notified
  ↓
END (Transaction complete)

[15] PAYMENT FAILURE PATH
  ↓
System logs failure reason
  ├─ Insufficient funds
  ├─ Card declined
  ├─ Gateway timeout
  └─ Fraud detection triggered
  ↓
Student notified with retry option
  ↓
Booking status: "Payment Pending" (48-hour hold)
  ↓
If not paid within 48 hours → Booking cancelled
  ↓
END

[16] DISPUTE PATH
  ↓
Student raises dispute
  ├─ Reason: Course not delivered / Quality issues
  └─ Evidence: Photos, documents
  ↓
Funds remain in escrow
  ↓
Platform admin reviews dispute
  ├─ Contact all parties
  ├─ Review evidence
  └─ Make ruling within 7 days
  ↓
Decision: Refund approved?
  ↓ Yes → Full/partial refund to student
  ↓ No → Release funds as per [14]
  ↓
END
```

### Business Rules
- **BR-PY-01:** Platform commission: 10% of course fee
- **BR-PY-02:** Payment must be completed 24 hours before course start
- **BR-PY-03:** Refund policy: 100% refund if cancelled 7+ days before, 50% if 3-6 days, 0% if <3 days
- **BR-PY-04:** Escrow hold period: 48 hours after course completion
- **BR-PY-05:** Dispute window: 7 days from course date

### Payment Flow Diagram

```
┌─────────┐
│ Student │
└────┬────┘
     │ $100 (example)
     ↓
┌────────────────┐
│ Payment Gateway │ (Stripe/PayPal)
└────┬───────────┘
     │ $100 received
     ↓
┌─────────────┐
│   ESCROW    │ Holds funds 48h post-course
└──────┬──────┘
       │
       │ Distribution after 48h:
       ├─→ Trainer: $75 (75%)
       ├─→ Training Center: $15 (15%)
       └─→ Platform: $10 (10% commission)
```

---

## Process Flow 5: Course Completion & Rating

### Overview
Post-course feedback collection and reputation management.

### Process Steps

```
START (Course end date + 2 hours)
  ↓
[1] System triggers post-course workflow
  ↓
[2] Send feedback request to student
  ├─ Email: "How was your course?"
  ├─ In-app notification
  └─ Include direct rating link
  ↓
[3] Student clicks feedback link
  ↓
[4] Rating form displayed
  ├─ Rate course: 1-5 stars
  ├─ Rate trainer: 1-5 stars
  ├─ Rate venue: 1-5 stars
  └─ Written review: 50-500 characters
  ↓
[5] Student submits rating
  ↓
[6] System validates submission
  ├─ Check: All required fields filled
  ├─ Check: No profanity in review
  └─ Check: Student actually attended (verify payment)
  ↓
Decision: Validation passed?
  ↓ No → Show errors, allow correction
  ↓ Yes
[7] Rating enters moderation queue
  ↓
[8] System performs automated checks
  ├─ Sentiment analysis (flag extreme negativity)
  ├─ Spam detection
  └─ Duplicate review check
  ↓
Decision: Auto-approve eligible?
  ↓ Yes → Go to [10]
  ↓ No (flagged for manual review)
[9] Admin reviews flagged rating
  ↓
Decision: Approve?
  ↓ No → Reject with reason to student
  ↓ Yes
[10] Rating published
  ├─ Visible on course page
  ├─ Included in trainer profile
  └─ Included in venue profile
  ↓
[11] Update aggregate ratings
  ├─ Recalculate trainer average rating
  ├─ Recalculate venue average rating
  └─ Update course rating
  ↓
[12] Notify rated parties
  ├─ Trainer: "You received a new rating"
  ├─ Training Center: "Your venue was rated"
  └─ Trainer can respond (optional)
  ↓
[13] If rating < 3 stars → Trigger quality review
  ├─ Flag for admin attention
  ├─ Reach out to student for details
  └─ Consider remediation actions
  ↓
END
```

### Business Rules
- **BR-RT-01:** Only verified course attendees can rate
- **BR-RT-02:** Ratings can be submitted up to 30 days after course
- **BR-RT-03:** Students can edit ratings within 7 days
- **BR-RT-04:** Trainers receive low-rating alert if avg drops below 3.5
- **BR-RT-05:** Consecutive low ratings (3+ below 3 stars) trigger investigation

### Rating Impact Matrix

| Average Rating | Visibility Impact | Actions |
|---------------|-------------------|---------|
| 4.5 - 5.0 | Featured "Top Rated" badge | None |
| 4.0 - 4.4 | Normal visibility | None |
| 3.5 - 3.9 | Normal visibility | Improvement suggestions sent |
| 3.0 - 3.4 | Reduced visibility | Warning issued, improvement required |
| < 3.0 | Hidden from search | Account suspended, review required |

---

## Integration Points Summary

### External Systems

**Payment Gateway (Stripe/PayPal)**
- Trigger: Student clicks "Pay Now"
- Data sent: Amount, currency, student_id, booking_id
- Data received: Transaction_id, status, timestamp
- Webhook: Payment confirmation

**Email Service (SendGrid)**
- Trigger: Multiple (registration, approval, payment, etc.)
- Data sent: Recipient, template_id, personalization_data
- Rate limit: 100 emails/hour per user

**SMS Service (Twilio)**
- Trigger: Critical notifications only
- Data sent: Phone number, message text
- Character limit: 160 characters
- Rate limit: 10 SMS/hour per user

**Calendar API (Google Calendar/Outlook)**
- Trigger: Booking confirmed
- Data sent: Event details, attendees, location
- Sync: Bidirectional (platform ↔ external calendar)

---

## Error Handling & Recovery

### Common Error Scenarios

**E1: Payment Gateway Timeout**
```
Detection: No response after 30 seconds
Action: Show "Processing..." message, retry up to 3 times
Recovery: Allow student to check status later, avoid double-charging
```

**E2: Email Delivery Failure**
```
Detection: Bounce notification from email service
Action: Retry 3 times with exponential backoff
Recovery: Flag user to update email, show in-app notification instead
```

**E3: Double Booking Conflict**
```
Detection: Simultaneous booking attempts for same hall/time
Action: Database-level locking, first-come-first-served
Recovery: Second attempt gets "No longer available" message
```

**E4: Payment Held in Limbo**
```
Detection: Payment success but booking not confirmed
Action: Admin notification for manual review
Recovery: Verify with gateway, manual booking confirmation
```

---

## Performance Considerations

### High-Traffic Scenarios

**Scenario 1: Flash Course Registration**
- Expected: 1,000 students trying to register simultaneously
- Mitigation: Queue system, rate limiting, caching

**Scenario 2: Payment Processing Peak**
- Expected: 200+ concurrent payment attempts
- Mitigation: Multiple payment processor accounts, failover

**Scenario 3: Database Queries**
- Expected: Complex joins for booking availability
- Mitigation: Indexed queries, read replicas, Redis caching

---

## Workflow State Machines

### Booking Status States

```
[DRAFT] → Student exploring, not submitted
    ↓
[REQUESTED] → Student submitted interest
    ↓
[SCHEDULED] → Trainer booked hall, awaiting approval
    ↓
[APPROVED] → Training center approved booking
    ↓
[PAYMENT_PENDING] → Awaiting student payment
    ↓
[PAID] → Payment successful, course confirmed
    ↓
[COMPLETED] → Course finished
    ↓
[RATED] → Student provided feedback
    ↓
[CLOSED] → Transaction finalized

Alternative paths:
[REQUESTED] → [EXPIRED] → (30 days no activity)
[SCHEDULED] → [REJECTED] → (Training center declined)
[PAYMENT_PENDING] → [CANCELLED] → (Payment timeout)
[PAID] → [REFUNDED] → (Course cancelled or dispute)
```

---

## Compliance & Audit Trail

### Tracked Events
- User login/logout (IP address, device)
- All booking state changes (who, when, why)
- Payment transactions (full audit trail)
- Data modifications (before/after values)
- Admin actions (user management, content moderation)

### Retention Policy
- Transaction records: 7 years (legal requirement)
- User activity logs: 2 years
- Communication logs: 1 year
- Deleted account data: Purged after 90 days