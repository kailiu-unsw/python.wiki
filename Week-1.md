* pycharm
* pyscripter
* Spyder (Python XY)
* visual studio code
* enthought
* PythonXY
* Anoconda

https://wiki.python.org/moin/PythonEditors

链接：https://pan.baidu.com/s/1uoBfR2e3ioPLVM42icSjdg 密码：a4vp

``` python
>>> s="hello"
>>> s='hello'
>>> s3="""hello"""
>>> s==s3
True
>>> s4="Jibo said,'he really moves python'. Great"
>>> s5="""dfasdf
... sdfasdf
... sdf"""
>>> s5
'dfasdf\nsdfasdf\nsdf'
>>> s6="""11'
... """
>>> s7=“sfdasf"
  File "<interactive input>", line 1
    s7=鈥渟fdasf"
       ^
SyntaxError: invalid syntax
>>>
```

``` python
>>> 3^2
1
>>> 3**2
9
>>> power(3,2)
Traceback (most recent call last):
  File "<interactive input>", line 1, in <module>
NameError: name 'power' is not defined
>>> import math
>>> math.pow(3,2)
9.0
>>> 3%2
1
>>> 4%2
0
>>> 5%2
1
>>> 1/2
0
>>> 1.0/2
0.5
>>> 1/2.0
0.5
>>> (0.0+1)/2
0.5
>>> float(1)/2
0.5
>>> int(1.0)/2
0
>>> str("1")/2
Traceback (most recent call last):
  File "<interactive input>", line 1, in <module>
TypeError: unsupported operand type(s) for /: 'str' and 'int'
>>>
```

``` python
>>> s1="1"
>>> int(s1)
1
>>> s2="bbb"
>>> int(s2)
Traceback (most recent call last):
  File "<interactive input>", line 1, in <module>
ValueError: invalid literal for int() with base 10: 'bbb'
>>>
```

``` python
>>> ab=raw_input()
>>> 
>>> ab
u'aa'
>>> ab=raw_input("What's your name?")
>>> ab
u'My name is Li Lei'
>>>
```

``` python
# -*- coding: utf-8 -*-

name=raw_input(u"您的名字是？")
if name=="He, Jibo":
    Renping = 666
else:
    Renping=99
print("The Ren ping of %s is %s"%(name,Renping))
```

``` python
>>> a="何吉波"
>>> b=u"何吉波"
>>> a==b
C:\Users\Dr.He\AppData\Roaming\PyScripter\remserver.py:1: UnicodeWarning: Unicode equal comparison failed to convert both arguments to Unicode - interpreting them as being unequal
  import sys
False
>>> print(a)
浣曞悏娉?
>>> print(b)
何吉波
>>>
```

``` python
# -*- coding: utf-8 -*-

#-------

Hours = raw_input('Hours:')
Rate = raw_input('Rate:')
print(float(Hours) * float(Rate))
```

``` python
>>> print(float(raw_input('Hours:')) * float(raw_input('Rate:')))
22.5
```

```
day=int(raw_input("What is today?"))

if day <=5:
    DayofWeek = "weekday"
else:
    DayofWeek = "Weekend"

print(DayofWeek)
```

``` python
>>> a = 1
>>> a is 1
True
>>> a==1
True
>>> b=0
>>> a and b
0
>>> a or b
1
>>> a & b
0
>>> a | b
1
>>> 1 | 1
1
>>> c=2
>>> (a>b) |(a<c)
True
>>> a>b |a<c
False
>>>
```

``` python
day=int(raw_input("What is today?"))

if day ==1:
    DayofWeek = "Monday"
elif day is 2:
    DayofWeek = "Tue"
elif day is 3:
    DayofWeek = "Wed"
if day ==4:
    DayofWeek = "Thur"
if day ==5:
    DayofWeek = "Friday"
if day ==6:
    DayofWeek = "Sat"
else:
    DayofWeek = "Sun"

print(DayofWeek)
```

期望同学们学的开心[Laugh] 多多讨论。我每节课会帮你们预约的。也欢迎周三和周一带电脑吃午饭debug

请大家千万不要去修改mac内置的python，否则把电脑弄坏了，我也修不好。我会支持mac , pc, linux, python2.X和python3.X的，如果大家感兴趣，我会教大家通过virtualenv实现多版本python共存，虽然这个不应该给新手教

我周一到周四都在中关新园。早上9am到晚上9pm都可以。 我不在公寓里接待现任学生。我们可以找个附近咖啡厅。乐意为你们debug

``` python
try:
    hour=float(input("how many hours have you worked for?\n"))
    rate=float(input("What's your rate\n"))
    payment = hour* rate
    print("Your payment is %s, as your worked for %s hours and paid at the rate of %s"%(payment,hour,rate))
except:
    print ('Cannot calculate the payment')
```

``` python
try:
    hour=float(input("how many hours have you worked for?\n"))
    rate=float(input("What's your rate\n"))

    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2

    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
except:
    print ('Cannot calculate the payment')
```

``` python
try:
    hour=float(input("how many hours have you worked for?\n"))
    rate=float(input("What's your rate\n"))

    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2
except:
    print ('Cannot calculate the payment')
    hour=-1
    rate=-1
    payment=-1
finally:
    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
    #print("I am great")
```

``` python
def isfloat(str):
    """
    isfloat is used to tell whether the string is convertable to a float.
    return 1 if it is convertable to a float, otherwise return 0
    """
    try:
        float(str)
        return 1
    except:
        return 0

try:

    hour=(raw_input("how many hours have you worked for?\n"))
    if not isfloat(hour):
        print ("please input data in the correct format")

    rate=(raw_input("What's your rate\n"))
    if not isfloat(rate):
        print ("please input data in the correct format")
    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2
except:
    print ('Cannot calculate the payment')
    hour=-1
    rate=-1
    payment=-1
finally:
    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
    #print("I am great")
```

