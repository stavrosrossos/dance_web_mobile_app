# Latin Dance School - Interaction Design

## Core Interactive Components

### 1. Class Schedule & Booking System
**Location**: classes.html
**Functionality**: 
- Interactive weekly calendar grid showing all available classes
- Filter by dance style (Salsa, Bachata, Merengue, Cha-cha, Tango, etc.)
- Filter by difficulty level (Beginner, Intermediate, Advanced)
- Filter by teacher
- Real-time availability display (spots remaining)
- One-click booking with instant confirmation
- Waitlist functionality for full classes
- Personal schedule view showing booked classes

**User Flow**: 
1. User views weekly schedule grid
2. Applies filters to find desired classes
3. Clicks on class card to see details (time, teacher, level, description)
4. Books with single click
5. Receives desktop notification confirmation
6. Class appears in personal dashboard

### 2. Teacher Profile Explorer
**Location**: teachers.html
**Functionality**:
- Interactive teacher cards with hover effects revealing specialties
- Detailed bio modal with dance history, achievements, teaching style
- Video preview of each teacher dancing
- Student reviews and ratings system
- Direct booking for private lessons
- Teacher availability calendar
- Social media integration

**User Flow**:
1. User browses teacher grid with profile photos
2. Hovers over cards to see quick specialties
3. Clicks to open detailed profile
4. Views dance videos and reads bio
5. Books private lesson through availability calendar
6. Leaves review after taking classes

### 3. Personal Dashboard
**Location**: dashboard.html
**Functionality**:
- Progress tracking for different dance styles
- Achievement badges system
- Class history and upcoming bookings
- Notification center for class reminders
- Personal goals setting and tracking
- Social features - dance partner finder
- Payment history and membership status
- Favorite teachers and class recommendations

**User Flow**:
1. User logs in to see personalized dashboard
2. Views upcoming classes and receives notifications
3. Tracks progress across different dance styles
4. Sets new learning goals
5. Connects with potential dance partners
6. Manages account settings and preferences

### 4. Event Calendar & Registration
**Location**: index.html (embedded widget) + dedicated events section
**Functionality**:
- Interactive calendar showing dance events, socials, workshops
- Event registration with payment processing
- Social sharing for events
- RSVP tracking for social dance events
- Workshop prerequisites checking
- Event photo galleries
- Recurring event management

**User Flow**:
1. User browses event calendar
2. Filters by event type (workshop, social, performance)
3. Registers for events with one-click
4. Shares events on social media
5. Receives reminders and updates
6. Posts photos from attended events

## Desktop Notifications System
- Class reminder notifications (1 hour before)
- New class availability alerts
- Event registration confirmations
- Teacher substitution notifications
- Social dance event reminders
- Achievement unlock notifications
- Friend activity updates

## Multi-turn Interaction Loops
1. **Class Discovery → Booking → Attendance → Review → Recommendation**
2. **Teacher Exploration → Booking → Feedback → Follow-up Classes**
3. **Goal Setting → Progress Tracking → Achievement → New Goals**
4. **Event Discovery → Registration → Attendance → Photo Sharing → Social Connection**

## Data Persistence
- User preferences and booking history
- Teacher ratings and reviews
- Class attendance tracking
- Achievement progress
- Notification settings
- Social connections and messages
