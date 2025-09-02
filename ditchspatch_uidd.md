User Interface Description Document – Ditchspatch

Layout Structure
	•	Responsive Web App, mobile-first design using stacked layout
	•	Home screen is a vertically scrollable stack of interactive cards
	•	Role-based rendering: each user role sees a unique set of cards
	•	Global navigation bar with 5 core icons (Home, Orders, Tasks, Messages, Profile)
	•	All UI interactions designed to minimize depth (1–2 taps max)

Core Components

Irrigator View
	•	“Order Water” Card: Prominent action button, pre-filled field info
	•	“My Orders” Card: Status timeline of active and past orders
	•	“Request Maintenance” Card: Simple form with image upload and GPS tagging
	•	“Messages” Card: Chat log with ditch rider or manager for current season

Ditch Rider / Maintenance View
	•	“Today’s Tasks” Card: List of open tickets ordered by urgency
	•	“Task Detail” Card: Tap-to-expand task, includes photo, map, notes, buttons for “Start” and “Complete”
	•	“Navigation Card”: GPS directions to task site (external map integration)
	•	“Activity Log” Card: Visual feed of completed tasks and notes

Manager View
	•	“District Overview” Card: Live stats – water usage, pending orders, open tasks
	•	“Orders Log” Card: Tabular view with filters (division, date range)
	•	“Maintenance Map” Card: Displays issues spatially with severity markers
	•	“Reporting Tools” Card: Export buttons for quota data, logs, performance summaries

Interaction Patterns
	•	Tap-to-Expand Cards: Large touch targets; expand inline to show details or forms
	•	Role-Based Routing: Users only see relevant cards and actions
	•	Inline Messaging: Chat threads linked directly to orders or tasks
	•	GPS & Photo Integration: Riders and irrigators can submit visual evidence
	•	Offline Mode (MVP): Tasks, messages, and orders are cached until signal returns

Visual Design Elements & Color Scheme
	•	Primary Color: Forest Green #2F6E4D – used for nav bar, buttons
	•	Accent Color: Earth Brown #8B5E3C – used for card headers, maintenance alerts
	•	Status Chips:
	•	Ordered: Blue #2D9CDB
	•	Accepted: Yellow #F2C94C
	•	Fulfilled: Green #27AE60
	•	Shut Off: Gray #BDBDBD
	•	Cards: Rounded corners, subtle shadow, colored headers
	•	Icons: Feather or Lucide icons – simple, bold, familiar

Mobile, Web App, Desktop Considerations
	•	Mobile:
	•	Single column layout
	•	Sticky bottom nav
	•	Large buttons, minimal typing
	•	Web App:
	•	Center-aligned content with max width container
	•	Responsive breakpoints for cards to display side-by-side on tablets
	•	Desktop:
	•	Increased data density (especially for manager cards)
	•	Hover actions and tooltips

Typography
	•	Font Stack: system-ui, Roboto, Segoe UI, sans-serif
	•	Hierarchy:
	•	Headings: 20–28px
	•	Body text: 16px
	•	Status chips/buttons: 18px for mobile tap comfort
	•	Line Height: 1.4–1.6 for readability

Accessibility
	•	Color contrast meets WCAG 2.1 AA
	•	Text resizing supported with rem-based scaling
	•	ARIA roles applied to cards and nav elements
	•	Screen reader labels on all form fields and buttons
	•	Touch targets minimum 48x48px
	•	Keyboard navigation on all desktop views