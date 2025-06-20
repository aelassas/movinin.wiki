# Auto-Notification System

The auto-notification system in **Movin' In** ensures timely communication between admins, agencies, and customers regarding important actions. Notifications are triggered automatically based on specific events, helping streamline operations and improve platform transparency.

## Notifications Overview

### 1. Admin Notifications

Admins are automatically notified when:

- A customer checks out a booking.
- A customer cancels a booking.

This ensures that admins are aware of critical updates and can respond promptly when needed.

### 2. Agency Notifications

Agencies receive notifications when:

- A customer checks out a booking for one of their properties.
- A customer cancels a booking for one of their properties.

This keeps agencies informed about activity related to their properties and helps them manage availability more effectively.

### 3. Customer Notifications

Customers are notified when:

- The status of their booking changes (e.g., confirmed, cancelled, or completed).

This ensures that customers are always up to date on their bookings without needing to manually check the platform.

## Push Notifications (Mobile App)

For users of the Movin' In mobile app, push notifications are used to deliver real-time alerts directly to their devices. This ensures timely delivery of important updates, especially for customers on the move.

### Supported Notifications via Push

- Booking status changes for customers.

### Requirements

- Users must have the mobile app installed and notifications enabled at the system level.
- A stable internet connection is required to receive notifications in real time.
- Push notifications are powered by the platform’s backend and integrated with a cloud messaging service (Firebase Cloud Messaging).

## Configuration

- Notifications are built into the system and are triggered automatically when the corresponding actions occur.
- Notifications may be delivered via email, in-app notifications, or both, depending on the platform configuration.
