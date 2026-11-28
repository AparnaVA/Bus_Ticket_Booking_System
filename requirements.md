# Bus Ticket Booking System – Project Requirements

## 1. Project Overview

Develop a web-based Bus Ticket Booking System that allows customers to search for buses based on their travel route and date, view available buses and fares, select seats, enter passenger details, and proceed to the payment step.

The application will have two roles:

- **Admin:** Manages buses, routes, schedules, seat configurations, fares, and booking records.
- **Customer:** Searches for buses, selects seats, enters passenger information, and creates a booking up to the payment stage.

### Technology Stack

- **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA, REST APIs
- **Frontend:** Angular standalone application
- **Database:** MySQL
- **Authentication:** JWT-based authentication
- **API communication:** REST APIs using JSON

Payment gateway integration is excluded from the current scope.

---

## 2. User Roles

### 2.1 Admin

Admin must be able to:

- Log in securely.
- Create, update, view, and deactivate buses.
- Create, update, view, and deactivate routes.
- Configure boarding and dropping points.
- Create bus schedules for specific travel dates.
- Assign buses to routes and schedules.
- Configure fares for each scheduled trip.
- Configure seat layouts and seat types.
- View all bookings.
- View booking details, passenger details, selected seats, and booking status.

### 2.2 Customer

Customer must be able to:

- Register an account.
- Log in and log out.
- Search buses by source, destination, and journey date.
- View available buses and their details.
- View departure time, arrival time, duration, bus type, fare, and available seats.
- Select one or more available seats.
- Enter passenger details for each selected seat.
- Review booking details before proceeding.
- Create a booking and proceed to the payment page.
- View their booking history and booking details.

---

## 3. Admin Module

### 3.1 Bus Management

Admin can manage buses with the following information:

- Bus name
- Bus registration number (unique)
- Bus type (AC, Non-AC, Sleeper, Seater, etc.)
- Total seat count
- Seat layout
- Active/inactive status

Each bus must have a configurable seat layout. Seats must have unique seat numbers and seat types, such as Seater, Sleeper, Upper Berth, or Lower Berth, depending on the bus configuration.

Admin must be able to activate or deactivate buses.

A bus that is already assigned to an active schedule must not be deleted in a way that affects existing bookings.

### 3.2 Route Management

Admin can create and manage routes.

Each route must contain:

- Route name
- Source city
- Destination city
- Intermediate stops (optional)
- Boarding points
- Dropping points
- Route distance (optional)

Routes can be activated or deactivated.

### 3.3 Schedule Management

Admin can create bus trips for specific dates.

Each schedule must contain:

- Bus
- Route
- Journey date
- Departure time
- Arrival time
- Boarding and dropping points
- Base fare
- Seat availability
- Schedule status

A bus can operate on multiple dates and routes, provided schedules do not overlap for the same bus.

Admin can view, edit, and deactivate schedules.

Schedules with existing bookings must not be deleted without handling those bookings appropriately.

### 3.4 Fare Management

Admin can set fares for each scheduled trip.

Fare configuration must support:

- Base fare for the trip
- Different fares for different seat types, if applicable
- Fare calculation based on selected seats

The fare displayed to the customer must be calculated by the backend.

The customer must not be allowed to modify the fare from the frontend.

---

## 4. Customer Module

### 4.1 Registration and Login

Customers can register using:

- Name
- Email address (unique)
- Phone number
- Password

Customers must log in to proceed with booking.

Passwords must be stored securely using hashing.

The application must validate registration and login inputs and provide appropriate error messages.

### 4.2 Bus Search

Customers must be able to search buses using:

- Source
- Destination
- Journey date

The system must display buses matching the selected route and travel date.

Search results must include:

- Bus name and type
- Departure time
- Arrival time
- Journey duration
- Boarding points
- Dropping points
- Total seats
- Available seats
- Fare
- View/select seats action

Only active schedules with bookable seats should be displayed.

### 4.3 Bus Details and Seat Selection

Customers can view the selected bus schedule and its seat layout.

The seat layout must visually distinguish:

