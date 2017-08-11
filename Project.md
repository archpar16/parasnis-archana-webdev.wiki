# Project Name: ReserveYourSeat

## Problem Statement
Provide a user-friendly website to allow users to book their seats for upcoming movie shows at theaters. 

## Description 
The user (we will call him Buyer) should be able to anonymously find theaters near him, search for movies played at those theaters, see their details like date/time, cast etc. He should be able to book tickets for his preferred show. The user must login to book a ticket. Agents can book seats on behalf of buyers, they cannot however list/follow other users. The admin user can list all the existing users in system, create new users, update and delete users. Only admin can create agents and/or other admins.
  
### Domain objects
- Theater
- Movies
- Show Details

A theater plays many movies. 

### Human users
- Admin
- Anonymous user
- Buyers
- Agents 
### Admin
Goals: CRUD 
- Users
### Anonymous user
Goals: View/search
- Theater
- Movie and
- Show details
### Buyer
Goals: Same as anonymous user, also 
- He should be able to book his ticket for a show. 
- add theater/ movies as favorites. 
- The user will need to login to follow other users or add theatre/movie as favorite. 
- View the tickets he booked

### Agent
Goals: Same as anonymous user, also
- He should be able to see deals on the tickets and book ticket for a show
- view the tickets he booked

There are a number of APIs publicly available which can be used to get data about theaters and movies played by them:
- Dealflicks API v1 documented at http://docs.dealflicks.apiary.io/#
- Ignyte Movies and Showtimes API 
- Gracenote developer API
 

Of these I might go either with dealflicks or gracenote api since they respond in json format. The final decision will be made based on ease of use of these api.