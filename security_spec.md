# Security Specification - KLE ATTENDENCE TRACKER

## Data Invariants
1. A Student must always belong to an existing Class.
2. An AttendanceRecord must reference a valid Student and Class.
3. USNs must be unique (checked at app level, but validated for format in rules).
4. Dates must follow YYYY-MM-DD format.

## The "Dirty Dozen" Payloads (Deny cases)
1. Creating a student with an invalid ID format.
2. Updating a student's `createdAt` timestamp.
3. Creating an attendance record for a non-existent student (via exists() check).
4. Forging the `timestamp` in an attendance record (must be `request.time`).
5. Modifying someone else's attendance record (if we had specific ownership, but for now we assume any admin/teacher can mark).
6. Deleting a class that still has students.
7. Injecting massive strings (1MB+) into the student name.
8. Changing the `classId` of a student (Students are immutable to classes in this app's logic).
9. Setting attendance status to something other than 'present' or 'absent'.
10. Creating a record with a future date.
11. Reading the entire `attendance` collection without specific filters (if we wanted to prevent scraping, but for now we'll allow listing for analysis).
12. Creating a class with a name exceeding 100 characters.

## Rules Draft
I will implement rules that enforce:
- Signed in users only.
- Strict schema validation for classes, students, and attendance.
- Ownership check: For this MVP, we consider all authenticated users as authorized staff.
