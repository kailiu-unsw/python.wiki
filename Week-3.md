# Week 3 Lecture - Summary

## Lecture 11 - Excel File Processing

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
## Lecture 17 - Dynamic website using Django 
### Code
```
django-admin startproject mysite
```

```
python manage.py migrate
```

```
python manage.py runserver
```
### Set-up a project
Terminal.app
```
Last login: Mon Jul 23 16:07:08 on ttys000
server:~ username$ cd /Users/username/Desktop
server:Desktop username$ django-admin startproject mysite
server:Desktop username$ cd mysite
server:mysite username$ python3 manage.py migrate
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
server:mysite username$ python3 manage.py runserver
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
浏览器里面打开 http://localhost:8000 就可以看见It works!说明配置好了

### 第一个动态页面：获取时间

在mysite/mysite目录下新建views.py,输入下面的代码

``` python
from django.http import HttpResponse

def hello(request):
    return HttpResponse("I love Python! ^-^")
```

修改mysite/mysite目录下urls.py为

``` python
from django.conf.urls import url from django.contrib import admin from mysite.views import hello urlpatterns = [
url(r'^admin/', admin.site.urls),
url(r'^hello/$', hello),
]
```
### 第一个动态页面：获取时间

url.py
``` python
from django.conf.urls import url
from django.contrib import admin
from mysite.views import hello,current_datetime
urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^hello/$', hello),
    url(r'^time/$', current_datetime),
]

```

views.py
``` python
from Djangogo.http import HttpResponse
import datetime

def hello(request):
    return HttpResponse("I love Python! ^-^")

def current_datetime(request):
    now = datetime.datetime.now()
    html = "<html><body>It is now %s.</body></html>" % now
    return HttpResponse(html)
```

浏览器里面输入：http://localhost:8000/hello/
浏览器里面输入：http://localhost:8000/time/
分别可以看见 “I love Python! ^-^” 和 “时间”

### Upload the website to pythonanywhere.com
1. Create an account.
2. `[Web-Apps]`-`[Open-Web-tab]`-`[Add a new web app]`
3. Select a Python Web framework - `"Django"`
4. Select a Python version `"Python 3.6"` Please select your Python version according to your computer set-up. Some of the students use python 3.7, it's okay if you choose Python3.6.
5. Quickstart new Django project - Please name your website "mysite" in default to avoid problems. If you removed mysite before, the files of removed website is still remaining. Please delete the file folder "mysite" and set up a website again. 
6. The website is set up, and you could see "it works" if you go to the website.
7. `[Code]`-`[Source code]`-`[Go to directory]`
8. `[Directories]`-`[mysite]` The directory is `/home/username/mysite/mysite`.
9. You could delete `urls.py` and upload your `urls.py` and `views.py`.
10. Reload your web app, and goto `http://username.pythonanywhere.com/hello/` and `http://username.pythonanywhere.com/time/`

### Template
views.py
``` python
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


在static/ILovePythonTemplate.html里面写入 
``` html
<html>
<body>
<h1>I love python</h1>
<b>Jibo He</b><br> {{ current_date }} </body>
</html>
```

## Lecture 21 Graph with Matplotlib

`pip install numpy`


`pip install matplotlib`

``` 
import numpy as np 	# import numpy
import pylab as pl		# import pylab interface


times = np.arange ( 0, 5, 0.01 ) 	# define x-vector
fun  = lambda x : np.cos (20 *x) * np.exp (- pl.absolute(x) )
		# define some function fun (x)

pl.plot ( times, fun(times) ) 	# plot fun (t) vs. t
pl.xlabel ('time' ) 		# creating x-label
pl.ylabel ('position')		# creating y-label

pl.title ( 'damped oscillation') 	 	# setting the title
pl.show()				 # show the plot
```

```
# -*- coding: utf-8 -*- import pylab
import pylab
import scipy
from pylab import mpl
mpl.rcParams['font.sans-serif'] = ['SimHei']
mpl.rcParams['axes.unicode_minus'] = False #解决保存图像是负号'-'显示为方块的问题 
x = scipy.linspace(-2,2,1000)
y1 = scipy.sqrt(1-(abs(x)-1)**2)
y2 = -3*scipy.sqrt(1-(abs(x)/2)**0.5)
pylab.fill_between(x, y1, color='red')
pylab.fill_between(x, y2, color='red')
pylab.xlim([-2.5, 2.5])

pylab.text(0, -0.4, u'我爱北大', fontsize=24, fontweight='bold', color='white', horizontalalignment='center') 
pylab.axis('off')
pylab.savefig('heart.png') 
fig =pylab.show()
```

```
# -*- coding: utf-8 -*- import pylab
import pylab
import scipy
from pylab import mpl
#mpl.rcParams['font.sans-serif'] = ['SimHei']
#mpl.rcParams['axes.unicode_minus'] = False #解决保存图像是负号'-'显示为方块的问题


from matplotlib.font_manager import FontProperties
font=FontProperties(fname='/Users/hejibo/Desktop/Courses/Python/Final/Lecture 21 - Matolotlib/SimHei.ttf',size=10)
#ax1.set_xticklabels(ability_labels,fontproperties=font)


x = scipy.linspace(-2,2,1000)
y1 = scipy.sqrt(1-(abs(x)-1)**2)
y2 = -3*scipy.sqrt(1-(abs(x)/2)**0.5)
pylab.fill_between(x, y1, color='red')
pylab.fill_between(x, y2, color='red')
pylab.xlim([-2.5, 2.5])

pylab.text(0, -0.4, u'我爱❤️北大', fontsize=24,fontproperties=font, fontweight='bold', color='white', horizontalalignment='center') 
pylab.axis('off')
pylab.savefig('heart.png') 
fig =pylab.show()
```

## Crawler
python 2
```
# -*- coding: utf-8 -*-
import urllib2
response = urllib2.urlopen('http://python.org/')
html = response.read()
print response
print html
```
python 3
```
from urllib import request
response = request.urlopen(r'http://python.org/')
html = response.read()
print (response)
print (html)
```

下载一个网页
```
# -*- coding: utf-8 -*-
import urllib2
request = urllib2.Request('http://ratemyprofessor.com/') #注意大小写
request.add_header("User-Agent", "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1; AcooBrowser; .NET CLR 1.1.4322; .NET CLR 2.0.50727)")
opener = urllib2.build_opener()
response = opener.open(request)     # 获取服务器返回信息
html = response.read()
print html

f = open('myfile.html', 'w')
f.write(html)
f.close()
```

```
# -*- coding: utf-8 -*-
from bs4 import BeautifulSoup
import cPickle as p1


def getNum_students(soup):
 soupParsed = BeautifulSoup(soup)
 Num_students = soupParsed.find("div", {"class":"table-toggle rating-count active"})
   if Num_students is None:
      Num_students = []
    else:
      Num_students = Num_students .text[:-16]

    return  Num_students

def getSchoolNames(soup):
    soupParsed = BeautifulSoup(soup)
    Schoolname = soupParsed.find("h2",{"class":"schoolname"}).text
    if Schoolname is None:
    Schoolname = []
    else:
  Schoolname = soupParsed.find("h2",{"class":"schoolname"}).text
    return Schoolname

reviewfile = '/Users/hejibo/Desktop/Courses/Python/Final/Lecture 22. 爬虫/ratemyprofessor-product-review-1901092-page.data'
f = file(reviewfile)
soup = p1.load(f)
#print soup
f.close()
print(getNum_students(soup))
print(getSchoolNames(soup))
```