&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# General Site Navigation Summary

### Content Pages
- Main: '/' 
- Event: '/api/events/:id' 
- User Profile: '/api/users/profile' 

### Form Pages
- User Registration: '/api/users/login'
- User Login: '/api/users/login'
- Event Registration: '/api/events/:id/registration' 
- Event Favorite: '/api/events/:id/favorite' 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

------------------------------------------------------


# User Registration, Session and Profile Routes

### Signup for new account 
- POST 'api/users/'

### Delete account 
- DELETE 'api/users/'

### Login 
- POST 'api/session/'

### Logout
- DELETE 'api/session/'

### View User Profile Page (***CAN LIKELY DELETE)
- GET 'api/users/profile' (grab id from logged in state)

### STRETCH: Add an event to user's favorites (userAuth required)
- POST /api/events/favorite

### STRETCH: Remove an event from user's favorites (userAuth required)
- DELETE /api/events/favorite

------------------------------------------------------

# Event Registration and Cancellation Routes

### Register for a new event (userAuth required)
- POST /api/events/:id/registration 

### Cancel registration for an event (userAuth required)
- DELETE /api/events/:id/registration/ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
