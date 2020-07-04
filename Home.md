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

### path() argument route
route is a string that contains a URL pattern. When processing a request, Django starts at the first pattern in urlpatterns and makes its way down the list, comparing the requested URL against each pattern until it finds one that matches

### path() argument view
When Django finds a matching pattern, it calls the specified view function with an HttpRequest object as the first argument and any “captured” values from the route as keyword arguments.


## Part2
Create a database
```
python manage.py migrate
```

You can write the model or database in polls/models.py
Each model has a number of class variables, each of which represents a database field in the model.
Each field is represented by an instance of a Field class

By running makemigrations, you’re telling Django that you’ve made some changes to your models (in this case, you’ve made new ones) and that you’d like the changes to be stored as a migration.
```
python manage.py makemigrations polls
```

There’s a command that will run the migrations for you and manage your database schema automatically
```
python manage.py sqlmigrate polls 0001
```

### Playing with API
To invoke interactive Python shell
```
python manage.py shell
```

###Introducing Django admin
```
python manage.py createsuperuser
```
To run,use following command
```
python manage.py runserver
```

## Part 3
With more views
e.g. add this to polls/views.py
```
def detail(request, question_id):
    return HttpResponse("You're looking at question %s." % question_id)
```

e.g. add this to polls/urls.py
```
# ex: /polls/5/
    path('<int:question_id>/', views.detail, name='detail'),
```

e.g. {{questions}} means the value of the variable question






