## Part 1
Creating a project
```
django-admin startproject mysite
```

Run the server
```
python manage.py runserver
```

Change the port (say to 8080)
```
python manage.py runserver 8080
```

Create a Polls app
```
python manage.py startapp polls
```

You can write your views in polls/views.py
You can include the url patterns in polls/urls.py
In mysite/urls.py, add an import for django.urls.include and insert an include() in the urlpatterns list





