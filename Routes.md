## Creature Routes
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| GET          | /creatures     | Get navigation for creatures |
| GET          | /creatures/a-z     | Get all creatures listed from a-z |
| GET          | /creatures/lore     | Get all creatures with the lore tag |
| GET          | /creatures/custom     | Get all creatures with the custom tag |
| GET           | /creatures/:creatureId     |  Get a creature by id  |
| POST       | /creatures     | Post a creature     |
| PUT          | /creatures/:creatureId     | Edit a creature    |   (May not be used)
| DELETE | /creature/:creatureId   | Delete a Creature            |  (May not be used)

## User Routes
| Method   | Route   | Purpose               |
| -------------- | ----------- | --------------------- |
| GET           | /users |     Get route for all Users|
| POST          | /users |  Create a new user upon signup |
| PUT           | /users |  Allows users to edit their information |
| DELETE        | /users | Allows a user to delete their account |

  
## Frontend
| Title   |  Purpose               |
| -------------- |  --------------------- |
| creaturaryapp-heroku.com |   Main route to the website/app           |
| /login                   |    Route to the login page                |
| /sign-up                 |    Route to the signup page              |
| /creatures               |    Route for main page when a user has logged in |
| /creatures               |    Route for main page when a user has logged in |
| /creatures/:creatureId   |   Route for page specific to a certain creature  |
| /creatures/lore   |   Route for list of all creatures tagged as lore |
| /creatures/custom   |   Route for list of all creatures tagged as custom  |
| /creatures/a-z   |   Route for list of all creatures a-z  |
| /creatures/favorites   |   Route for a users favorited creatures  |