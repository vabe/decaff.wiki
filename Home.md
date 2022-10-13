## Dictionary

- User:
- Listing: entity listings that a user can browse
  - CAFF
  - CIFF
- Registration:
- Login:
- Preview: processed CAFF image in PNG or GIF format
- Database: (PostGreSQL)
- Backend: API for User, Listing requests and Auth (N...)
- Service: CAFF processing (C/C++)
- Client: web application (Next.js)

## Requirements

The first step during the development phase is to define requirements. Requirements of this document are based on the [assignment description](https://www.crysys.hu/education/VIHIMA06) on the CrySyS website. The project aims to cover the Threat, Risk, Vulnerability Analysis method [based on the lectures](https://edu.vik.bme.hu/pluginfile.php/361791/mod_resource/content/0/01-SecureSoftwareDevelopment.pdf).

### Functional requirements

The system has three different type of User entities: User, Logged-in User and Admin User.

- All Users can list the available Listings and view specific Listing details
- In addition to these, Logged-in Users can upload new Listings and comment on existing Listings
- On top of the above, Admin Users can modify and delete resources such as Listings and Users.

The system must be accessible remotely and the processing service must only be accessible over a remote HTTP(S) protocol.

```plantuml
@startuml
left to right direction
"Admin" as Admin
"Logged-in User" as LoggedInUser
User --> (list Listings)
User --> (view Listing)
LoggedInUser --> (upload Listing)
LoggedInUser --> (comment on Listing)
Admin --> (modify resource)
Admin --> (delete resource)
(modify resource) --> (Listing)
(modify resource) --> (User details)
(delete resource) --> (Listing)
(delete resource) --> (User details)
@enduml
```

### Security requirements and goals

TODO: ZSOMBOR

## Threat assessment

Threat assessment is made up of two main areas: identifying assets and identifying the threats targeting those assets.

### Identifying assets

- physical assets (hardware)
- human assets (users and operations)
- logical assets (data and information storage and processing)

Users can interact with the system in 4 main ways:

- list Listing
- upload Listing
- view specific Listing
- comment on Listing

Admins can interact with the system in the following ways in addition to the above-listed options:

- modify listings
- modify user details
- delete users
- delete listing

```plantuml
@startuml
left to right direction
(Authentication) as (AN)
(Authorisation) as (AZ)
(Webserver) as (WS)
(User management) as (UM)
(Marketplace) as (M)

rectangle userDb {
  (User details) as (UD)
}

rectangle marketplaceDb {
  (Listing) as (L)
}

rectangle internet {
  (User) as (U)
}

U --> WS : HTTP request
WS --> U : HTTP response
WS --> AN : Login request
AN --> WS : Login response
AN --> UM : User detail request
UM --> UD : Read
UD --> UM : Write
UM --> AN : User detail request
WS --> UM : Request User activity
UM --> WS : Allow User activity

WS --> M : CRUD operations
M --> AZ : Verify User permissions
AZ --> M : Grant/Deny access
M --> L : Write
L --> M : Read
M --> WS : Response

@enduml
```

## Architecture

### Structure of the architecture

```plantuml
@startuml
left to right direction

interface "List Users" as listUsers
interface "Create User" as createUser
interface "View User" as viewUser
interface "Modify User" as modifyUser

interface "Login" as login

interface "Create Listing" as createListing
interface "List Listings" as listListing
interface "Buy Listing" as buyListing
interface "Comment" as comment

component "deCaff marketplace system" as deCaff {
  portin p1
  portin p2
  portin p3
  portin p4
  portin p5
  portin p6
  portin p7
  portin p8
  portin p9
  together {
    component ListingManager
    component UserManager
    circle "Permissions" as permission
    circle "Get ID" as getid
  }
  together {
    component UserDb
    component ListingDb
    component Dashboard
  }
}


listUsers -- p1
createUser -- p2
viewUser -- p3
modifyUser -- p4
login -- p5
createListing -- p6
listListing -- p7
buyListing -- p8
comment -- p9


UserManager -u- permission
ListingManager -d-( permission

UserManager -u- getid
ListingManager -d-( getid

p1 -- UserManager
p2 -- UserManager
p3 -- UserManager
p4 -- UserManager

p5 -- ListingManager
p6 -- ListingManager
p7 -- ListingManager
p8 -- ListingManager
p9 -- ListingManager

UserManager ..> UserDb
ListingManager ..> ListingDb
UserManager ..> Dashboard
ListingManager ..> Dashboard

@enduml
```

### Behaviour of the architecture

For modelling the behaviour of the architecture, we used Sequence diagrams. Sequence diagrams can be used to illustrate the behaviour of different components, and provide a basic understanding of the general flow of the application or component.

The system has three distinct behavioural differences, depending on who's viewing the applciation:

1. **Users** can query Listings, view individual Listing items, but cannot modify or comment on them
2. **Logged-in Users** -in addition to all the options a User is allowed to do- can create new Listings and comment on existing ones.
3. **Admins** on top of all the Logged-in User privileges, Admins can modify and delete both Listings and Users.

TODO: add user workflow

```plantuml
@startuml
Alice -> Bob: Authentication Request

alt successful case

    Bob -> Alice: Authentication Accepted

else some kind of failure

    Bob -> Alice: Authentication Failure
    group My own label
    Alice -> Log : Log attack start
        loop 1000 times
            Alice -> Bob: DNS Attack
        end
    Alice -> Log : Log attack end
    end

else Another type of failure

   Bob -> Alice: Please repeat

end
@enduml
```

_Interactions of a User_

TODO: add logged-in user workflow

```plantuml
@startuml
Alice -> Bob: Authentication Request

alt successful case

    Bob -> Alice: Authentication Accepted

else some kind of failure

    Bob -> Alice: Authentication Failure
    group My own label
    Alice -> Log : Log attack start
        loop 1000 times
            Alice -> Bob: DNS Attack
        end
    Alice -> Log : Log attack end
    end

else Another type of failure

   Bob -> Alice: Please repeat

end
@enduml
```

_Interactions of a Logged-in User_

TODO: add Admin workflow

```plantuml
@startuml
Alice -> Bob: Authentication Request

alt successful case

    Bob -> Alice: Authentication Accepted

else some kind of failure

    Bob -> Alice: Authentication Failure
    group My own label
    Alice -> Log : Log attack start
        loop 1000 times
            Alice -> Bob: DNS Attack
        end
    Alice -> Log : Log attack end
    end

else Another type of failure

   Bob -> Alice: Please repeat

end
@enduml
```

_Interactions of an Admin_

#### User table

| id  | name          | email                 | password   |
| --- | ------------- | --------------------- | ---------- |
| 0   | John O'Leary  | john.oleary@gmail.com | asd876ds   |
| 1   | Claire Davis  | clairedavis@gmail.com | dfgdfg988d |
| 2   | Roger Stephen | roger43@gmail.com     | sdfsdf66   |

#### Listing table

| id  | userId | mediaId | comments |
| --- | ------ | ------- | -------- |
| 0   | user1  | media0  | []       |
| 1   | user2  | media1  | []       |
| 2   | user3  | media2  | []       |

#### Media table

| id  | name      | type | location                  |
| --- | --------- | ---- | ------------------------- |
| 0   | asd.caff  | caff | s3://asdasd.com/asd.caff  |
| 1   | asd2.ciff | ciff | s3://asdasd.com/asd2.ciff |
| 2   | asd3.caff | caff | s3://asdasd.com/asd3.caff |

#### Comment table

| id  | userId | content |
| --- | ------ | ------- |
| 0   | user1  | media0  |
| 1   | user2  | media1  |
| 2   | user3  | media2  |

#### Role table

| id  | name         |
| --- | ------------ |
| 0   | ROLE_ADMIN   |
| 1   | ROLE_PEASANT |

#### Role mapping table

| id  | userId | roleId |
| --- | ------ | ------ |
| 0   | user1  | role0  |
| 1   | user2  | role1  |

## Testing

### Unit

- CAFF conversion
  - corrupt file
  - schema not matching
  - correct output
  - multiple frames
- CIFF conversion
  - corrupt file
  - schema not matching
  - correct output
- Comments
  - remove special characters
  - Comment can be added to Listing
  - Added comment has User ID reference
  - Added comment has Listing ID reference
- Login
  - incorrect password
  - unknown email
  - successful login
  - token created (?)
- Logout
  - session ended

### Integration

-

### E2E

- User navigates to website
  - start browsing images
  - tries to upload image
  -

## Meeting notes

Online gallery for CAFF images

- upload
- download
- search
- comment section
- preview of CAFF images

Users

- log in
- log out
- registration
- types
  - normal user
  - admin user

Admin user can modify User and Listing details

https://www.postgresql.org/