- Available seats
- Temporarily reserved seats
- Booked seats
- Seats selected by the current customer

Customers can select multiple available seats.

Customers must not be able to select unavailable or booked seats.

The system must validate seat availability again on the backend when the customer proceeds to booking to prevent duplicate bookings.

### 4.4 Passenger Details

For every selected seat, the customer must enter passenger details:

- Passenger name
- Age
- Gender

One passenger must be assigned to each selected seat.

The number of passenger details entered must match the number of selected seats.

### 4.5 Booking Summary

Before proceeding to payment, the customer must be shown a booking summary containing:

- Bus name and type
- Source and destination
- Journey date
- Departure and arrival time
- Boarding point
- Dropping point
- Selected seat numbers
- Passenger details
- Fare per seat
- Total fare

The total fare must be calculated and validated by the backend.

The customer must be able to go back and modify seat selections or passenger details before confirming the booking.

### 4.6 Booking Creation

When the customer confirms the booking summary:

- The backend must revalidate schedule status and seat availability.
- The backend must calculate the total fare.
- A unique booking reference must be generated.
- The booking must be saved in the database.
- The booking must be assigned an initial status of **PENDING_PAYMENT**.
- The selected seats must be temporarily reserved to prevent other customers from booking them.
- The customer must be redirected to the payment placeholder page.

Temporary seat reservation should expire after 10 minutes if payment has not been completed. Expired reservations must release the seats back to availability.

### 4.7 Payment Placeholder

Actual payment processing is not required.

The payment page must display:

- Booking reference
- Booking summary
- Total amount payable
- Payment status (Pending)
- A placeholder message indicating that payment integration is not yet available

No real payment transaction, payment gateway, card details, or UPI processing must be implemented.

The booking must not be marked as paid or as a final confirmed ticket without a successful payment process.

### 4.8 Booking History

Customers can view their bookings.

Each booking record must display:

- Booking reference
- Bus details
- Route
- Journey date
- Seat numbers
- Total fare
- Booking status
- Booking date

Customers must only be able to view their own bookings.

---

## 4.9 Ticket Cancellation

Customers must be able to cancel their bookings from the **My Bookings** page.

### Customer cancellation features

- View booking details and current booking status.
- Cancel an entire booking or selected seats from a multi-seat booking.
- Cancellation must be allowed only for eligible bookings.
- Customer must see a cancellation confirmation message before proceeding.
- Once cancellation is completed, cancelled seats must become available for other customers.
- Cancelled bookings must remain stored in the database for record-keeping.
- Customers must not be able to cancel bookings belonging to other users.

### Cancellation rules

1. Customers can cancel a booking only before the scheduled departure time.
2. Customers can cancel the entire booking or individual seats.
3. When individual seats are cancelled, the remaining seats in the booking must remain active.
4. When all seats are cancelled, the booking status must become CANCELLED.
5. Cancelled seats must be released and become available immediately.
6. Cancellation must be processed on the backend with proper transactional handling.
7. The system must record the cancellation date and time.
8. Customers must be able to view cancellation details in their booking history.
9. Once a seat is cancelled, it cannot be restored to the same booking through the customer interface.
10. Admin must be able to view cancelled bookings and cancellation details.

### Cancellation status handling

- **PARTIALLY_CANCELLED:** Some seats in a multi-seat booking are cancelled, while other seats remain active.
- **CANCELLED:** All seats in the booking are cancelled.
- **PENDING_PAYMENT:** Booking is awaiting payment and has not been cancelled.
- **EXPIRED:** Booking expired because payment was not completed within the seat-hold period.

### Payment and refund handling

Since payment integration is not included in the current version:

- Customers can cancel pending-payment bookings.
- Cancelled bookings will not involve any actual refund processing.
- No refund gateway, refund transaction, or payment reversal will be implemented.
- Cancellation charges and refund calculations are not required in this version.
- The system should be designed in a way that allows refund functionality to be added after payment integration.

### Cancellation details to store

- Booking reference
- Customer ID
- Cancelled seat numbers
- Cancellation date and time
- Cancellation type (full or partial)
- Cancellation status
- Cancellation reason (optional)

