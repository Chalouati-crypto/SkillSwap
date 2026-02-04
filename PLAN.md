# SkillSwap Schema Design Plan

This document outlines the extension of the SkillSwap database schema and the planned API routers.

## 1. Database Schema (src/server/db/schema.ts)

### Technical Implementation Rules
- **IDs**: Use `text('id').primaryKey()` and initialize them with `cuid2` (using `@paralleldrive/cuid2`).
- **Enums**: Create `pgEnum` for:
  - `bookingStatus`: `PENDING`, `CONFIRMED`, `COMPLETED`, `CANCELLED`
  - `serviceCategory`: `DEVELOPMENT`, `DESIGN`, `REPAIR`, `OTHER`
- **Timestamps**: For all tables, use `timestamp('created_at', { withTimezone: true, mode: 'date' }).defaultNow().notNull()`.
- **Credits Logic**: In the `users` table, add a comment/constraint that credits must be an integer and cannot be negative.
- **Validation**: Ensure use of `createInsertSchema` and `createSelectSchema` from `drizzle-zod` for the `transactions` table specifically for strict validation.

### Table Extensions & New Tables

#### A. Users (Extended)
- `id`: `text` - Primary Key (cuid2).
- `credits`: `integer` - Default: 0. Represents the time-bank balance. (Non-negative).
- `bio`: `text` - User's professional/personal summary.
- `skills`: `jsonb` - Array of skill strings or structured skill objects.

#### B. ServiceListings
- `id`: `text` - Primary Key (cuid2).
- `title`: `varchar(255)` - Name of the service.
- `description`: `text` - Detailed description.
- `category`: `serviceCategory` enum.
- `userId`: `text` - Foreign Key referencing `users.id`.
- `createdAt`: `timestamp` - Standardized timestamp.
- `updatedAt`: `timestamp` - Standardized timestamp.

#### C. Bookings
- `id`: `text` - Primary Key (cuid2).
- `userId`: `text` - Foreign Key referencing `users.id` (The Requester).
- `listingId`: `text` - Foreign Key referencing `service_listings.id`.
- `status`: `bookingStatus` enum.
- `scheduledAt`: `timestamp` - When the service is planned to occur.
- `createdAt`: `timestamp` - Standardized timestamp.

#### D. Transactions
- `id`: `text` - Primary Key (cuid2).
- `senderId`: `text` - Foreign Key referencing `users.id`.
- `receiverId`: `text` - Foreign Key referencing `users.id`.
- `amount`: `integer` - Number of credits (hours) transferred.
- `bookingId`: `text` - Optional Foreign Key referencing `bookings.id`.
- `createdAt`: `timestamp` - Standardized timestamp.

### Table Relationships (Drizzle `relations`)
- **User**:
  - Many `ServiceListings`
  - Many `Bookings` (as requester)
  - Many `Transactions` (sent and received)
- **ServiceListing**:
  - One `User` (provider)
  - Many `Bookings`
- **Booking**:
  - One `User` (requester)
  - One `ServiceListing`
  - One `Transaction` (optional)
- **Transaction**:
  - One `User` (sender)
  - One `User` (receiver)
  - One `Booking` (optional)

## 2. New API Routers (src/server/api/routers)

The following routers will be created to handle the application logic:

- `listing.ts`: CRUD operations for service listings, searching, and category filtering.
- `booking.ts`: Creating bookings, updating status, and retrieving user-specific schedules.
- `transaction.ts`: Processing credit transfers and viewing transaction history.
- `user.ts`: Managing user profiles (bio, skills) and credit balance inquiries.

## 3. Strict TypeScript & Validation
- Use `drizzle-zod` to generate Zod schemas for `insert` and `select` operations.
- Explicitly define `references(() => ...)` for all foreign keys to ensure correct Drizzle metadata.
- Zero usage of `any`.
