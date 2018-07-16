### Django Provides
* Object-relational mapping (ORM)
* URL routing
* HTML templating
* Form handling
* Testing
### Django Is Not
* A programming language
* A web server

### Create a Django project
```
django-admin.py startproject wisdompets
```
manage.py
* `shelter/_init_.py`: Runs commands
* `shelter/wsgi.py`:Tell Python that the folder contains Python files
* `shelter/settings.py`:Provides a hook for web servers
* `shelter/urls.py`:Configures Django
* Routes requests based on URL
### Files-Do NOT Edit
* `manage.py`: Runs commands
* `shelter/_init_.py`: Tells Python that the folder contains Python files
* `shelter/wsgi.py`: Provides a hook for web servers
* `shelter/settings.py`:Configures Django
* `shelter/urls.py`: Routes requests based on URL