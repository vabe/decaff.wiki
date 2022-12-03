This page contains a information about design and testing processes adhered to during the planning, execution and validation phases.

## Design

The stack consists of five pain parts:

- CPP native parser
- internal Python API
- PostrgreSQL database
- NestJS backend
- NextJS frontend

### CPP Native parser

TODO

### Internal Python API

TODO

### NestJS backend

[NestJS](https://nestjs.com/) is a Node.js framework, a complete development kit that aids in creating efficient, reliable and scalable server-side applications.

#### CRUD operations

TODO Prisma

#### Passport (authn + authz, email verification)

![MicrosoftTeams-image (8)](https://user-images.githubusercontent.com/3056548/205463618-423949f4-95d6-4e17-9dcc-0e220ef048db.png)

#### File upload

TODO

### NextJS frontend

[NextJS](https://nextjs.org/) is one of the more popular frameworks for creating web applications. It is based on the React framework and has a number of baked-in features that improves the development experience as well as speed up production readiness: hybrid static and server rendering, TypeScript support, smart bundling, route pre-fetching and the list goes on.

Within the scope of this project, we did not specifically rely on the Static Site Generation (SSG) even though it could have been used to pre-generate all available listings.

To provide a uniform, yet stylish and modern look for the frontend application, and to speed up the development process, we used [MUI](https://mui.com/). MUI is a comprehensive suite of UI tools and components that are highly customizable.

Querying the backend, we used a combination of tools: axios and ReactQuery. The first, [axios](https://axios-http.com/), is a promise-based HTTP client and as an added benefit, it is isomorphic meaning that it can run in the browser and on the server (node) alike.On the server-side it uses the native node.js `http` module, while on the client (browser) it uses `XMLHttpRequests`. [ReactQuery](https://tanstack.com/query/v4/) is an asynchronous state management tool that supports [stale-while-revalidate](https://www.rfc-editor.org/rfc/rfc5861#section-3) caching mechanism.

To speed up the development process in its initial phases, an entire mocking suite has been assembled using [msw](https://mswjs.io/), a next generation mocking solution that intercepts requests on the network level. The mocks can be turned on and off using an environment variable:

```bash
NEXT_PUBLIC_MOCKING=    # true or false
```

## Tests

### Static analysis

For static analysis, we used [SonarLint](https://www.sonarsource.com/products/sonarlint/), the small sister of SonarQube. SonarLint provides around 5000 different rules covering a wide range of issues, real-time analysis, and unified team rules so all members can work in accordance with the predefined ruleset.

In addition, we also set up ESLint with additional [prettier](https://prettier.io/) support. [ESLint](https://eslint.org/) statically analyses the codebase to find issues during and after development. With around 30 million weekly downloads, this solution can be considered an industry-standard. Most of the frameworks we decided to use for this project have their own predefined ESLint rules and configurations. ESLint

### Dynamic analysis

TODO

### Manual testing

#### Parser

The parser has been tested with all of the provided 3 test files - they can be found under the following location: `cpp_parser/caff_files`.

In addition to the original, correct files, we tried generating a number of additional test files that were used to test the robustness of the parser solution.

- special characters in the filename
- incorrect number of blocks in the filename
- incorrect numeber of fields within a block
- TODO

#### Backend

The backend has been tested using a combination of the integrated [Swagger](https://swagger.io/) solution and Postman.

#### Frontend

The frontend has been tested using a number of different user inputs as well as the mocking server.

### Integrated testing

Each component has been tested separately on its own as well as in conjunction, all them running at the same time.

We defined a heap of user flows that could be reached by anyone using the application. The User can have three distinct behaviors, with increasing capabilities:

1. User
2. Logged-in User
3. Admin user

Increasing capabilities mean that if a User can do something, then all "higher levels" can also do that same thing. This however, is not true in the other direction: if a "Level 3" (Admin) User can do something, that does not mean that a "Level 1" User will be able to do it.

#### User

According to the [Functional requirements](wiki/Home) defined in the Home page of this Wiki, the User (who is not yet logged in) can list the Listings and view individual Listing items. If they want to have access to more features, they can Register.

After successful registration, a verification email is sent out to the provided email address. More information about the email verification can be found in the [NestJS backend](#nestjs-backend) section.

> Tested the register functionality with different users, different email addresses and names. Also tested the verification process on different accounts, different email addresses ([temporary](https://temp-mail.org/en/) and Gmail), tested the JWT token validation, and validated the changes from the connected database.

#### Logged-in User

Once the user created an account, they can log in using the provided credentials.

> Tested:
>
> - log in with different users
> - log in with different email addresses
> - log in with invalid email addresses
> - log in with incorrect email address and password combinations.

Following a successful login, user can not only view listings, but they can also comment on them as well as "Purchase" them. Purchasing a listing creates a new entry in a History table.

> Tested:
>
> - only signed-in users can comment
> - only signed-in users can purchase
> - users cannot purchase the same Listing twice
> - users can purchase Listings created by other users
> - users can comment on Listings created by other users

Signed-in users also have the ability to Upload Listings. Uploading a listing will create a new Media and Listing entry, link them together, and persist it in the database.

> Tested:
>
> - only signed-in users can navigate to the upload page
> - only signed-in users can upload
> - listing must have a title
> - listing can have a price (if not provided, it will default to 0)
> - file size must be under a predefined limit (can be configured using an environment variable)
>   - checked frontend verification
>   - checked backend verification
> - incorrect file type
> - incorrect CAFF file (returns "Parsing error: please provide a valid CIFF or CAFF file.")
> - listing cannot have negative pricing
> - frontend displays correct success messages
> - frontend displays correct error messages

They can also comment, purchase and then download listings.

> Tested:
>
> - only logged-in users can comment
>   - frontend does not show input field
>   - backend does not allow POST
> - only logged-in users can purchase
>   - frontend does not show button
>   - backend does not allow POST
> - only logged-in users can download
>   - frontend does not allow navigation to the History page where Listings could be downloaded from
>   - frontend does not show the download button
>   - backend does not allow GET for the History items
>   - backend does not allow GET for download

Finally, logged-in users can modify their own data.

> Tested:
>
> - only logged-in users can see their Account
> - only logged-in users can modify their Account
> - users can only modify their own details

#### Admin user

On top of the Logged-in User permissions, the Admin user has the following enabled:

- modify Listing
- delete Listing
- delete Comment
- modify User
- delete User

> Tested:
>
> - only Admin user can modify Listing
>   - frontend does not show the Edit button
>   - frontend does not show the Edit page
>   - backend does not allow the Edit operation
>   - backend does not allow updating the Listing
> - only Admin user can delete Listing
>   - frontend does not show the Delete button
>   - backend does not allow the Delete operation
> - only Admin user can delete Comment
>   - frontend does not show the Delete button
>   - backend does not allow the Delete operation
> - only Admin user can modify User
>   - frontend does not show the Modify button
>   - frontend does not show the Modify page
>   - backend does not allow the Modify operation
>   - backend does not allow querying other Users
>   - backend does not allow updating other Users
> - only Admin user can delete User
>   - frontend does not show the Delete button
>   - backend does not allow querying other Users
>   - backend does not allow deleting other Users

## Contribution

| Neptun | Name                  | Contribution |
| ------ | --------------------- | ------------ |
| A1D4QD | Sipula László Márk    | 25           |
| AKCJOP | Varga Zsombor         | 25           |
| CHDV2A | Valent Bence          | 25           |
| YJF7EO | Harmat Dominik Adrián | 25           |
