# RoomEase – Hostel Management Database System

A database-centric hostel administration system designed to eliminate manual record redundancy and enforce data integrity across student housing operations. Built around a Third Normal Form (3NF) relational schema, RoomEase automates room availability tracking, fee auditing, complaint lifecycle timestamps, and visitor check-in/check-out logs directly at the database layer.

## Core Modules & Schema
- **Students & Rooms (`students`, `rooms`):** Tracks student allocations, room capacities, floor mapping, and real-time status (`Vacant`, `Occupied`, `Maintenance`).
- **Fee Tracking (`fees`):** Monitors dues, payment dates, receipt numbers, and payment statuses (`Paid`, `Unpaid`, `Partial`).
- **Complaint Lifecycle (`complaints`):** Logs maintenance, cleanliness, and noise issues by severity (`Low`, `Medium`, `High`) and tracks resolution notes.
- **Visitor Logs (`visitors`):** Records guest check-in/check-out timestamps and visit purposes linked to resident students.
- **Role-Based Access (`users`, `staff`):** Separates system privileges across `Admin`, `Staff`, and `Student` accounts.

## Database Automation & Optimization
- **Triggers:**
  - `tr_check_room_vacancy` (`BEFORE INSERT/UPDATE`): Blocks assigning students to rooms that are not `Vacant`.
  - `tr_update_room_status` (`AFTER INSERT/DELETE`): Automatically toggles room status between `Occupied` and `Vacant` as students are added or removed.
  - `tr_auto_resolve_date` (`BEFORE UPDATE`): Automatically stamps `date_resolved` when a complaint transitions to `Resolved`.
- **Stored Functions & Cursors:** Includes `get_vacant_rooms()`, `get_pending_fees()`, `get_complaint_summary()`, and a cursor-based `cursor_active_students()` report generator.
- **Indexing:** Composite and single-column indexes (`idx_students_room`, `idx_fees_roll_status`, `idx_complaints_status`) to accelerate joins and status lookups.

## Repository Structure
- `schema.sql` — DDL table definitions, foreign key constraints, indexes, sample data, and analytical `SELECT` queries.
- `procedures.sql` — PL/pgSQL trigger functions, reporting functions, and cursor implementations.
- `DBMS Project Synopsis.pdf` — Full project documentation, ER model, relational schema diagram, and 3NF normalization breakdown.
