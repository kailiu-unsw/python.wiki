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

### Django Apps
* An app is a folder with Python files.
* With Django, an app is a component.
* Each app fits a specific purpose.
### Examples of Possible Apps
* Blog
* Forum
* Wiki
### Create a Django app
```
cd /Users/kailiu/Desktop
cd wisdompets/
ls
```

Regular | String That Matches
---|---
ducky | rubber ducky
\d | 1
\d+ | 12 ounces
^admin/ | admin/inventory/item
suffix$ | anything-suffix
^$ | 
* ducky anywhere found in the string
* \d single digit character
* \d+ one or more digit characters
* python.org

``` python
url patterns = [
   url(r'^$', views.home, name='index'),
]
*  r raw string
```

### Template Syntax
* {{ variable }}
* {% tag %}

Are used for for loops, ifs, structural elements as well as some control logic

* {{ variable | filter }}

