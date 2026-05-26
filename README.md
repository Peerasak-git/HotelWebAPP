# Hotel Management System (HotelMS)

A simple and efficient Hotel Check-in/Check-out system built with Next.js, Tailwind CSS, and JSON file storage.

## Features & Requirements

### 1. Check-in / Check-out System
- Record guest names and assign rooms.
- Automatic check-in timestamp.
- Update status to "Checked-out" with checkout timestamp.

### 2. Room Management (CRUD)
- **Create**: Add new rooms with unique IDs and types (Standard, Deluxe, Suite).
- **Read**: View all rooms and their current status.
- **Update**: Edit room types and details.
- **Delete**: Remove rooms from the system (Blocked if the room is currently occupied).

### 3. Room Locking & Availability
- Rooms are automatically marked as **Occupied** upon check-in.
- Occupied rooms are hidden from the check-in selection list to prevent double booking.
- Rooms are automatically marked as **Available** upon check-out.

### 4. User Interface
- Modern and responsive design using Tailwind CSS.
- Professional Web App layout with Header, Footer, and Navigation.
- Tabbed interface for Dashboard (Operations) and Room Settings (Management).

## Technical Stack
- **Framework**: Next.js (App Router)
- **Styling**: Tailwind CSS
- **Database**: Local JSON files (`data/bookings.json`, `data/rooms.json`)
- **Language**: TypeScript

## Future Plan
- Login & Authentication for staff.
- Role-based access control (Admin/Staff).
- Advanced system settings and configuration.
- Comprehensive Room Booking (Calendar view).
- Tour & Service Booking integration.
