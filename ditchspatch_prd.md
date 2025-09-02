# Ditchspatch - Product Requirements Document

## 1. Elevator Pitch

Ditchspatch is a mobile-first application that modernizes irrigation district operations by enabling clear, timely coordination between irrigators and district staff. It provides real-time visibility into water delivery, infrastructure maintenance, and reservoir status, streamlining communication, optimizing resource use, and improving transparency. Built with a simple western-themed UI, Ditchspatch empowers irrigators to manage their water needs while giving staff the tools to operate more efficiently.

## 2. Who is this app for

- **Irrigators**: Individuals or land managers who request and track water delivery, monitor usage and infrastructure, and communicate with staff.
- **Ditch Riders**: Field workers responsible for fulfilling and updating water order statuses.
- **Maintenance Workers**: Staff responsible for addressing infrastructure issues and updating request queues.
- **District Managers**: Supervisors who oversee the entire system, manage resource distribution, and generate operational reports.
- **Division Supervisors**: Staff assigned to oversee operations within specific sub-districts.

## 3. Functional Requirements

- **Authentication & Roles**
  - Secure login with role-based permissions: Irrigator, Ditch Rider, Maintenance, Manager, Division Supervisor.

- **Water Order Management**
  - Submit water requests (on/off) and track status: Ordered, Accepted, Fulfilled, Shut Off.
  - Display current water quota, usage to date, and remaining balance.
  - Real-time visibility into order fulfillment and delivery activity.
  - Show current ditch/flow conditions and who is actively using water.

- **Maintenance Requests**
  - Allow submission of infrastructure issues with location and notes.
  - Provide request status, priority, and estimated resolution.

- **Messaging**
  - In-app messaging between irrigators and ditch riders.
  - Message threads associated with specific requests or orders.

- **Divisional Grouping**
  - Organize users, orders, and views by irrigation district division.
  - Scoped access based on user role and division.

- **Reservoir Monitoring**
  - Show current levels of key reservoirs and associated status indicators.
  - Future: Add predictive tools based on snowpack and forecasted inflows to anticipate reservoir status and quota availability.

- **Notifications**
  - Push or in-app notifications for changes to order status, maintenance, and messages.

- **Reporting & Historical Access**
  - Historical view of water usage, system status, and request logs at any point in time.
  - Generate reports by division, date, user, or system component.

- **Dashboards**
  - Ditch Rider: Manage order queue with real-time update tools.
  - Maintenance: Prioritize and update job queue.
  - Manager: Monitor all operations and generate data exports.
  - Division: Scoped dashboards by sub-district.

- **Offline Functionality**
  - Full core functionality while offline, with data syncing when reconnected.

- **Cross-Platform Access**
  - Mobile-first design with desktop views optimized for reporting and operations oversight.

## 4. User Stories

### Irrigator
- As an irrigator, I want to request water and view its delivery timeline.
- As an irrigator, I want to track my water usage against my quota.
- As an irrigator, I want to see reservoir levels and system-wide water availability.
- As an irrigator, I want to message ditch riders about order details or issues.
- As an irrigator, I want to view historical data for past orders and usage.

### Ditch Rider
- As a ditch rider, I want to view and manage pending and active water orders.
- As a ditch rider, I want to update order statuses from the field, even offline.
- As a ditch rider, I want to message irrigators directly within the app.

### Maintenance Worker
- As maintenance, I want to manage job requests by priority and geography.
- As maintenance, I want to provide status updates and completion estimates.

### Manager / Division Supervisor
- As a manager, I want to see real-time operations across the district.
- As a manager, I want to monitor reservoir status and anticipate quota adjustments.
- As a manager, I want to generate reports and view past operational history.

## 5. User Interface

- **Theme**: Western-style design, clean layout, low cognitive load.
- **Navigation (Mobile)**:
  - Tabs: Home, Orders, Status, Messages, Account.
- **Key Views**:
  - *Orders*: Request forms and active request tracker.
  - *Status*: Real-time map or list of ditch status, reservoir levels, and water usage.
  - *Messages*: Threaded communication between roles.
  - *Reports* (desktop): Filters for division, date, request type, usage totals.
- **Reservoir UI**:
  - Visual gauge of current level, compared to capacity.
  - Future: Overlay predictions based on snowpack and historical inflow data.
- **Offline Handling**:
  - Save requests, messages, and updates while disconnected; sync on reconnection.

---