# Project R_AWS - PhotoSite in Ruby on Rails deploying to AWS.
## 1) Objective
   The main purpose of the project is to create a photo-sharing web application using Ruby on Rails by making use of SQLite database to store photos and 
   deploy the application into AWS EC2.
### Introduction
    Through this project, a photosite application is developed using Ruby on Rails(RoR) and SQLite Database. The application has 2 UI pages.

    The first page has a USER’s first name and last name URL: user/index
    Photo of the users and the comments, time of the comment, and name for the person who made the comment URI:
    photo/index/:id Initially, the user lands on the first page which has the names of all users which are fetched from the database. Each name is a 
    hyperlink that redirects to the 2nd page.
## 2)Demonstration of Application
### 2.1) Creating the Docker image

* Create a Dockerfile in your project repository and add the following set of code
   
