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