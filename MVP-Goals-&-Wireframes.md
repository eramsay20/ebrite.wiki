&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# MVP Features:
### Core
- Events - display clickable event cards with summary info
- Categories - have multiple categories to choose from
- Registration (tickets) - ability to register for an event
- Bookmarks - allow users to save bookmarks/favorites events they are interested in

### Bonus/Stretch
- Search Functionality
- Refactor all forms (login, signup, event registration) into popup modals

### Future Implementation
- Full User Account CRUD (add Update, Delete)
- Allow user to create an event 
  - Event creation form/modal
  - Create new event button on Nav Bar
  - Link to user events summary where user can manage settings for their own events 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Initial Mockups

## 1. Navigation Bar & Footers
- Navbar (logged out)
    - logo / links to home page
    - Search bar placeholder
    - Login
    - Sign Up 

- Navbar (logged in)
    - logo / links to home page
    - Search bar placeholder
    - Profile
    - Log Out

- Footer (LO + LI)
   - Link to Github Repo
   - Link to Personal Github

NOTE: Extend this navbar to all other pages

## 2. Home Page
- Featured events banner below navigation bar links to feature event pages
- Categories nav bar below feature bar stretches across the page with links to categories
- See clickable event cards by category (20 / page)

![Main page screenshot](https://github.com/eramsay20/react-redux-clone/blob/master/wiki-resources/main-page.png?raw=true)

## 3. Event Page
  - Displays event photo, title, host, date/time, price, and 1-2 paragraph description
  - Provides link to register 

![Event Page](https://github.com/eramsay20/react-redux-clone/blob/master/wiki-resources/event-page.png?raw=true)

## 4. Registration Form Page (REQ AUTH)
  - Dropdown select for qty of tickets
  - Display price per ticket and total
  - Have buttons to register or cancel (redirect back to event page)

![Registration](https://github.com/eramsay20/react-redux-clone/blob/master/wiki-resources/registration-form.png?raw=true)

## 5. Profile Page (REQ AUTH)
  - Shows the users account settings info with ability to update/delete account
  - Shows section that renders all events user have favorited
  - Shows section that renders all events user has registered for

![Users Preferences Page screenshot](https://github.com/eramsay20/react-redux-clone/blob/master/wiki-resources/user-profile.png?raw=true)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
