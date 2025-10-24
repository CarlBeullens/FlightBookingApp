# FlightBookingApp - Project Overview

## Executive Summary

FlightBookingApp is a **microservices-based flight booking system** built with **.NET 8**, featuring an **event-driven architecture** using **Azure Service Bus** for asynchronous communication. The system demonstrates modern cloud-native patterns including resilience, distributed caching, observability, and containerized deployment.

---

## System Architecture

### Microservices Overview

| Service | Responsibility | Key Technologies |
|---------|---------------|------------------|
| **FlightService** | Flight inventory, availability, seat management | EF Core, Azure Service Bus, Amadeus API |
| **BookingService** | Booking lifecycle, passenger management | EF Core, Redis Cache, Polly Resilience |
| **PaymentService** | Payment processing and refunds | EF Core, Azure Service Bus |
| **AuthService** | Authentication and authorization | ASP.NET Identity, JWT |
| **Gateway** | API Gateway and routing | YARP Reverse Proxy |
| **SharedService** | Cross-cutting concerns | Logging, Telemetry, DTOs |

### Architecture Diagram (Conceptual)

```
┌─────────┐
│ Client  │
└────┬────┘
     │ (JWT Auth)
     ▼
┌────────────────┐
│  API Gateway   │ (YARP)
│  - Auth/Authz  │
│  - Routing     │
│  - Health Chk  │
└───┬────┬───┬───┘
    │    │   │
    ▼    ▼   ▼
┌──────┐ ┌─────────┐ ┌─────────┐ ┌────────┐
│Auth  │ │ Flight  │ │ Booking │ │Payment │
│Svc   │ │ Service │ │ Service │ │Service │
└──────┘ └────┬────┘ └────┬────┘ └───┬────┘
              │           │           │
              └───────┬───┴───────────┘
                      ▼
              ┌───────────────┐
              │ Azure Service │
              │     Bus       │
              │ (Event-Driven)│
              └───────────────┘
                      ▲
                      │
        ┌─────────────┼─────────────┐
        │             │             │
BookingCreated   BookingConfirmed  FlightCancelled
        │        BookingCancelled  RefundPayment
        │             │             │
        └─────────────┴─────────────┘

External: Redis Cache, Azure SQL, App Insights, Amadeus API
```

---

## Event-Driven Architecture (Key for Marchex!)

### Why Event-Driven?

Our system uses **Azure Service Bus** with a **publish-subscribe pattern** to achieve:
- **Loose coupling** between services
- **Asynchronous processing** for better scalability
- **Eventual consistency** across service boundaries
- **Resilience** through message durability and retry

### Event Flow Examples

#### **Booking Confirmation Flow:**
```
1. User calls BookingService.ConfirmBooking()
2. BookingService updates database → Status: Confirmed
3. BookingService publishes BookingConfirmedEvent → Azure Service Bus
4. FlightService handler consumes event
5. FlightService decrements available seats
6. BookingService invalidates flight cache
```

#### **Flight Cancellation Flow:**
```
1. Admin calls FlightService.CancelFlight()
2. FlightService updates database → Status: Cancelled
3. FlightService publishes FlightCancelledEvent → Azure Service Bus
4. BookingService handler consumes event
5. BookingService updates all confirmed bookings → Status: Pending
6. BookingService publishes RefundPaymentCommand for each booking
7. PaymentService processes refunds
```

### Event Catalog

| Event | Publisher | Consumer(s) | Queue Name | Payload |
|-------|-----------|-------------|------------|---------|
| **BookingCreatedEvent** | BookingService | PaymentService | `booking-created` | BookingId |
| **BookingConfirmedEvent** | BookingService | FlightService | `booking-confirmed` | BookingId, FlightId, Seats |
| **BookingCancelledEvent** | BookingService | FlightService | `booking-cancelled` | BookingId, FlightId, Seats |
| **FlightCancelledEvent** | FlightService | BookingService | `flight-cancelled` | FlightId |
| **RefundPaymentCommand** | BookingService | PaymentService | `booking-cancelled-refund-payment` | BookingId |

### Handler Implementation Pattern

All event handlers inherit from `BaseMessageHandler<TMessage>`:
- Registered as **HostedServices** (auto-start/stop with application)
- **Single concurrent processing** (MaxConcurrentCalls = 1)
- **Auto-complete** on successful processing
- **Structured error logging** for failures
- **JSON deserialization** of message payloads

---

## Technology Stack

### Core Framework
- **.NET 8** with C# 12 (latest features: records, pattern matching, primary constructors)
- **ASP.NET Core** for web APIs