## 5. Booking and Seat Statuses

### Seat Statuses

- **AVAILABLE:** Seat can be selected and booked.
- **HELD:** Seat is temporarily reserved during the booking process.
- **BOOKED:** Seat is unavailable because of a completed booking process.

### Booking Statuses

- **PENDING_PAYMENT:** Booking is created and awaiting payment.
- **EXPIRED:** Booking hold expired without payment.
- **CANCELLED:** Booking was cancelled (only if cancellation is implemented).

Since payment is not implemented, bookings created during this phase will remain in PENDING_PAYMENT until they expire or are handled through an admin process.

---

## 6. Business Rules

1. A bus registration number must be unique.
2. A route must have a valid source and destination, and they cannot be the same.
3. A schedule must reference an active bus and active route.
4. A bus must not have overlapping schedules.
5. Departure time must be earlier than arrival time, considering overnight trips where applicable.
6. A customer must be authenticated to book seats.
7. A customer can select multiple seats in a single booking.
8. Only available seats can be selected.
9. Passenger details must be provided for every selected seat.
10. Seat numbers must be unique within a bus.
11. Fares must be positive values.
12. Total fare must be calculated by the backend, not trusted from the frontend.
13. Seat availability must be revalidated during booking creation.
14. Two customers must not be able to book the same seat for the same scheduled trip.
15. Seat holds must expire after 10 minutes if payment is not completed.
16. Customers must not access other customers booking details.
17. Admin-only operations must be protected by role-based authorization.
18. Deactivated buses, routes, or schedules must not be available for new bookings.
19. Existing bookings must remain accessible even if the related bus or route is later deactivated.
20. Booking references must be unique.

---

## 7. Pages / Screens

### Admin

- Admin Login
- Admin Dashboard
- Bus List
- Add/Edit Bus
- Bus Seat Layout Configuration
- Route List
- Add/Edit Route
- Schedule List
- Add/Edit Schedule
- Fare Configuration
- Booking List
- Booking Details

### Customer

- Home / Bus Search
- Registration
- Login
- Bus Search Results
- Bus Details / Seat Selection
- Passenger Details
- Booking Summary
- Payment Placeholder
- My Bookings
- Booking Details
- Profile (optional)

---

## 8. Non-Functional Requirements

- The application must have a responsive UI for desktop, tablet, and mobile.
- REST APIs must follow a consistent response and error structure.
- Backend validation must be implemented for all critical inputs.
- Authentication and role-based authorization must be implemented.
- Passwords must be securely hashed.
- Database relationships must maintain data integrity.
- Concurrent booking requests must not result in duplicate seat bookings.
- The system must handle API failures gracefully.
- The frontend must display meaningful validation messages and loading states.
- Sensitive configuration must not be hardcoded.
- The application must maintain clear separation between controller, service, repository, and entity layers in Spring Boot.
- The Angular frontend must use standalone components and an organized service-based API architecture.

---

## 9. Out of Scope

The following features are excluded from the initial version:

- Payment gateway integration
- Actual payment processing
- UPI, card, wallet, or net banking payments
- Refund processing
- Automatic cancellation/refund policies
- SMS and email notifications
- Promotional coupons and discounts
- Ratings and reviews
- GPS-based live bus tracking
- Advanced analytics
- Multi-company/operator portal

---

## 10. Expected Booking Workflow

1. Customer registers or logs in.
2. Customer enters source, destination, and journey date.
3. System displays matching bus schedules.
4. Customer selects a bus.
5. System displays the seat layout and current availability.
6. Customer selects one or more seats.
7. Customer enters passenger details for each seat.
8. System displays booking summary and total fare.
9. Customer confirms the booking.
10. Backend validates seats and creates the booking.
11. Selected seats are held temporarily for 10 minutes.
12. Customer is redirected to the payment placeholder page.
13. Since payment is not implemented, the booking remains pending payment.
14. When the hold expires, the booking expires and the seats become available again.

**The system's primary goal is to complete the bus booking flow up to the payment stage, with proper bus administration, seat availability, fare calculation, and booking management.**