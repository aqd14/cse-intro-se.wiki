![](http://www.opa.msstate.edu/identity/images/msstate-maroon.png)

## Welcome to the Introduction to Software Engineering wiki!
This is the repository for **GROUP 1** Software Engineering class. The project involves making a Twitter-like website that supports basic Twitter functionalities. All discussion and documentation concerning the project can be found in this GitHub repository. Software process followed is the agile methodology.

# Team Members
| Names               | GitHub username          | Student ID  |
| ------------------- |:------------------:      | -----------:|
| Quoc Anh Do         | `aqd14`                  | 40032571    |
| Team member 1       | `chris`                  | 27630190    |
| Team member 2       | `alex`                   | 40000926    |
| Team member 3       | `LineG`                | 27280076    |


## Overview
Everything is open source from the group meetings to the user stories. They are/will be posted on the wiki page shortly.
To be able to run your own instance of this project, certain dependencies are require such as laravel.

To run an instance of this project, certain dependencies must be installed: php 7.1+ 
1. Install the project
2. Open the project in the terminal
3. Create your own instance of .env by copying .env.example and change the .env file to use sqlite
4. Create the database/database.sqlite file to create the database
5. Run "composer install" in the terminal
5. Run "php artisan key:generate" in the terminal
6. Run "php artisan migrate:fresh --seed" in the terminal
7. Run "php artisan serve" in the terminal
8. Navigate to the hosted website (http://localhost:8000 by default)