### Data & Caching
- **Azure SQL Server** with **Entity Framework Core 8**
- **Redis** (StackExchange.Redis) for distributed caching
- **EF Core Migrations** for schema versioning

### Messaging & Integration
- **Azure Service Bus 7.19** - Event-driven messaging
- **Refit 8** - Type-safe HTTP clients (BookingService → FlightService)
- **Amadeus Travel API** - External flight/destination data

### Resilience & Performance
- **Polly 8.6** - Retry, timeout, circuit breaker patterns
- **Distributed caching** - Flight data cached in BookingService
- **SQL retry policies** - 5 retries with exponential backoff

### Observability
- **Serilog 9** - Structured logging
- **Azure Application Insights** - Telemetry and monitoring
- **OpenTelemetry** - Standardized instrumentation
- **Custom business metrics** - Booking counters with dimensions

### Security
- **JWT Bearer tokens** - Stateless authentication
- **ASP.NET Core Identity** - User/role management
- **API Key middleware** - Service-to-service auth

### API & Documentation
- **YARP 2.3** - Reverse proxy gateway
- **Swagger/OpenAPI** - API documentation
- **Scalar 2.2** - Modern API docs UI

### Validation
- **FluentValidation 11.11** - Declarative validation rules

### DevOps
- **Docker** - Multi-stage builds
- **GitHub Actions** - CI/CD pipelines
- **Azure Container Apps** - Managed container hosting

---

## Key Design Patterns

### 1. Result Pattern (Railway-Oriented Programming)
```csharp
public class Result<T>
{
    public T? Data { get; set; }
    public ValidationResult? ValidationResult { get; set; }
    public bool IsSuccess => ValidationResult?.IsValid ?? true;
}
```
- **Purpose**: Explicit error handling without exceptions
- **Benefits**: Clear success/failure paths, validation details embedded

### 2. Repository Pattern
- Abstraction over data access
- `IFlightRepository`, `IBookingRepository`, etc.
- Testable, decoupled from EF Core specifics

### 3. Service Layer Pattern
- Business logic isolated in service classes
- Controllers are thin, delegate to services
- Promotes testability and reusability

### 4. API Gateway Pattern
- **YARP Gateway** as single entry point
- Centralizes authentication, authorization, routing
- Health checks for all downstream services

### 5. Saga Pattern (Implicit)
- Booking cancellation triggers compensating actions
- FlightService restores seats
- PaymentService processes refunds
- Eventual consistency maintained

### 6. Cache-Aside Pattern
```csharp
// Check cache first
var cachedFlight = await _cacheService.GetAsync<FlightDto>(cacheKey);
if (cachedFlight != null) return cachedFlight;

// Cache miss - fetch from service
var flight = await _flightClient.GetFlightDetailsAsync(flightNumber);

// Populate cache
await _cacheService.SetAsync(cacheKey, flight, TimeSpan.FromMinutes(10));
```
- **Used in**: BookingService for flight details
- **Invalidation**: On booking confirmation or manual refresh

---

## Resilience Strategies

### Polly Resilience Pipeline

**BookingService → FlightService calls:**
```csharp
builder.Services.AddResiliencePipeline("flight-service-pipeline", builder =>
{
    builder
        .AddRetry(new RetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            Delay = TimeSpan.FromSeconds(2)
        })
        .AddTimeout(TimeSpan.FromSeconds(30));
});
```

**Database Operations:**
- SQL Server retry policy: 5 retries, 5-second max delay
- Handles transient connection failures

**Message Processing:**
- Azure Service Bus auto-retry with exponential backoff
- Dead-letter queue for failed messages

---

## Observability & Monitoring

### Structured Logging (Serilog)
- **Console**: Formatted output with timestamps
- **File**: Rolling logs per service (size-based)
- **Azure App Insights**: Critical logs sent to cloud
- **Contextual enrichment**: Service name, environment, custom properties

### Business Metrics
```csharp
// Custom metrics tracked
- bookings.created (counter with booking_id, flight_number, amount)
- bookings.confirmed (counter with booking_id)
- bookings.cancelled (counter with booking_id)
```
Uses `System.Diagnostics.Metrics` for vendor-agnostic telemetry.

### Health Checks
Each service exposes `/health` endpoint checking:
- Service liveness
- SQL Server connectivity
- Azure Service Bus connectivity
- Downstream service availability (in Gateway)

---

## Security Architecture

### Authentication & Authorization Layers

**Layer 1: Gateway (External)**
- JWT Bearer token validation
- Role-based policies: `RequireCustomerRole`, `RequireAdminRole`
- Public endpoints: `/auth/*`, `/health`, `/swagger`

