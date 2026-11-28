## Bus Ticket Booking System
A full-stack web application for searching buses, viewing seat availability, booking tickets, and managing cancellations. The system includes an Admin module for managing buses, routes, schedules, seat layouts, and fares, and a Customer module for booking and managing tickets.
Project status: Payment integration is not included. The booking flow is implemented up to the payment placeholder.

## Features

### Customer
- Register, log in, and log out
- Search buses by source, destination, and journey date
- View bus details, timings, fares, boarding/dropping points, and seat availability
- Select multiple seats
- Enter passenger details for each selected seat
- Review booking summary and total fare
- Create bookings with Pending Payment status
- View booking history and booking details
- Cancel an entire booking or selected seats (subject to cancellation rules)
- View cancellation information

### Admin
- Secure admin login
- Dashboard overview (bus, route, schedule, and booking counts)
- Add, view, update, and deactivate buses
- Configure bus seat layouts and seat types
- Add, view, update, and deactivate routes and stops
- Create and manage schedules/trips
- Configure fares per schedule (and optionally by seat type)
- View and search bookings
- View passenger, seat, and cancellation details

### Booking & Seat Management
- Seat availability is tracked per trip/schedule
- Temporary seat holds expire after 10 minutes
- Backend revalidates seat availability during booking
- Transactional booking/cancellation handling is designed to prevent duplicate seat allocation
- Cancelled seats are released for future bookings
- Partial cancellation is supported for multi-seat bookings

### Technology Stack
    Layer	                |               Technology
    Backend	                |               Java, Spring Boot
    Security	        |               Spring Security, JWT
    Persistence	        |               Spring Data JPA, Hibernate
    Database	        |               MySQL
    Frontend	        |               Angular Standalone
    API	                |               REST APIs, JSON


## User Roles
- Admin: Manages buses, seat layouts, routes, stops, schedules, fares, and booking records.
- Customer: Searches trips, selects seats, submits passenger details, books seats, views bookings, and cancels eligible seats.

## Booking Workflow
1. Customer registers or logs in.
2. Searches by source, destination, and journey date.
3. Selects a bus schedule from the results.
4. Selects available seats.
5. Seats are temporarily held for 10 minutes.
6. Enters passenger details for each selected seat.
7. Reviews booking details and fare.
8. Confirms booking.
9. Backend validates the hold and availability, calculates fare, and creates the booking.
10. Booking is created with PENDING_PAYMENT status.
11. Customer is directed to the payment placeholder.

## Cancellation Rules
- Cancellation is allowed before the scheduled departure time.
- Customers may cancel all seats or selected seats from a multi-seat booking.
- Partial cancellations leave the remaining seats active.
- When all seats are cancelled, the booking status becomes CANCELLED.
- A booking with some cancelled seats becomes PARTIALLY_CANCELLED.
- Cancelled seats are released immediately.
- Cancellation records are retained for history.
- Refund processing is not part of this version.

## Statuses

### Booking Status

    Status	                    |       Meaning
    PENDING_PAYMENT	            |       Booking is awaiting payment
    PARTIALLY_CANCELLED	    |       Some seats have been cancelled
    CANCELLED	            |       All seats in the booking have been cancelled
    EXPIRED	                    |       Booking/seat hold expired before payment
    CONFIRMED	            |       Reserved for a future payment-enabled version


## Seat Status

### Status	Meaning
    AVAILABLE	            |           Seat can be selected
    HELD	                    |           Seat is temporarily held
    BOOKED	                    |           Seat belongs to an active booking
    CANCELLED	            |           Seat cancellation is recorded; seat is released for availability


## Project Structure
The project is intended to be organized into separate backend and frontend applications:
bus-ticket-booking/
├── backend/       # Spring Boot REST API
└── frontend/      # Angular standalone application
The folder layout above is illustrative. Adjust it to match the actual repository structure.

## Getting Started
Setup instructions will be added as the backend and frontend implementation is completed.

## Prerequisites
    - Java (version compatible with the Spring Boot project)
    - Maven (or Maven Wrapper, if included)
    - Node.js and npm
    - Angular CLI (if required for local development)
    - MySQL

## Configuration
Configure the backend database connection and other environment-specific settings in the Spring Boot configuration (for example, application.properties or environment variables). Do not commit passwords, JWT secrets, or other credentials.

## Run the Backend
From the backend project directory, run the project using Maven:
    **./mvnw spring-boot:run**

On Windows, use:
   **mvnw.cmd spring-boot:run**

If Maven Wrapper is not included, use:
    **mvn spring-boot:run**
    
# Run the Frontend

From the frontend project directory:
    **npm install**
    **ng serve**
Open the local URL printed by Angular CLI in your browser.
These commands are starter instructions; confirm paths, profiles, ports, and environment variables against the implemented project.

## API and Security Notes
    - API requests and responses use JSON.
    - Authentication uses JWT.
    - Admin-only endpoints require the Admin role.
    - Customer booking endpoints require an authenticated Customer.
    - The backend validates data, permissions, fares, booking ownership, and seat availability.
    - Booking and cancellation operations should use transactional safeguards against concurrent requests.

## Future Enhancements
The following are outside the current implementation scope and may be added later:
    - Payment gateway integration (UPI, cards, wallets, net banking)
    - Refund handling
    - Cancellation fees and configurable cancellation policies
    - Email/SMS/WhatsApp notifications
    - Downloadable ticket (PDF)
    - Live bus tracking
    - Ratings and reviews
    - Coupons and discounts
    - Advanced analytics and reports
    - Multi-operator support
    - Dynamic pricing
    - Guest booking
    - Advanced booking between intermediate route stops
    - Recurring schedule creation
    - Customer profile editing and password change

## License
Add a license (such as MIT) if you intend to make this repository open source. Choose the license before publishing.

