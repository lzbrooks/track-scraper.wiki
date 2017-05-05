## Music Database Structure

Initial sketch:  

    Table artists
    ----
    name
    description
    homepage

    Table albums
    ----
    List(artists)
    name
    release_date
    description
    List(genres)
    picture_link
    List(tracks)
    List(associations)

    Table tracks
    ----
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
    name
    description

    Table associations
    ----
    name
    description

### References

[MusicBrainz Database Schema](https://musicbrainz.org/doc/MusicBrainz_Database/Schema)  


## MongoDB and Django

### Tutorials

[Django + MongoDB  = Django REST Framework Mongoengine](https://medium.com/@vasjaforutube/django-mongodb-django-rest-framework-mongoengine-ee4eb5857b9a)  
[Build Your First Python and Django Application](https://scotch.io/tutorials/build-your-first-python-and-django-application)  
[Writing your first Django app](https://docs.djangoproject.com/en/1.11/intro/tutorial01/)  
[Using MongoDB as your primary Django databse](https://staltz.com/djangoconfi-mongoengine/#/)  

### Mongoengine

[Mongoengine vs PyMongo for Django](http://stackoverflow.com/questions/31552914/use-pymongo-in-django-directly) mongoengine wins (ORM implementation)  
[Mongoengine Django model integration](http://stackoverflow.com/questions/40602640/managing-databases-in-django-models-sqlite-and-mongoengine)

[Mongoengine Docs](https://django-mongodb-engine.readthedocs.io/en/latest/)  
[Mongoengine homepage](http://mongoengine.org)

### Django

[Django logger code](https://github.com/metakermit/fail-nicely-django)  

## Deploying to Heroku

### MongoDB
[Guide for using MongoDB and deploying to Heroku](https://forum.freecodecamp.com/t/guide-for-using-mongodb-and-deploying-to-heroku/19347)  
[MongoDB Hosting: Database-as-a-Service by mLab](https://mlab.com/)  

### Django
[Configuring Django Apps for Heroku](https://devcenter.heroku.com/articles/django-app-configuration#migrating-an-existing-django-project)  
[Deploying Python and Django Apps on Heroku](https://devcenter.heroku.com/articles/deploying-python)  
[Heroku Django Starter Template](https://github.com/heroku/heroku-django-template)  

### Django Heroku Background Cron Jobs
[Background Tasks in Python with RQ](https://devcenter.heroku.com/articles/python-rq)  
[Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)  
CURRENT SOLUTION: [set up](http://stackoverflow.com/questions/573618/django-set-up-a-scheduled-job) a [custom base command](https://docs.djangoproject.com/en/1.11/howto/custom-management-commands/) and run it with [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler) instead of a dedicated worker dyno

#### Django Crontab
([Commit attempt](https://github.com/lzbrooks/track-scraper/commit/6a560fa4d0099d83304324cebf9169290ba8a114))  
[Persistent background task Django + Heroku](http://stackoverflow.com/questions/28119232/persistent-background-task-django-heroku)  
[django-crontab](https://github.com/kraiz/django-crontab)  

#### Django Background Tasks
([Commit of attempt](https://github.com/lzbrooks/track-scraper/commit/909239d8bb9b61aad6b5697c6e6eb7ad09217b75))  
[Django Background Tasks Github Repo](https://github.com/arteria/django-background-tasks)  
[How can I schedule Django background task in Heroku without using Credit card or without money?](http://stackoverflow.com/questions/41907331/how-can-i-schedule-django-background-task-in-heroku-without-using-credit-card-or)  
[Django Background Tasks](http://django-background-tasks.readthedocs.io/en/latest/)  