**Layer 2: Services (Internal)**
- API Key middleware (`X-API-Key` header)
- Health and Swagger allowed anonymously
- Inter-service calls secured

**AuthService Responsibilities:**
- User registration with ASP.NET Identity
- Password policy: 8+ chars, uppercase, lowercase, digit, special char
- Account lockout: 5 failed attempts → 5-minute lockout
- JWT generation with claims: email, name, roles

---

## Data Management

### Database Per Service
Each service owns its database:
- **FlightService**: Flights, Seats, Destinations
- **BookingService**: Bookings, Passengers
- **PaymentService**: Payments
- **AuthService**: AspNetUsers, Roles

**Benefits:**
- Independent scaling and deployment
- Technology heterogeneity (if needed)
- Fault isolation

**Tradeoffs:**
- No distributed transactions (eventual consistency via events)
- Cross-service queries require API calls or caching

### Distributed Caching Strategy
- **Redis** for cross-instance shared cache
- **Flight details** cached by BookingService
- **Key format**: `flight_{flightNumber}`
- **Invalidation**: Explicit on updates or after retrieval

---

## CI/CD Pipeline

### GitHub Actions Workflows

**1. Build & Push Docker Images (`01-build-docker-images.yml`)**
- **Trigger**: Push to main (FlightService/BookingService paths)
- **Actions**:
  - Build multi-stage Docker images
  - Push to Docker Hub
- **Services**: FlightService, BookingService

**2. Deploy to Azure (`02-deploy-to-azure.yml`)**
- **Trigger**: Completion of build workflow
- **Actions**:
  - Azure login with OIDC federation
  - Deploy to Azure Container Apps
  - Zero-downtime rolling deployments

---

## Containerization

### Multi-Stage Docker Builds
```dockerfile
# 1. Base: .NET 8 runtime (minimal)
# 2. Build: .NET 8 SDK (compile, restore)
# 3. Publish: Optimized release binaries
# 4. Final: Runtime + published artifacts
```

**Benefits:**
- Reduced image size (no SDK in final image)
- Faster deployments
- Security (fewer attack vectors)

### Central Package Management
- `Directory.Packages.props` - Single source for NuGet versions
- `Directory.Build.props` - Shared build settings
- Consistent dependencies across all services

---

## External Integrations

### Amadeus Travel API
- **Purpose**: Fetch real-time flight and destination data
- **Implementation**: Refit clients (`IAmadeusAuthApiClient`, `IAmadeusApiClient`)
- **Configuration**: `AmadeusSettings` class
- **Used by**: FlightService

---

## Validation Strategy

### FluentValidation Rules

**BookingCreationValidator:**
- Email: Must be valid format
- Flight number: Required
- Seats: Must be available for booking

**BookingConfirmationValidator:**
- Booking: Must exist and be in pending status

**BookingCancellationValidator:**
- Booking: Must exist and be in confirmed status

**BookingReferenceValidator:**
- Reference: Must be 6-character PNR format

---

## Scalability Considerations

### Horizontal Scaling
- **Stateless services** - Can scale out independently
- **Redis cache** - Shared state across instances
- **Azure Service Bus** - Message durability during scaling events

### Performance Optimizations
- **Caching**: Reduces FlightService load
- **Async messaging**: Non-blocking operations
- **Retry policies**: Handles transient failures gracefully
- **Connection pooling**: EF Core and SQL Server

### Bottlenecks & Mitigations
- **Database**: Read replicas (future), caching (implemented)
- **FlightService**: Caching in BookingService, resilience pipeline
- **Message processing**: Increase MaxConcurrentCalls (currently 1)

---

## Code Quality & Best Practices

### Dependency Injection
- Heavy use of DI throughout
- Extension methods for startup configuration
- Testable, loosely coupled

### Separation of Concerns
- Controllers: HTTP concerns only
- Services: Business logic
- Repositories: Data access
- Handlers: Event processing
- DTOs: Contract definitions in SharedService

### Error Handling
- Global exception handler (IExceptionHandler)
- Maps exceptions to RFC 7807 ProblemDetails
- Structured logging of all errors

---

## Notable Features

### Global Exception Handling
```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    // Centralized error handling
    // Maps exceptions to ProblemDetails
    // Logs all errors
}
```

### Structured Logging Best Practices
- LogContext for request correlation
- Contextual properties (BookingId, FlightId)
- Consistent log levels (Info, Warning, Error)

