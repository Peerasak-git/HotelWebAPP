# Future Plan & Progress

## Recent Improvements (Completed)
- **Custom DateRangePicker Implementation**:
  - Created a Flowbite-inspired `DateRangePicker` component.
  - Supports dual date selection (Start/End) with a visual calendar popup.
  - Full localization (English/Thai) for months and days.
- **Enhanced Booking UI/UX**:
  - **Room Preview**: Added dynamic display of room images, descriptions, and prices immediately upon selection.
  - **Customer Revamp**: Created a welcoming Hero section for customers and a personalized booking history table.
- **Date Validation & Safety**:
  - Implemented constraints to prevent past dates and ensure check-out is after check-in.
- **Price Calculation & Discount System**:
  - Dynamic stay duration (nights) calculation.
  - Automatic price computation based on room rates.
  - **Dynamic Discount Management**:
    - Full CRUD interface for Admin to manage promo codes.
    - Support for Percentage and Fixed-amount discount types.
    - Status control (Active/Inactive) for all promo codes.
    - Integration with the booking system using a dynamic database (`promos.json`).
  - Detailed booking summary with subtotal, discount, and total price breakdown.
- **Booking Logic & Validation**:
  - **Capacity Validation**: Prevents booking if guest count exceeds room capacity with a localized alert.
  - **Dynamic Booking Status**: 
    - Customer bookings are now set to **'Booked'** status (blue badge).
    - Staff/Admin check-ins remain **'Checked-in'** (green badge).
    - Room availability is only locked (Occupied) upon actual Check-in.
- **Localization (i18n)**: Expanded translations for all new UI elements and statuses.
- **Stability & Bug Fixes**:
  - **Fixed NaN Error**: Resolved "Received NaN for the value attribute" error in number inputs by handling empty strings and ensuring valid numeric defaults.
  - **Input Robustness**: Improved all number inputs (guests, price, capacity) to be more resilient during user typing.

## Future Roadmap
- **Login & Authentication**: Implement a secure login system for staff.
- **Role & Permission Management (กำหนดสิทธิ์)**: Define roles (Admin, Staff) and restrict access to certain features.
- **System Settings (ตั้งค่าต่างๆ)**: Allow configuration of room types, prices, and hotel details.
- **Room Booking System (การจองห้องพัก)**: Add a full calendar-based room booking and management system.
- **Tour Booking System (การจองทัวร์ต่างๆ)**: Integrate tour booking services for guests.
