## Music Database Structure

Initial sketch:  

    Table artists
    ----
    id (primary key)
    name
    description
    homepage

    Table albums
    ----
    id (primary key)
    List(artists)
    name
    releasedate
    description
    List(genres)
    picture_link
    List(tracks)
    List(associations)

    Table tracks
    ----
    id (primary key)
    name
    List(artists)
    description
    playtime
    lyrics
    language
    youtube_link
    List(original_tracks)
    List(associations)

    Table genres
    ----
    id (primary key)
    name
    description

    Table associations
    ----
    id (primary key)
    name
    description

### References

[MusicBrainz Database Schema](https://musicbrainz.org/doc/MusicBrainz_Database/Schema)  


## MangoDB and Django

### Tutorials

[Django + MongoDB  = Django REST Framework Mongoengine](https://medium.com/@vasjaforutube/django-mongodb-django-rest-framework-mongoengine-ee4eb5857b9a)  
[Build Your First Python and Django Application](https://scotch.io/tutorials/build-your-first-python-and-django-application)

### Mongoengine

[Mongoengine Docs](https://django-mongodb-engine.readthedocs.io/en/latest/)  
[Mongoengine homepage](http://mongoengine.org)

### Deploying to Heroku

[Guide for using MongoDB and deploying to Heroku](https://forum.freecodecamp.com/t/guide-for-using-mongodb-and-deploying-to-heroku/19347)  
[MongoDB Hosting: Database-as-a-Service by mLab](https://mlab.com/)  