### Business Metrics Tracking
- Custom counters for booking lifecycle events
- Dimensions for filtering (booking_id, flight_number, amount)
- OpenTelemetry-compatible

---

## Interview Talking Points

### For Event-Driven Architecture Discussion:

1. **Asynchronous Decoupling**
   - "We use Azure Service Bus to decouple services. For example, when a booking is confirmed, BookingService publishes an event instead of directly calling FlightService. This allows each service to scale independently and improves resilience."

2. **Event-Driven Patterns**
   - "We implement the publish-subscribe pattern with named queues. Each event has a clear publisher, consumer, and purpose. For instance, BookingConfirmedEvent is consumed by FlightService to update seat availability."

3. **Compensating Actions**
   - "When a flight is cancelled, we use events to trigger compensating actions across services. BookingService updates affected bookings and publishes RefundPaymentCommand events for PaymentService to process refunds."

4. **Message Processing**
   - "We use HostedServices to process messages in the background. Each handler extends BaseMessageHandler and processes messages from a specific queue with automatic retry and error handling."

5. **Eventual Consistency**
   - "We accept eventual consistency for cross-service operations. When a booking is confirmed, there's a brief window where FlightService hasn't updated seat counts yet, but the system eventually converges to a consistent state."

### Technical Depth:

- **Resilience**: "We use Polly for retry and timeout policies with exponential backoff. For example, BookingService retries FlightService calls up to 3 times before failing."
- **Caching**: "We use Redis for distributed caching to reduce load on FlightService. Cache keys follow the pattern `flight_{flightNumber}` with TTL and explicit invalidation."
- **Observability**: "We use Serilog for structured logging, App Insights for telemetry, and custom business metrics for tracking booking lifecycle events."
- **Security**: "We have layered security: JWT at the Gateway for external clients, and API keys for inter-service communication."

### Architecture Decisions:

- **Why microservices?**: "Independent deployment, scaling, and team ownership. Each service owns its database and can evolve independently."
- **Why events over direct calls?**: "Loose coupling, better scalability, and resilience. If a consumer is down, messages are queued and processed when it recovers."
- **Why YARP Gateway?**: "Single entry point for authentication, authorization, and routing. Simplifies client integration and security."

---

## Continuous Improvement Ideas

(To show forward thinking in interview)

1. **Distributed Tracing**: Implement OpenTelemetry tracing for end-to-end request correlation
2. **Circuit Breaker**: Add circuit breaker to Polly pipelines for cascading failure prevention
3. **CQRS**: Separate read/write models for complex queries
4. **Read Replicas**: Use SQL read replicas for query scalability
5. **API Versioning**: Implement versioning strategy for backward compatibility
6. **Rate Limiting**: Add rate limiting at Gateway to prevent abuse
7. **Message Deduplication**: Implement idempotency keys for exactly-once processing
8. **Dead Letter Queue Handling**: Automated monitoring and replay of failed messages

---

## Key Files Reference

### Core Service Logic
- **FlightService**: `FlightService/Services/FlightService.cs:*`
- **BookingService**: `BookingService/Services/BookingService.cs:*`
- **PaymentService**: `PaymentService/Services/PaymentService.cs:*`

### Event Handlers
- **BookingConfirmedHandler**: `FlightService/Handlers/BookingConfirmedHandler.cs:*`
- **FlightCancelledHandler**: `BookingService/Handlers/FlightCancelledHandler.cs:*`
- **RefundPaymentHandler**: `PaymentService/Handlers/RefundPaymentHandler.cs:*`

### Messaging Infrastructure
- **IMessageService**: `SharedService/ServiceBus/IMessageService.cs:*`
- **MessageService**: `SharedService/ServiceBus/MessageService.cs:*`
- **BaseMessageHandler**: `SharedService/ServiceBus/BaseMessageHandler.cs:*`

### Configuration
- **Gateway Routing**: `Gateway/appsettings.json:*`
- **Docker Compose**: `docker-compose.yml:*`
- **GitHub Actions**: `.github/workflows/*`

---

## Summary

FlightBookingApp demonstrates a production-ready, cloud-native microservices architecture with strong event-driven patterns. The system prioritizes **resilience, observability, and scalability** through modern patterns like async messaging, distributed caching, and comprehensive monitoring. The event-driven architecture using Azure Service Bus enables loose coupling and independent scaling, making it well-suited for high-traffic scenarios.

**Key strengths**: Event-driven design, comprehensive resilience strategies, strong observability, security in depth, and modern DevOps practices.

This architecture aligns well with companies like Marchex that value event-driven systems, scalability, and distributed architecture patterns.

---

**Good luck with your interview!**