``` python
def isfloat(str):
    """
    isfloat is used to tell whether the string is convertable to a float.
    return 1 if it is convertable to a float, otherwise return 0
    """
    try:
        float(str)
        return 1
    except:
        return 0

try:

    hour=(raw_input("how many hours have you worked for?\n"))
    if not isfloat(hour):
        print ("please input data in the correct format")

    rate=(raw_input("What's your rate\n"))
    if not isfloat(rate):
        print ("please input data in the correct format")
    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2
except:
    print ('Cannot calculate the payment')
    hour=-1
    rate=-1
    payment=-1
finally:
    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
    #print("I am great")
```

``` python
try:
    try:
        hour=(input("how many hours have you worked for?\n"))

    except:
        print ("please input data in the correct format")

    try:
        rate=(input("What's your rate\n"))
    except:
        print ("please input data in the correct format")
    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2
except:
    print ('Cannot calculate the payment')
    hour=-1
    rate=-1
    payment=-1
finally:
    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
    #print("I am great")
```

``` python
def isfloat(str):
    """
    isfloat is used to tell whether the string is convertable to a float.
    return 1 if it is convertable to a float, otherwise return 0
    """
    try:
        float(str)
        return 1
    except:
        return 0

try:

    hour=(raw_input("how many hours have you worked for?\n"))
    if not isfloat(hour):
        print ("please input data in the correct format")
    else:
        hour=float(hour)

    rate=(raw_input("What's your rate\n"))
    if not isfloat(rate):
        print ("please input data in the correct format")
    else:
        rate=float(rate)
    if hour<8:
        payment = hour* rate
    else:
        payment = hour* rate*2
except:
    print ('Cannot calculate the payment')
    hour=-1
    rate=-1
    payment=-1
finally:
    print("""Your payment is %s, as your worked for %s
     hours and paid at the rate of %s"""%(payment,hour,rate))
    #print("I am great")
```

``` python
def hello():
    """
    the simpliest function without input parameters and no return
    """
    print "^-^"

def hello1(a):
    '''
    A fucntion with one input variable
    '''
    print(a)

def hello2(a,b=2):
    """
    A function with optional parameters
    """
    print(a,b)

def hello3(a,b=2):
    return a+b

def hello4(a,b=2):
    return a+b,[a,b]

def swap(a,b):
    return b,a
c,[a,b]= hello4(1)

print (c)
print(swap(1,2))
```

``` python
a=2

def Hello():
    global a
    a=1
    print "Hello, Jibo"

Hello()

print a
```

``` python
def greet(lang):
    if lang == 'es':
        print 'Hola'
    elif lang == 'fr':
        print 'Bonjour'
    elif lang == 'cn':
        print u'您好'
    elif lang == 'it':
        print 'ciao'
    else:
        print 'Hello'

greet('es')
greet('fr')
greet('cn')
greet('it')
```

``` python
def pay(hour,rate):
    if hour>8:
        return (hour-8)*rate*1.5+8*rate
    else:
        return hour*rate

hour=float(raw_input("hour:\n"))
rate=float(raw_input("rate:\n"))
payment=pay(hour,rate)
print("The payment is %.1f ."%payment)
```

``` python
salaryCalculator=lambda hour,rate:[(hour-8)*rate*1.5+8*rate if hour>8 else hour*rate]
print(salaryCalculator(12,3))
```

``` python
salaryCalculator=lambda hour,rate:[(hour-8)*rate*1.5+8*rate if hour>8 else hour*rate]
print(salaryCalculator(12,3))
```

``` python
import sys

ver=sys.version_info[0]
while True:
    if ver>2:
        string = input(">")
    else:
        string = raw_input(">")
    if string =="done":
        break
    elif string == "ignore":
        continue
    else:
        print(string)
print("Game over!")
```

``` python
# -*- coding: utf-8 -*-
"""
老师好～我想问一下 如果想求a=1.b=2.c=3的最大值，但是想返回的是c而不是3,应该怎么做呢？是否有对应的函数可以做到？


http://sweetme.at/2013/10/21/how-to-detect-python-2-vs-3-in-your-python-script/

https://stackoverflow.com/questions/483666/python-reverse-invert-a-mapping


For Python 2.7.x
inv_map = {v: k for k, v in my_map.iteritems()}
For Python 3+:
inv_map = {v: k for k, v in my_map.items()}

"""
import sys

aDict={'a':1,'b':2,'c':3}
#print(aDict)

if (sys.version_info > (3, 0)):
    aDictRevised={v: k for k, v in aDict.items()}
else:
    aDictRevised={v: k for k, v in aDict.iteritems()}

maxValue=max(aDict.values())
#print(maxValue)
print(aDictRevised[maxValue])
```

python大作业的一些可能的想法？
 
1.       使用python建立一个个人，实验室，或者公司网站
2.       使用python, django开发一个AB test的网站服务
参考https://github.com/mixcloud/django-experiments
3.       使用python开发一个问卷系统，比如system usability scale
4.       使用Python抓取微博，ratemyprofessor.com, amazon，淘宝等页面
5.       使用Python写一个计算人品的软件
6.       使用Python分析您的实验数据
 
如果您依然期望更多的想法，请参考下面的链接。知道用户需求，您想做啥，比努力做事更重要。何老师非常乐意和您们讨论评分标准，如何得高分，如何做大作业。
https://www.quora.com/What-can-I-do-build-with-Python-Is-Python-better-for-certain-programming-needs-What-can-you-cant-you-do-with-Python