# Functional Requirements

## 1. Project Overview

The Distributed Ticket Booking Platform allows customers to browse events, reserve seats, make payments, and receive tickets.

Administrators can create and publish events with predefined seating arrangements.

The project focuses on exploring distributed system challenges, particularly concurrent reservations, consistency, reliable payment processing, and service communication.

## 2. Actors

### Customer

A customer can register, log in, browse events, reserve seats, make payments, and access their tickets.

### Administrator

An administrator can create and manage events and publish them for customers.

### Payment Provider

An external payment provider processes customer payments and reports payment outcomes.

## 3. Functional Requirements

### 3.1 Authentication

- Customers can register and log in.
- Protected operations require authentication.
- Administrative operations require appropriate authorization.

### 3.2 Event Management

- Administrators can create events with basic information, including name, description, date, time, and venue.
- Administrators can generate event seats using a predefined seating template.
- Administrators can configure seat prices.
- Administrators can publish and unpublish events.
- Customers can browse published upcoming events and view event details.

### 3.3 Seat Availability

- Customers can view the seats available for an event.
- Each seat has a unique identifier and a price.
- The system must reflect changes in seat availability resulting from reservations and bookings.

### 3.4 Booking and Reservation

- Customers can select and reserve multiple seats in a single booking.
- A reservation temporarily holds all selected seats for 5 minutes.
- A reservation must be atomic: either all selected seats are successfully reserved or none are.
- The system must prevent multiple customers from successfully reserving the same seat.
- Customers can retry payment after a definitive payment failure while their original reservation remains valid.
- Retrying payment does not extend the original reservation period.

### 3.5 Payment Processing

- Customers can pay for their reservations through an external payment provider.
- A successful payment results in a confirmed booking.
- A definitive payment failure does not immediately release the reserved seats. They remain held until the original reservation expires.
- If the payment outcome is unknown, the system must resolve the outcome before releasing the reserved seats.
- The system must support payment idempotency to prevent duplicate payment processing.

**Assumption:** The selected payment provider supports idempotency keys and payment status queries.

### 3.6 Ticket Issuance

- Tickets are issued after successful payment and booking confirmation.
- Each confirmed seat receives a corresponding ticket.
- Customers can view and retrieve their tickets.
- Ticket issuance must be reliable. Temporary failures must not result in a customer being charged again.

### 3.7 Booking History

- Customers can view their upcoming and past bookings.
- Customers can access tickets associated with their confirmed bookings.

## 4. Out of Scope

The following features are intentionally excluded to keep the project focused on distributed systems and backend architecture:

- General admission tickets.
- Organizer-managed events.
- Complex venue management and custom seating layout editors.
- Advanced event search, filtering, and recommendations.
- Ticket scanning and event check-in.
- Booking cancellation and refunds.
- Social login.
- Advanced pricing rules and promotions.
- Notifications and marketing features.

## 5. Scope Principles

The project prioritizes engineering challenges over business feature completeness.

New features should only be introduced when they contribute meaningfully to the system design and learning objectives.
