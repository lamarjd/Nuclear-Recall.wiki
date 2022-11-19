Welcome to the Don't-Forget-The-Milk wiki!

# DB SCHEMA
![image](https://user-images.githubusercontent.com/98356168/200944795-ab157428-83ba-4ba1-af8c-369dab9a9407.png)


# Useful links

* [Trello board](https://trello.com/b/bBuxjXGN/dont-forget-the-milk)
* [github repo](https://github.com)
* [Figma design](https://www.figma.com/file/FYtPXUDZwTOwUi9WQqmhpn/Milk?node-id=0%3A1)
* [Burn-down list notes](https://docs.google.com/document/d/1yT5tGWx1Zom6dTdVCwyHrkhucAtR6a-cQk6xc8_5KiI/edit)
* [Scorecard](https://docs.google.com/spreadsheets/d/1Mme9FICYm8-np6uyO4AM5U6aXSuTEPuZh6sMCuF47ug/edit#gid=1641470334)


# User Stories
## Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Tasks
     
* As an authorized user, in `/tasks`,  I can create a task and the task will be loaded onto the screen where I can view it with no major issues.  After creation, I can set a due date for the task with the Due Date not being required, but simply optional. The layout of the site will be easy for me, a person who struggles with technology, to navigate.  This will assist me in carrying out any projects or goals in my personal or business life. I can easily list out the tasks that I need to carry out.  In the `/tasks/:id` I can update or delete the tasks as needed.  After I mark the task as complete the task will disappear from my uncompleted task section and appear in a completed task section. This completed section can be viewed in `/tasks/complete`     

## Lists

* As an authorized user I can create groups of tasks (called lists) at will (lists being optional for each task) in `/lists`.  Similar to before this will be easy for myself, a person who struggles with organization, to achieve.  In addition, despite this second layer of complexity myself, who is not 
comfortable with computers, will feel at ease.  I can add an already created task to my new list via `/lists/:id`. I will also be able to update the name of list and delete a list via the same endpoint the tasks in the list, and notes, will also be deleted).

## Search

* As an authorized user I can search all tasks using certain letters, words, or combination of words, letters, or any character. The grouping of tasks will change based on the search results in an easy to read manner.  The search arguments, in the search bar, will persist after the search is made, and I can update the character input as needed to modify, or fine tune the search. After I am done with the search I can hit a reset button and all the original tasks will reappear onto the screen.  

## Notes

* As the original author of my task I will be able to write notes about the task at will via the `/tasks/:id` url endpoint.  These notes will appear in an intuitive area of the screen called the task details window. The layout of the notes will be in such a manner that myself, a person who struggles with organization and technology, will not feel overwhelmed.  I will be able to delete any note that I have created.  



# Getting Started

1. Add onboard/setup notes


