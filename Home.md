#Welcome to the Make-it-real!

## What is make it real?
- Make it real is a site where users can post things that they have made for people to purchase.
- Users will be allowed to creating postings for others to buy as well as comment on others postings if they would like to leave a review.

## How to Start the Dev Environment
- Create database with psql
- Add variables to `.env` file using the format of the provided `.env.example` file
- Run `npm install`
- Migrate the database:
   - Run `npx dotenv sequelize db:migrate`
- Seed the database:
  - Run `npx dotenv sequelize db:seed:all`
- Run `npm start`
- Navigate to your localhost:3000 and localhost:5000
- Profit

## Technologies Used
- Express.js
- Node.js
- Sequelize
- CSS
- Javascript
- React/ Redux

## The Site
https://make-it-real.herokuapp.com/

## The Wiki
https://github.com/Bergan404/Make-it-real/wiki
