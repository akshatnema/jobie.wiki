# <div align="center"> Job Listing Scrapper </div>

## HLD
![image](https://user-images.githubusercontent.com/76521428/183145648-8e4ab811-4244-49f9-8505-9e7710d05c46.png)


## LLD
- We are using a microservice-based architecture to get loosely coupled services that can use different languages for development depending on their needs and as user base grows in the future notification services can grow easily while other services might not need to be replicated.
- NoSQL databases fit right in this scenario because consistency is not a big issue as of sort and majorly we are reading data and not making complex update queries, NoSQL will support horizontal scalability and schema-less data to satisfy future needs.

### Databases -
- As Job notifications are mostly not open for more than 3 weeks and there won’t be more than 300-400 openings at a time we will be storing them in Redis DB with an expiry of 3 weeks.
- User data on the other hand will be stored in a NoSQL-based database (MongoDB) in this case.

### Database Schema
- **Job data (opportunity)**
   - Company Name (required)
   - Link (required)
   - Year
   - Role
   - Date added
   - Description
   - Others
- **Users**
   - Email
   - Name
   - Subscription List
   - others

### Services
- **Controller Service (not sure if needed at this point)**
    - Acts as the basic API Gateway.
    - Runs Job to collect User info and send notifications every 3 hours using notification service.
        - Call read queries to get data from Telegram, Twitter, and career scrapper and cache them locally.
        - Get paginated user's data and depending on subscription generate a message and pass the message to the notification service.
- **Users Service**
    - Create new users
    - Update subscriptions
    - Read user information
    - Read paginated data (pagination is required to reduce data payload in a single call).
- **Twitter service**
    - Read data with a time-duration-based query.
    - CRON job to post data.
- **Telegram service**
    - Read data with a time-duration-based query.
    - CRON job to post data.
- **Career Page service**
    - Read data with a time-duration-based query.
    - CRON job to post data (in multiple languages).
- **Notification Service**
    - Receives a POST request with a simple Email and message
    - In the future could support notifications for mobile apps (or we can have a separate notification service for that if required).

### Tech Stack

Microservice architecture helps us in deciding separate technologies for each service but to keep the project more organized we should follow a single tech stack as mentioned below - 

- Frontend - React + JEST
- Backend - Controller service - GO + Echo + testing
- Backend - other services - JAVA + drop-wizard + JUNIT
- Scrappers - Python + unittest or JS(or TS) + mocha(or tape)

> Phase 1 and phase 2 will be developed in express for rapid development as placement season has already begun

### Phase 1 (POC phase) -
 - Start with creating scrappers for Twitter and telegram.
 - Implement Twitter and Telegram service with MongoDB or directly scrapping on the fly
 - Implement controller service in express
 - Create frontend POC with static data
### Phase 2
 - Implement user service
 - Implement notification services
 - Implement Twitter and telegram service with redisDB.
 - Implement career page scrapper service with setup for scrappers in multiple languages.

### Phase 3
 - Start re-implementing modules with specified tech-stack and testing frameworks.
