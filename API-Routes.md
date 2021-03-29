&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Core - User Signup, Login and Profile

### Signup for new account (finished)
- POST 'api/users/'

### Delete account (TBD)
- DELETE 'api/users/'

### Login (finished)
- POST 'api/session/'

### Logout (finished)
- DELETE 'api/session/'

### View User Profile Page
- GET 'api/users/profile' (grab id from logged in state)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

------------------------------------------------------

# Event Registration and Cancellation

### Register for a new event
- POST /api/events/:id/registration 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Cancel registration for an event
- DELETE /api/events/:id/registration/ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

------------------------------------------------------

# Add and Remove Favorite to User's Profile

### STRETCH: Add an event to user's favorites
- POST /api/users/favorite

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### STRETCH: Remove an event from user's favorites
- DELETE /api/users/favorite






## Across the Site

Main: '/' (

Event: '/api/events/:id'

Registration: '/api/events/:id/register' (requireAuth)

Profile: 'api/users/profile' (requireAuth)