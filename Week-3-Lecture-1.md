# Week 3 Lecture Summary

## Lecture 11 Excel File Processing

### Python Modules for Excel Processing
* xlrd: reading data and formatting from .xls files
* xlwt: writing data and formatting to .xls files
* xlutils
``` python
import xlrd
from xlrd import open_workbook
from xlrd import open_workbook as ow

#wb = open_workbook('simple.xls')
wb = ow('simple.xls')
#for s in wb.sheets():
#    print 'Sheet:',s.name

sheet=wb.sheets()[0]
for row in range(sheet.nrows):
    for col in range(sheet.ncols):
        print sheet.cell(row,col).value,"\t"
    print("\n")



#py2exe
#pyinstaller
```

``` python
import xlwt
book = xlwt.Workbook(encoding='utf-8')

sheet1= book.add_sheet("ShowMeThePower")

sheet1.write(1,1,"Python is Great!")
sheet1.write(2,1, "Dominance")
sheet1.write(3,1, "Test")

book.save("trial.xls")
print '-_-'
```

``` python
import xlsxwriter
#https://xlsxwriter.readthedocs.io/example_images.html

# Create an new Excel file and add a worksheet.
workbook = xlsxwriter.Workbook('images.xlsx')
worksheet = workbook.add_worksheet("I love python")

# Widen the first column to make the text clearer.
worksheet.set_column('A:A', 30)

# Insert an image.
worksheet.write('A2', 'Insert an image in a cell:')
worksheet.insert_image('B2', 'jibo-robot.JPG')

workbook.close()
```

``` python
sheet1 = book.add_sheet("ShowMeThePower")
for col in xrange(1,10):
    for row in xrange(col,10):
        sheet1.write(row-1, col-1, row*col)
book.save("WriteAlot.xls")
print '-_-!'


###write xlsx format example
import xlsxwriter
workbook = xlsxwriter.Workbook('99matrix.xlsx')
worksheet = workbook.add_worksheet("99maxtrix")

for col in xrange(1,10):
    for row in xrange(col,10):
        #sheet1.write(row-1, col-1, row*col)
        worksheet.write(row-1, col-1, "%s*%s=%s"%(row,col, row*col))
workbook.close()
```
## Lecture 17 Dynamic website using Django 

```
django-admin startproject mysite
```

```
python manage.py migrate
```

```
python manage.py runserver
```

``` python
Last login: Mon Jul 23 16:07:08 on ttys000
server:~ kailiu$ cd /Users/kailiu/Desktop
server:Desktop kailiu$ django-admin startproject mysite
server:Desktop kailiu$ cd mysite
server:mysite kailiu$ python3 manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying sessions.0001_initial... OK
server:mysite kailiu$ python3 manage.py runserver
Performing system checks...

System check identified no issues (0 silenced).
July 25, 2018 - 03:02:30
Django version 2.0.7, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
[25/Jul/2018 03:02:39] "GET / HTTP/1.1" 200 16348
[25/Jul/2018 03:02:39] "GET /static/admin/css/fonts.css HTTP/1.1" 200 423
[25/Jul/2018 03:02:39] "GET /static/admin/fonts/Roboto-Bold-webfont.woff HTTP/1.1" 200 82564
[25/Jul/2018 03:02:39] "GET /static/admin/fonts/Roboto-Light-webfont.woff HTTP/1.1" 200 81348
[25/Jul/2018 03:02:39] "GET /static/admin/fonts/Roboto-Regular-webfont.woff HTTP/1.1" 200 80304
```


在mysite/mysite目录下新建view.py,输入下面的代码
```
from django.http import HttpResponse

def hello(request):
    return HttpResponse("I love Python! ^-^")
```
### 第一个动态页面：获取时间
url.py
```
from django.conf.urls import url
from django.contrib import admin
from mysite.views import hello,current_datetime
urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^hello/$', hello),
    url(r'^time/$', current_datetime),
]
```
view.py
```
from django.http import HttpResponse
import datetime


def hello(request):
    return HttpResponse("I love Python! ^-^")

def current_datetime(request):
    now = datetime.datetime.now()
    html = "<html><body>It is now %s.</body></html>" % now
    return HttpResponse(html)
```

view.py
```
from django.template import Template, Context

def LovePython(request):

    now = datetime.datetime.now()
#fp = open('C:\Users\Dr.He\Desktop\Courses\Python\Lecture 17 - Django\mysite\mysite\static\ILovePythonTemplate.html')
    fp = open('/home/ilovepython666/mysite/mysite/static/ILovePythonTemplate.html')

    t = Template(fp.read())
    fp.close()

    html = t.render(Context({'current_date': now}))
    return HttpResponse(html)
```
url.py
```
from django.conf.urls import url from django.contrib import admin
from mysite.views import hello, current_datetime,LovePython
urlpatterns = [
url(r'^admin/', admin.site.urls), url(r'^hello/$', hello), url(r'^time/$', current_datetime),
url(r'^love/$', LovePython), ]
```
在static/ILovePythonTemplate.html里面写入 
```
<html>
<body>
<h1>I love python</h1>
<b>Jibo He</b><br> {{ current_date }} </body>
</html>
```