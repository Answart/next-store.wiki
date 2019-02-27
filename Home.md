An **e-commerce app** where a user can browse among items with which they can buy or sell. It contains a client app built in [**React**](https://reactjs.org/) using it's [**Next.js**](https://nextjs.org/) framework and GraphQL's [**Apollo**](https://www.apollographql.com/) framework. The server app uses a [**GraphQL**](https://oss.prisma.io/content/graphql-yoga/01-overview/) server with [**Prisma**](https://www.prisma.io/) as the database interface.

User stories
------------

* As an unauthenticated or authenticated user, I can see and search for items in store.
* As an unauthenticated user, I can create an account or sign in.
* As an unauthenticated user, I can request to reset my account password.
* As an authenticated user, I can reset my account password.
* As an authenticated user, I can submit items I want to sell through the store.
* As an authenticated user, I can edit details, such as title and description, of a submitted item.
* As an authenticated user, I can add selections to a submitted item.
* As an authenticated user, I can edit details, such as price and quantity, of a submitted item's selection.
* As an authenticated user, I can delete an item I have submitted to the store.
* As an authenticated user, I can add/remove items from cart and come back later to access them.
* As an authenticated user, I can delete items from cart that I decide I don't want anymore.
* As an authenticated user, I can use a credit card to buy items in cart.
* As an authenticated user, I can view past orders.

Tech Stack and Key Packages
---------------------------

### Server Side

* [GraphQL](https://graphql.org/): Query language for APIs
* [GraphQL Yoga](https://oss.prisma.io/content/graphql-yoga/01-overview/): Express GraphQL server
* [Prisma](https://www.prisma.io/): GraphQL database interface
* [Bcryptjs](https://github.com/dcodeIO/bcrypt.js/): Password hashing
* [JSON Web Token](https://www.jsonwebtoken.io/): User authentication
* [MailTrap](https://mailtrap.io/): Development emailing
* [Postmark](https://postmarkapp.com/): Production emailing
* [nodemailer](https://nodemailer.com/about/): Sending email with NodeJS
* [Stripe](https://stripe.com/): E-commerce API

### Client Side

* [React](https://reactjs.org/): Javascript Framework
* [Next.js](https://nextjs.org/): React Framework for server side rendering/routing/tooling
* [Apollo](https://www.apollographql.com/): GraphQL Framework for Data Management
* [Styled-Components](https://www.styled-components.com/): CSS for styling React component systems
* [Jest](https://facebook.github.io/jest/): Javascript testing
* [Enzyme](https://github.com/airbnb/enzyme): React testing utility
* [Cloudinary](https://cloudinary.com/): Image hosting API