# Non-Functional Requirements

## 1. Overview

The system aims to explore the design and implementation of a distributed ticket booking platform.

The primary focus is on consistency, availability, scalability, concurrency, reliability, and fault tolerance.

These requirements describe the desired system properties. Specific workload assumptions and measurable performance targets may be established later during architecture design and validation.

## 2. Non-Functional Requirements

### 2.1 Consistency

- The system must maintain strong consistency for seat reservations and booking confirmation.
- A seat must never be successfully confirmed for multiple customers.
- Multi-seat reservations must be atomic.
- The system must maintain correct payment and booking states, even when operations involve multiple services.
- Eventual consistency may be used for operations where immediate consistency is not essential.

### 2.2 Availability

- The system should provide high availability, particularly for event browsing and booking operations.
- Individual service or component failures should not unnecessarily make the entire system unavailable.
- The architecture should consider the trade-offs between availability and consistency during network partitions.

### 2.3 Scalability

- The system should support horizontal scaling.
- It should handle traffic spikes when popular events become available for booking.
- The architecture should accommodate uneven traffic distribution, where some events receive significantly more traffic than others.

### 2.4 Concurrency

- The system must handle concurrent reservation attempts for the same seats.
- Concurrent operations must not result in double booking or partial reservations.
- The system should remain correct under high contention for popular events and seats.

### 2.5 Reliability

- Successful payments must eventually result in confirmed bookings and issued tickets.
- Temporary failures in downstream operations must not cause customers to be charged multiple times.
- The system must preserve correct operation states and support recovery from interrupted workflows.

### 2.6 Fault Tolerance

- The system should handle service failures, network failures, timeouts, and unavailable external dependencies gracefully.
- Temporary failures should not result in inconsistent booking or payment states.
- The architecture should support retries and recovery mechanisms where appropriate.

### 2.7 Performance

- Event browsing and booking operations should provide responsive user experiences.
- The 95th percentile (p95) latency will be used as the primary latency metric.
- Performance should be evaluated under normal workloads and traffic spikes.

### 2.8 Data Durability

- Confirmed bookings and payment records must not be lost.
- The system should preserve important business data across service restarts and recoverable failures.

### 2.9 Maintainability

- Services should have clear responsibilities and well-defined boundaries.
- Each service should own its data and expose appropriate interfaces to other services.
- Services should be independently maintainable and deployable.

## 3. Workload and Validation

Specific workload assumptions, throughput targets, and latency thresholds are not finalized at this stage.

They will be established when needed to support architecture decisions and performance evaluation.

The system should be validated through:

- Functional and integration testing.
- Concurrency testing for seat reservations.
- Failure scenario testing.
- Load and performance testing.

## 4. Scope and Trade-offs

These requirements describe design goals rather than guarantees that the initial implementation will immediately satisfy.

The architecture should explicitly address trade-offs, particularly:

- Strong consistency versus availability.
- Synchronous versus asynchronous communication.
- Reliability versus implementation complexity.
- Scalability versus operational complexity.

Detailed disaster recovery targets, including Recovery Time Objective (RTO) and Recovery Point Objective (RPO), are outside the initial project scope.
