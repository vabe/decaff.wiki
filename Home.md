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

![use-case-1](https://user-images.githubusercontent.com/3056548/195996139-e0e2744d-6c51-4076-b743-cd38dbd715cc.png)  
![use-case-2](https://user-images.githubusercontent.com/3056548/195996141-ebde1271-2c39-418f-b71f-b77e878c8b65.png)  
![use-case-3](https://user-images.githubusercontent.com/3056548/195996142-3888cf76-6618-495d-b711-0343bb1bd02f.png)


### Security requirements and goals

The online store is used by registered users and administrators, they provide inputs to the system. As with all user interaction management systems, it is important to monitor the inputs they provide, as we cannot control them.
The system needs users' data and the analysis and storage of uploaded CAFF and CIFF files. We need to connect users to the images they've upload or purchased, and to the comments on the images and who wrote them.
The security requirements of the online store as a web app can be divided into 3 big categories: CIA and AAA, which include the following requirements:

- **Confidentiality**:
  - Users' personal data can only be seen by themselves or by administrators
  - Users can see all uploaded CAFF and CIFF files, so they can browse between them
  - Under the CAFF or CIFF file, everyone can see the corresponding comments
- **Integrity**:
  - Users can only modify and delete their own personal data
  - This also means that individual image files can only be deleted by their owner or an administrator
  - Only an administrator can delete a comment
  - All registered users can buy from already uploaded images
- **Availability**:
  - You must be able to purchase image files 24/7 through the webshop
- **Authentication**:
  - Anyone can browse the available Listings
  - Anyone can create a new user account using a registration process
  - Only authenticated users can see the "Purchase" button
- **Authorization**:
  - After successful authentication, users can make a purchase on the webshop
  - Only the deletion of comments is tied to an administrator role
- **Auditing**:
  - The activities of users (including administrators) must be logged

Knowing these, security requirements can be determined: secure data storage, application of appropriate cryptographic procedures, logging and error protection, role-based access protection, user account management, input validation, selection of communication protocols.

## Threat assessment

The threat assessment requires first the identification of the assets and then the detection of the dangers lurking in them. In order to identify the assets, we have to go through the use-cases of the system while taking into account the security requirements. We use the STRIDE framework to identify hazards.

### Determination of Assets

With the help of the functional and security requirements, we create the data flow diagram of the system and detail the system components. We distinguish three types of assets as a three-layer application:

- physical assets
- human assets
- logical assets

Users appear in 7 use-cases taking security requirements into account:

1. Uploading an image
2. Browse images
3. Purchasing and downloading an image
4. Modifying data
5. writing and reading comments
6. Logging in and out
7. Registering

Two restrictions apply to the user, he must register before logging in, and he must log in before other actions. Based on these, the initial assets can be established: a physical server and database are needed to run the software and store the data, and remote access must be ensured. In this case, there is one type of human asset, the user. Since we want to access the application remotely, we display the store in a browser application. As a first step, we need the part that implements the registration and login: this will store the users' data. For this, we will use an external authentication implementing component, in order to increase security (we don't want to store everything in one place, and an existing and tested solution helps security).

Users must be able to view and modify their data. In addition, it is necessary to ensure that image files are downloaded and uploaded, and sometimes deleted. An additional logical asset for these functions is the parsing of image files into the appropriate format on the server side so that we can store and display them properly. Connecting users and their image files will be done by another logical asset. Writing and reading the comments is connected to viewing the image files, they are logically assigned to each other, that is, when an image file is fully displayed, the comments will also be visible and another logical asset will handle the purchase here. Incomplete display is also possible when the user browses through all the image files and only a preview is displayed.

Administrators have a special function: delete comments. Ordinary users do not have the opportunity to do this, so that they cannot manipulate the judgment of each other or their own images.
This complete description can be seen in the data flow diagram.

![data-flow drawio](https://user-images.githubusercontent.com/3056548/195996831-8db70e4e-57b5-4beb-ba07-4d17062b852b.png)


### Determination of Threat Model

When determination the threat model, we must take into account the vulnerabilities and weaknesses of each asset. For this, we use the STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) framework.
To compile the threat model, abuse use-cases must be compiled. After that, it is no longer difficult to assign potential dangers to individual elements of the data flow diagram.

- **Spoofing**: in this case, the attacker impersonates a registered user or administrator

  - The attacker pretends to be an already registered user and wants to delete one or more of his pictures, who is causing him competition
  - The attacker pretends to be an already registered user and wants to advertise his image for $0 so he can get it for free
  - The attacker pretends to be an administrator and wants to delete negative comments from his pictures
  - The attacker impersonates an already registered user and wants to delete his profile in order to eliminate competition
  - The attacker pretends to be an administrator and initiates the deletion of users' images or profiles to the server, also with the aim of eliminating competitors

- Spoofing can also occur between internal processes: if, due to the large user base, the login is implemented on another physical server or with an external module to increase security, then it can also be impersonated between network requests.

  - An attacker - spoofing the component storing users' data - returns "yes" to the question "does it belong to this user", even though the answer would be "no".
  - The attacker - impersonating the component storing users' data - returns "yes" to the "Are you an administrator" question, even though the answer would be "no"

- **Tampering**: here we have to prepare for the dangers of internal processes, databases and data streams.

  - Exploiting an implementation vulnerability, e.g. when using a vulnerable library
  - By manipulating the database or data streams, they can enter false prices, transfer the ownership of an image file, modify comments, compress an image file so that it cannot be displayed
  - When spoofing network communication, you can label failed authentication as successful
  - Raises your rank from ordinary user to administrator level

- **Repudiation**: Users or even administrators try to deny their individual actions.

  - A malicious admin manipulates the market by deleting image files or comments, but tries to claim it's a system error or some other reason, but it wasn't him

- **Information disclosure**: Data is read to the attacker that he has no right to see.

  - The attacker queries the contents of the entire database with targeted harmful input (for example, when searching, uploading a file, registering or logging in, writing a comment)
  - By exploiting a system misconfiguration or a vulnerable library, an attacker can read the personal data of other users

- **Denial of Service**: One or all components of the system become unavailable.

  - The attacker does not want others to be able to upload an image, so he makes a large number of requests to the system to make it unavailable to others, so only he can sell an image
  - The attacker does not want anyone else to be able to buy images, so he makes the login unavailable for a while, also with a large number of requests, or with incorrect input that can destroy the system

- **Elevation of Privilege**: when someone wants to gain administrator (or other higher) privileges.
  - Mentioned as the last point of the Tampering section: Raises your own rank from ordinary user to administrator level

### Required Security Functionalities

In order to meet security requirements, multiple security functionalities must be designed, implemented and tested. The list of required security functionality can be obtained by analyzing the security requirements and abuse use-cases:

- To use the webshop, a registration and authentication interface must be provided. Authentication on webshops is done with a standard username/email address - password pair.
- Users have two roles: regular user and administrator. Some activities can only be performed by certain user roles, so we need to make sure of the rights before each request
- Administrators are not bound by any restrictions, so logging is important for their accountability
- User data is stored securely and encrypted before channel transmission. If possible, the channel itself is also encrypted (https), and we put the passwords in their database using the appropriate cryptographic procedures
- In all cases, users' inputs are validated and only safe, already tested libraries are used
- We do not show the user any errors in the system, we only inform that a certain function is currently unavailable

## Architecture

### Structure of the architecture

![image](https://user-images.githubusercontent.com/49696952/196004610-baff92f5-de3b-4e6d-b964-1f808bf0f3f3.png)

<details>
<summary>Structure of the architecture code</summary>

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

</details>

### Behaviour of the architecture

For modelling the behaviour of the architecture, we used Sequence diagrams. Sequence diagrams can be used to illustrate the behaviour of different components, and provide a basic understanding of the general flow of the application or component.

The system has three distinct behavioural differences, depending on who's viewing the applciation:

1. **Users** can query Listings, view individual Listing items, but cannot modify or comment on them
2. **Logged-in Users** -in addition to all the options a User is allowed to do- can create new Listings and comment on existing ones.
3. **Admins** on top of all the Logged-in User privileges, Admins can modify and delete both Listings and Users.

#### Authentication flow

![image](https://user-images.githubusercontent.com/49696952/196003478-fee8abdb-e402-4121-9d8b-1b0605cef090.png)

<details>
<summary>Authentication flow code</summary>

```plantuml
@startuml
activate Dashboard
Dashboard -> UserManager : User registration request
activate UserManager
UserManager -> UserDb : Check e-mail is exisitng
activate UserDb
UserDb --> UserManager
deactivate UserDb

alt e-mail is already used
    UserManager --> Dashboard : Notify failed registration
else e-mail is not registered
    UserManager -> UserDb : Save the e-mail and the password
    activate UserDb
    UserDb --> UserManager
    deactivate UserDb
    UserManager --> Dashboard : Notify successful registration
end

Dashboard -> UserManager : Login request
UserManager -> UserDb : Check e-mail and password combination
activate UserDb
UserDb --> UserManager
deactivate UserDb

alt wrong e-mail or password
    UserManager --> Dashboard : Notify failed login
else successful login
    UserManager -> UserManager : Sign in the user
    activate UserManager
    UserManager --> Dashboard : Notify successful login
end

Dashboard -> UserManager : Logout request
UserManager --> UserManager : Sign out the user
deactivate UserManager
UserManager --> Dashboard : Notify logout
deactivate UserManager
deactivate Dashboard

@enduml
```

</details>

#### Listing upload flow

![seq-upload-listing](https://user-images.githubusercontent.com/3056548/195998612-98d09cec-fdcc-4f46-8d3c-52324eafe3cc.png)

<details>
<summary>Listing upload flow code</summary>

```plantuml
@startuml
-> ListingManager : View Listings
activate ListingManager

alt not authenticated user
    ListingManager-> UserManager : is authenticated?
    activate UserManager
    UserManager --> ListingManager : not authenticated
    deactivate UserManager

else authenticated user
    ListingManager-> UserManager : is authenticated?
    activate UserManager
    UserManager --> ListingManager : authenticated
    deactivate UserManager

    alt unsuccessful upload
    ListingManager -> ListingManager : upload Listing
    activate ListingManager
    ListingManager --> ListingManager : unsuccessful upload
    deactivate ListingManager
    <-- ListingManager : error
    else successful upload
    <-- ListingManager
    ListingManager -> ListingManager : upload Listing
    activate ListingManager
    ListingManager --> ListingManager : successful upload
    deactivate ListingManager
    ListingManager -> ListingDb : persist new Listing
    activate ListingDb
    ListingDb --> ListingManager
    deactivate ListingDb
    <-- ListingManager
    deactivate ListingManager
    end
end
@enduml
```

</details>

#### Buy listing flow

![image](https://user-images.githubusercontent.com/49696952/196002996-65d334a5-d83f-4f4c-9185-30ffe9b53282.png)

<details>
<summary>Buy listing flow code</summary>

```plantuml
@startuml
-> ListingManager: Buy listing
ListingManager-> UserManager: is authenticated?


alt not authetnicated

    UserManager--> ListingManager: not authenticated
    <-- ListingManager: error

else authenticated

    UserManager--> ListingManager: authenticated
    ListingManager-> UserManager: is auhorized?

alt admin

    UserManager--> ListingManager: Admin
    <-- ListingManager: error

else user

    UserManager --> ListingManager: User

end

ListingManager-> ListingDB: find listing

alt not found 

    ListingDB --> ListingManager: not found error
    <-- ListingManager: error

else found

    ListingDB --> ListingManager: Listing
    <-- ListingManager: download

end

end
@enduml
```

</details>

#### Comment on listing flow

![image](https://user-images.githubusercontent.com/49696952/196002905-7c946df5-00e2-4242-a4c8-e467074a77b7.png)

<details>
<summary>Comment on listing flow code</summary>

```plantuml
@startuml
-> ListingManager: Comment
ListingManager-> UserManager: is authenticated?


alt not authetnicated

    UserManager--> ListingManager: not authenticated
    <-- ListingManager: error

else authenticated

    UserManager--> ListingManager: authenticated
    ListingManager-> UserManager: is auhorized?

alt admin

    UserManager--> ListingManager: Admin
    <-- ListingManager: error

else user

    UserManager --> ListingManager: User

end

ListingManager-> ListingDB: find listing

alt not found 

    ListingDB --> ListingManager: not found error
    <-- ListingManager: error

else found

    ListingDB --> ListingManager: Listing
    ListingManager-> ListingDB: add comment

alt error

    ListingDB --> ListingManager: error
    <-- ListingManager: error

else success

    ListingDB --> ListingManager: success
    <-- ListingManager: success

end

end

end
@enduml
```

</details>

#### Admin modify or delete listing

![](https://www.plantuml.com/plantuml/png/ZPB1JiKW44NtynNp0yJzYz6dUKlVqWyWPLf9A2GmBFJh9SME6bZCXeJEkVToCxqMjfdh7i0yuPilxEDsjz5kb2zueq1C3_Va_FfvJk4_rMJlXR9eV45R-OCY-yKokMS0i84n9ku3Zdq0W8X_jMPyWQZ4xX0z6ZEGb7FA01GAYKAVCsQeMgRilrh5th0sG1DsZ7KztExZO8appvUEKdGmBEY4RwyNN7rq6FhzTp5hgkrpJn9ucYFqyL1LZSuhpC-xaFCIi_zIslHSHPR--QKk2vMYC1LqRYlpdpt9SMr7tSCt)

<details>
<summary>Admin modify or delete listing code flow</summary>

```plantuml
@startuml
-> ListingManager: Delete/Modify Listing
ListingManager-> UserManager: is authenticated?


alt not authetnicated

    UserManager--> ListingManager: not authenticated
    <-- ListingManager: error

else authenticated

    UserManager--> ListingManager: authenticated
    ListingManager-> UserManager: is authorized?

alt user

    UserManager--> ListingManager: User
    <-- ListingManager: error

else admin

    UserManager --> ListingManager: Admin

end

ListingManager-> ListingDB: find listing

alt not found 

    ListingDB --> ListingManager: not found error
    <-- ListingManager: error

else found

    ListingDB --> ListingManager: Listing
    ListingManager-> ListingDB: Delete/Modify Listing

alt error

    ListingDB --> ListingManager: error
    <-- ListingManager: error

else success

    ListingDB --> ListingManager: success
    <-- ListingManager: success

end

end

end
@enduml
```

</details>

#### Admin modify or delete user

![](https://www.plantuml.com/plantuml/png/ZPB1QiGW48RlynI-GEXzAUqMSjrZ7y34IIiO1HqBxTDNPi5DCqEQ72J2Dv_pZruBsKnr3J2ycFU2-MQZ_S1yCIC697ow9UUNRrCBPh0p-IzBk0LXyxzN-69ifK-CvETMvbvr0u0DP6AYEqtnJWEOzctrEtylwGTmnVCm_CKmvvG1C1Ji-CaJfDsXba68z4cax7_Q69ZMD3m9dlM_hV7cH5wt-YXaHjZUc3i821WTA9SzJXUp-EYK5p9EZvjTKctCev5n4YrqZ0ESoCRmaP8t8XIZlKgcaG-VOJKQjtFKmjaifSupbdAawemUI1wXb-WNsvThM-eQVW40)

<details>
<summary>Admin modify or delete user code flow</summary>

```plantuml
@startuml
-> UserManager: Delete/Modify user
activate UserManager
UserManager-> UserManager: is authenticated?
activate UserManager


alt not authetnicated

    UserManager--> UserManager: not authenticated
    <-- UserManager: error

else authenticated

    UserManager--> UserManager: authenticated
    deactivate UserManager
    UserManager-> UserManager: is authorized?
    activate UserManager

alt user

    UserManager--> UserManager: User
    <-- UserManager: error

else admin

    UserManager --> UserManager: Admin
    deactivate UserManager

end

UserManager-> UserDb: find user
activate UserDb

alt not found 

    UserDb--> UserManager: not found error
    <-- UserManager: error

else found

    UserDb--> UserManager: User
    deactivate UserDb
    UserManager-> UserDb: Delete/Modify user
    activate UserDb

alt error

    UserDb--> UserManager: error
    <-- UserManager: error

else success

    UserDb--> UserManager: success
    deactivate UserDb
    <-- UserManager: success
    deactivate UserManager

end

end

end
@enduml
```

</details>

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
