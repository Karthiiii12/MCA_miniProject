# Admin Credentials

## Admin Login Information

**Admin Email:** `admin@adishankara.ac.in`  
**Admin Password:** `Admin@123`

## How to Access Admin Dashboard

1. Go to the main login page
2. Select "Administrator" from the Role dropdown
3. Enter the admin credentials above
4. Click "Sign In as Administrator"
5. You will be redirected to the admin dashboard

## Admin Dashboard Features

### Hall Management
- **View All Halls:** See all available halls in the system
- **Add New Hall:** Create new halls with complete details including:
  - Hall name, type, and capacity
  - Location and description
  - Facilities and amenities
  - Images (URLs)
  - Booking rules (advance booking days, duration limits, approval requirements)
- **Edit Halls:** Modify existing hall information
- **Delete Halls:** Remove halls from the system

### Booking Management
- **View All Bookings:** See all booking requests from users
- **Filter Bookings:** Filter by status (All, Pending, Approved, Rejected)
- **Search Bookings:** Search by hall name, user name, or booking code
- **Approve/Reject Bookings:** Manage booking status with one click
- **Booking Details:** View complete booking information including:
  - Booking code and user details
  - Hall name and capacity
  - Date, time, and duration
  - Purpose and additional requirements
  - Current status and actions available

## Security Note

These credentials are hardcoded for demonstration purposes. In a production environment, you should:
- Use environment variables for admin credentials
- Implement proper password hashing
- Add additional security measures like 2FA
- Use a proper admin management system

## Server Endpoints

The admin system uses the following server endpoints:
- `POST /api/admin/login` - Admin authentication
- `GET /api/admin/bookings` - View all bookings (existing)
- `PUT /api/admin/bookings/:id` - Update booking status (existing)
