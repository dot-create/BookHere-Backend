# BookHere Backend — Property Rental Marketplace REST API

A PHP and WordPress plugin that extends an existing rental marketplace with a mobile-oriented API for account access, property discovery, availability, reservations and payment-related workflows.

**PHP · WordPress REST API · JSON Web Tokens · Composer · Stripe · PayPal**

> Professional project showcase · Companion backend to the [BookHere mobile application](https://github.com/dot-create/BookHere)

## Project overview

BookHere connects guests and property hosts through a mobile marketplace. The backend adapts the existing WordPress rental platform for mobile clients, exposing its listing and reservation functionality through REST endpoints rather than requiring the mobile application to reproduce the website's business logic.

The reviewed source contains **49 registered REST route declarations** covering account management, discovery, booking, messaging, invoices, wallet data, payments and supporting content. These are source-level observations from the historical backend snapshot, not a claim that every route is active in a current deployment.

## System architecture

![BookHere backend architecture](assets/system-architecture.svg)

The plugin integrates with WordPress REST routing and existing marketplace functions. Its public-facing controller maps incoming requests to domain-specific handlers and helper functions. WordPress users, posts, metadata and media attachments provide the underlying application data model.

Rather than introducing a separate microservice or duplicating the marketplace database, the mobile integration operates within the existing WordPress application.

## Core API modules

| Domain | Functionality represented in the reviewed source |
| --- | --- |
| Authentication | JWT issuance and validation, registration, password recovery and password change |
| Account management | Profile details, photo uploads, addresses, emergency contacts and social links |
| Property discovery | Map-based search, availability search, listing details, cities, destinations and featured properties |
| Host tools | Listing submission, gallery uploads, host reviews and contact |
| Reservations | Booking requests, reservation history and details, confirmation, decline and cancellation |
| Pricing | Nightly, daily, weekly and monthly calculations; configured fees, taxes, deposits and additional guest charges |
| Checkout | Stripe payment intent creation, PayPal completion handling and payment-related reservation operations |
| Invoices & wallet | Invoice lists, details, printable invoices and wallet information |
| Messaging | Conversation lists, thread details, guest-host messages |
| Content & settings | Blogs, marketplace branding, partners and application settings |

## Authentication workflow

![JWT authentication and API request workflow](assets/authentication-workflow.svg)

The plugin builds on an existing JWT authentication extension for WordPress. It authenticates credentials using WordPress, issues a signed token containing identity and time-related claims, and reads the bearer token on subsequent REST requests. The reviewed implementation includes token decoding, issuer and identity checks, and error handling.

Authentication establishes identity; authorization determines which resources and operations that identity may access. The diagram describes the authentication mechanism and does not imply that every protected action has been security-audited.

## Reservation and payment lifecycle

![Reservation and payment workflow](assets/booking-payment-workflow.svg)

### Request-based booking

1. A guest selects a property, arrival and departure dates, guest count and optional extras.
2. The booking handler checks date validity and availability and applies the marketplace pricing functions.
3. The request creates a reservation with a review status and updates pending dates.
4. Reservation-related handlers support confirmation, decline, cancellation and payment-related operations.

### Instant booking and checkout

The source contains an instant-booking path in the PayPal completion handler, with both date-based and hourly branches. The handler also includes reservation and availability updates, invoice generation and guest/host email calls.

The Stripe integration creates a PaymentIntent and returns parameters for the mobile checkout interface. PayPal has a separate completion workflow. These are distinct provider integrations; the reviewed source does not demonstrate that live transactions, callbacks, settlement or all payment paths have been verified end to end.

### Booking data and pricing

The reservation request handler delegates pricing to existing marketplace functions for different rental periods. It records booking totals, upfront payment and balance, guest information, additional guest fees, cleaning and service fees, taxes and deposits as applicable.

## Engineering highlights

- **Mobile API adaptation.** Extends the WordPress marketplace with a versioned REST namespace and mobile-focused handlers, allowing the native client to use the existing platform.
- **JWT integration.** Uses an established JWT library and WordPress identity mechanisms rather than implementing a proprietary token format.
- **Feature coverage.** The reviewed API controller exposes route families for discovery, booking, account management, messaging, invoicing and checkout.
- **Business logic reuse.** Integrates with marketplace pricing, availability, reservation and invoice functions to avoid reimplementing these rules in the mobile app.
- **WordPress-native persistence.** Uses posts, post metadata, user metadata and attachment APIs for marketplace records and media.
- **Payment integration.** Includes server-side Stripe PaymentIntent creation and PayPal-specific reservation completion handling.
- **Plugin organisation.** Separates the plugin entry point, hook loader, internationalisation support, public controller, marketplace helpers and dependency management.

## Technology stack

| Layer | Technology |
| --- | --- |
| Backend language | PHP |
| Platform | WordPress, existing property rental marketplace |
| API | WordPress REST API, JSON |
| Authentication | JWT, Firebase PHP-JWT library, WordPress user authentication |
| Persistence | WordPress posts, metadata, users and media APIs |
| Payments | Stripe PHP integration, PayPal completion handler |
| Dependency management | Composer |
| Internationalisation | WordPress translation functions and language resources |
| Testing | PHPUnit test directory inherited from the authentication plugin; not executed in this review |

## Professional contribution

This project demonstrates my work on extending a WordPress marketplace for mobile application integration, including REST endpoints, booking workflows and payment-related development. The reviewed repository history includes contributions to booking availability data and PayPal completion processing.

The authentication foundation is based on an existing open-source WordPress JWT authentication plugin; the project builds upon that foundation with marketplace-specific functionality. This case study does not claim original authorship of the upstream library or the underlying marketplace platform.

## Related work

| Project | Scope |
| --- | --- |
| [BookHere](https://github.com/dot-create/BookHere) | React Native / Expo mobile application |
| [BookHere Documentation](https://github.com/dot-create/BookHere-documentation) | Separate product documentation and guide hub |
| **BookHere Backend** | WordPress REST API integration and marketplace backend workflows |

## About this repository

This is a documentation-only portfolio showcase containing an original project description and three illustrative diagrams. The underlying application source, private endpoints, configuration and customer data are not included.

The case study reflects a historical source snapshot. No live API calls, payment transactions, automated tests or production security audits were performed during this review.
