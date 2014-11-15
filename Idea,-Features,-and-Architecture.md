# CineMatch
***

Do you and your friends love movies? I believe movies are a great form of socializing. That's why I'm creating **CineMatch**. This easy-to-use web app will allow you to conveniently store lists of movies you've watched and want to watch. But that's just getting started. The real purpose of CineMatch is to add your friends as Movie Buddies and compare your lists. Want to know what movie experiences you have in common? Or what movies you're both interested in watching? How about what your friends think of that movie you've been dying to see? Or if any of them own it for you to borrow? Just run the CineMatch feature with your Movie Buddies, and the next step in your cinematic social life will be a piece of cake!

## Features
### Implement This Semester
* Users store movies in **Watched** and **To Watch** lists
* Watched movies include a personal star rating and whether you own it
* Movies can be filtered by genre, average star rating, year, or MPAA rating
* Users can add each other as **Movie Buddies**
* Go to a movie's page and see which of your buddies have watched it (including their star rating and whether they own it), and who wants to watch it
* Movie Buddies can run the **CineMatch** feature with each other
* CineMatch compares the movie lists of two Movie Buddies, and generates the following results:
  * Movies you've both watched. Includes star ratings. _For conversation points_
  * Movies you've watched, and your buddy hasn't (and vice versa). Includes the watcher's rating and whether they own it. _For finding movies to add to your To Watch list, or to ask your buddy to borrow it_
  * Movies you both want to watch. _For a date!_

### Ideal Additions
* Send messages between Movie Buddies, including requests to borrow a movie
* Keep track of who you've lent out your movies to / borrowed from
* Option to write a review, along with your star rating

## Architecture
### Database
MongoDB
### Back-end Server
Node, Express
### Front End
Angular