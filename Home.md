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

TODO: session handling?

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

## Functional requirements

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

## Security consideration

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
