
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Core - User Signup, Login and Profile

Login: 'api/users/login'

Signup: 'api/users/signup'

Profile: 'api/users/profile' (grab id from logged in state)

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

## 3. STRETCH: Add an event to user's favorites
- POST /api/users/favorite

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 4. STRETCH: Remove an event to user's favorites
- DELETE /api/users/favorite