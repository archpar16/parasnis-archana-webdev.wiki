# Project Name: ReserveYourSeat

## Problem Statement
Provide a user-friendly website to allow users to book their seats for upcoming movie shows at theaters. 

## Description 
The user (we will call him Buyer) should be able to anonymously find theaters near him, search for movies played at those theaters, see their details like date/time, cast etc. He should be able to book tickets for his preferred show. The admin user will be adding the theater information, show details.
  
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
- Theaters
- Movies
- Shows
- Users
### Anonymous user
Goals: View/search
- Theater
- Movie and
- Show details
### Buyer
Goals: Same as anonymous user, also 
- He should be able to book his ticket for a show. 
- Create reviews about the theater/ movies. The user will need to login to create reviews/ follow other users. 
- View the tickets he booked, cancel them
### Agent
Goals: Same as anonymous user, also
- He should be able to see deals on the tickets and book ticket for a show
- view the tickets he booked, cancel them.

There are a number of APIs publicly available which can be used to get data about theaters and movies played by them:
- Dealflicks API v1 documented at http://docs.dealflicks.apiary.io/#
- Ignyte Movies and Showtimes API 
- Gracenote developer API
 

Of these I might go either with dealflicks or gracenote api since they respond in json format. The final decision will be made based on ease of use of these api.