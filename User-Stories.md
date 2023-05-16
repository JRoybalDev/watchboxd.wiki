# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form. 
    * When I'm on the Landing page:
        * I would like to see a clickable link on the navbar that will open a signup modal.
            * I would like to be able to enter my email, username, first name, last name and password.
            * I would like the website to log me in upon successful completion of the sign-up form.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form    with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form. 
    * When I'm on the /login page: 
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form. 
    * When I enter invalid data on the log-in form: 
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login modals to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login modals:
       * I can click on a Demo User button to log me in and allow me access as a normal user.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site: 
        * I can log out of my account and be redirected to the landing page.

## Films
### Create Films
* I want to be able to create new Films to add to the site.
    * When I'm on the `/dashboard/film` page:
        * I can prepare and create a new film.
            * If the movie already exists, I should see an error stating so.
    * When I enter invalid data on the create film form: 
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries. 

### Viewing Films
* I want to be able to view all the films on the site when I go to `/films`.
    * All the films will be displayed in a grid so I can see all of their cover photos.
* I want to be able to view a single film when I go to `/films/{film_id}`.
    * When viewing a specific film, I will want to see details about the film as well as the amount of likes, watches and lists the film was added to.
* I want to be able to view all the films I created when I go to `/dashboard/films`.

### Updating Films
* I want to be able to edit the films I added to the site by clicking an edit button associated with the Section.
    * When I'm on the `/dashboard/film/{film_id}` page of the dashboard:
        * I can click "Edit" to make permanent changes to Films I created.
    * When I enter invalid data on the update film form: 
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries. 

### Deleting Films
* I want to be able to delete my films by clicking a delete button associated with the Section.
    * When I'm on the `/dashboard/film/{film_id}` page of the dashboard:
        * I can click "Delete" to permanently delete a Film I have created.

## Lists
### Create Lists
* I want to be able to create new Lists.
    * When I'm on the `/lists` page:
        * I can create a new list.
            * I want to be able to add films, add a description and specify a visibility option (public or private).
    * When I enter invalid data on the list create form: 
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries. 
    * After creating a new list, I want to be brought to the new list using the id of the new list.

### Viewing Lists
* I want to be able to view Lists and the films within the Lists.
    * When I'm on the `/lists` page:
        * I can view all the public lists that are on the site.
    * When I'm on the `/lists/{list_id}` page:
        * I can view a specific list by it's id.
            * If that list is private, I will receive a error stating that it is a private list.
    * When I'm on the `/profile/lists` page:
        * I can view all of the lists that I have created.

### Updating Lists
* I want to be able to edit my Lists by clicking an Edit button when on the the specific list.
    * When I'm on the `/lists/{list_id}` page:
        * I can click "Edit" to make changes to a preexisting list.
            * When editing, I can change the list name, list's description and add/remove films from the list.
    * When I enter invalid data on the create film form: 
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries. 

### Deleting Lists
* I want to be able to delete my lists by clicking a delete button associated with the List.
    * When I'm on `/lists/{list_id}`:
        * I can click "Delete" to permanently delete a Film I have created.

## Likes
### Add a Like to a Film
* I want to be able to add a like to a Film.
    * When I'm on the `/films/{film_id}` page:
        * I want to see a tile that shows a Like or Heart icon that allows me to add a like to the film.

### Viewing Likes
* I want to be able to view all the films that I liked.
    * When I'm on the `/likes` page:
        * I want to be able to see all of the films that I have liked.

### Removing a Like from a Film
* I want to be able to remove my likes associated with the Film.
    * When I'm on the `/films/{film_id}` page of the dashboard:
        * I can click on the Like or Heart icon to remove my Like from a Film.

# BONUSES

## Want to Watch(Similar to Likes)
### Add a Want to Watch to a Film
* I want to be able to add a Want to Watch to a Film.
    * When I'm on the `/films/{film_id}` page:
        * I want to see a tile that shows a icon that allows me to add a Want to Watch to the film.

### Viewing Want to Watches
* I want to be able to view all the films that I Want to Watch.
    * When I'm on the `/watchlist` page:
        * I want to be able to see all of the films that I Want to Watch.

### Removing a Want to Watch from a Film
* I want to be able to remove my Want to Watch associated with the Film.
    * When I'm on the `/films/{film_id}` page:
        * I can click on the icon to remove my Want to Watch from a Film.
    * When I'm on the `/watchlist` page:
        * I can click on one of the films that I Want to Watch which will take me to `/films/{film_id}`:  
            * Here I can click on the icon to remove my Want to Watch from a Film. 

## Watchlist
### Creating a Watchlist
* A Watchlist is automatically created when I make my account.

### Viewing a Watchlist
* I want to be able to view all the films that I want to watch.
    * When I'm on the `/watchlist` page:
        * I want to be able to see all of the films that I Want to Watch.
        * When I click on them, it should direct me to `/films/{film_id}`

### Editing a Watchlist
* I want to be able to edit my watchlist:
    * When I'm on the `/watchlist` page:
        * I want to be able to see two buttons:
            * A button to make the list either public or private.
            * A button to clear the entire watchlist.
        * I want to be able to see a search field that allows me to easily add a film to the watchlist without having to go to the film's detail page.






