````md
# Allo Inventory Reservation System

## Overview

This project is a take-home implementation for the Allo Engineering assignment. The goal of the system is to prevent overselling in a multi-warehouse inventory platform by introducing a temporary reservation mechanism during checkout.

In a typical e-commerce flow, payment confirmation may take several minutes due to UPI verification, 3DS authentication, or wallet redirects. During this time, multiple customers may attempt to purchase the same inventory item simultaneously. If stock is deducted only after payment confirmation, overselling can occur.

To solve this problem, this system introduces temporary reservations:

- When a customer proceeds to checkout, stock is reserved temporarily.
- Reserved stock becomes unavailable to other customers.
- If payment succeeds, the reservation is confirmed and stock is permanently deducted.
- If payment fails or the reservation expires, the reserved stock is released back into inventory.

---

# Tech Stack

- Next.js (App Router)
- TypeScript
- Prisma ORM
- PostgreSQL (Supabase planned)
- Tailwind CSS
- React Hook Form
- Zod

---

# Project Structure

```txt
src/
 ├── app/
 │    ├── api/
 │    └── products/
 ├── lib/
 │    └── prisma.ts
prisma/
 └── schema.prisma
````

---

# Database Design

The system is designed around four core entities.

## 1. Product

Represents sellable products.

### Fields

* id
* name
* description

---

## 2. Warehouse

Represents physical warehouse locations.

### Fields

* id
* name
* location

---

## 3. Inventory

Tracks stock for each product in each warehouse.

### Fields

* totalUnits
* reservedUnits

### Available Stock Formula

```txt
availableStock = totalUnits - reservedUnits
```

This separation ensures that reserved inventory is not oversold while still accurately representing remaining stock.

---

## 4. Reservation

Represents temporary holds placed during checkout.

### Fields

* quantity
* status
* expiresAt
* createdAt

### Reservation Status

* PENDING
* CONFIRMED
* RELEASED

---

# Prisma Schema Design

The schema was designed using Prisma with PostgreSQL as the target database.

Key relationships:

* One Product can exist in multiple Warehouses.
* One Warehouse can store multiple Products.
* Inventory acts as the junction table.
* Reservations reference both Product and Warehouse.

A composite unique constraint was planned for Inventory:

```prisma
@@unique([productId, warehouseId])
```

This ensures a product can have only one inventory record per warehouse.

---

# Reservation Lifecycle

## Step 1 — Reserve Stock

When a user clicks Reserve:

1. Inventory availability is checked.
2. Reserved units are incremented.
3. A reservation record is created.
4. Reservation expiry time is set (10 minutes).

---

## Step 2 — Confirm Purchase

If payment succeeds before expiry:

1. Reservation status becomes CONFIRMED.
2. totalUnits decreases permanently.
3. reservedUnits decreases.

This finalizes the sale.

---

## Step 3 — Release Reservation

If payment fails or user cancels:

1. Reservation status becomes RELEASED.
2. reservedUnits decreases.
3. Inventory becomes available again.

---

# Concurrency Handling Strategy

Concurrency correctness is the most important part of the system.

## Problem

If two customers attempt to reserve the last available item simultaneously:

* Both requests may read stock as available.
* Both may reserve the same unit.
* Overselling occurs.

---

## Proposed Solution

The system was designed to use database transactions through Prisma.

### Planned Flow

Inside a transaction:

1. Fetch inventory row.
2. Check available stock.
3. Atomically increment reservedUnits.
4. Create reservation.

### Why This Works

Transactions ensure only one request can successfully reserve the final available unit.

Example:

* Stock available = 1
* Request A and Request B arrive simultaneously

With transactional locking:

* Request A reserves first.
* Request B sees updated inventory.
* Request B receives HTTP 409 Conflict.

This prevents race conditions and guarantees inventory consistency.

---

# Planned API Endpoints

## GET /api/products

Returns products with warehouse-level availability.

---

## GET /api/warehouses

Returns warehouse information.

---

## POST /api/reservations

Creates temporary reservation.

### Success Response

* reservationId
* expiresAt

### Failure Response

* HTTP 409 if stock unavailable

---

## POST /api/reservations/:id/confirm

Confirms reservation after payment success.

### Failure Response

* HTTP 410 if reservation expired

---

## POST /api/reservations/:id/release

Releases reservation early.

---

# Reservation Expiry Strategy

The intended implementation approach was lazy cleanup with optional cron support.

## Lazy Cleanup

Before reservation operations:

* Expired reservations are detected.
* Reserved inventory is released automatically.

This approach is simple and effective for moderate traffic systems.

---

## Future Production Approach

For production scalability:

* Vercel Cron Jobs
* Background workers
* Queue-based cleanup

could be introduced.

---

# Frontend Plan

## Product Listing Page

Features:

* Product cards
* Warehouse stock display
* Reserve button

---

## Reservation Page

Features:

* Reservation details
* Live countdown timer
* Confirm purchase button
* Cancel button

---

# Validation Strategy

Zod schemas were planned for:

* API validation
* Form validation
* Shared request typing

This ensures type-safe validation across frontend and backend.

---

# Current Progress

## Completed

* Next.js project setup
* TypeScript configuration
* Tailwind setup
* Prisma initialization
* Database schema design
* Reservation architecture planning
* Concurrency strategy design
* API planning

---

## Partial / In Progress

* Supabase PostgreSQL integration
* Prisma database synchronization

---

## Pending

* API implementation
* Frontend implementation
* Reservation transaction logic
* Deployment

---

# Challenges Faced

During the final database integration stage, Supabase authentication and connection pooling configuration issues prevented successful Prisma synchronization within the available implementation time.

Multiple approaches were attempted:

* Connection pooling
* Direct database connection
* Password encoding fixes
* Prisma datasource adjustments

The issue remained unresolved at submission time.

---

# Trade-Offs

Due to time constraints:

* Focus was prioritized on system design and concurrency correctness.
* UI implementation was intentionally deprioritized.
* Redis-based distributed locking was not implemented.

---

# Future Improvements

If additional time were available, the following improvements would be added:

* Redis distributed locks
* Idempotency keys
* Background workers
* Automated reservation cleanup
* Real-time inventory updates
* Full deployment on Vercel
* Comprehensive API testing

---

# Conclusion

This project focuses on solving one of the most critical challenges in e-commerce inventory systems: preventing overselling under concurrency.

The proposed architecture prioritizes:

* transactional correctness
* inventory consistency
* reservation lifecycle management
* scalability for multi-warehouse systems

Even though deployment was not completed, the system design and concurrency handling approach demonstrate a strong understanding of reservation-based inventory management systems.

```
```
