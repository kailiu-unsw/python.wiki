# Week2 Lecture Code
## Lecture 5 - Loops & Iterations

### For Iteration
``` python
for i in[1,2,3,4]:
    print (i)
print("\n")

for i in(1,2,3,4):
    print (i),
print

for i in "I really love python":
    print (i),
print

for i in range(10):
    print (i)
```
### Range
``` python
range(10)

range(1,10,2)

range(10,1,-2)
```
### In-calss Quiz
```
for i in range(10, -2, -2):
    print (i),
```

```
[i for i in range(5, 11)]
```

``` python
import numpy
b = numpy.array(filter(lambda x: x >= 5,range(10)))
print b
```

`filter(lambda x: x >= 5,range(10))`

``` python
>>> a=[ x for x in range(1, 10) if x>5]
>>> print(a)
[6, 7, 8, 9]
>>> c = filter(lambda x: 8>x >= 5,range(10))
>>> print(c)
[5, 6, 7]
```

```
###find the largest number
max(range(10))

maxValue=0
for i in range(10):
    if i >maxValue:
        maxValue=i
print(maxValue)
```

``` python
###calculate the count, sum and average
n=0
sum = 0
for i in range(10):
    n=n+1
    sum=sum+i
average=float(sum)/n
print('''the count is %s, the sum is %s,
the average is %s'''%(n,sum,average))
```

``` python
import numpy
print(numpy.sum(range(10)))
print(numpy.std(range(10)))
print(numpy.average(range(10)))
```

```
###calculate the count, sum and average
n=0
sum = 0
for i in range(10):
    n=n+1
    sum=sum+i
average=float(sum)/n
print('''the count is %s, the sum is %d,
the average is %1.10f'''%(n,sum,average))
```

``` python
### practice, customized email
contacts=["Jibo He",u"何吉波",u"波吉和",u"吉波何"]
title=u"请假"
for name in contacts:
    emailContent=u"""尊敬的老师，

    我是%s同学，非常抱歉，小明病了，我得照顾他。
    请允许我请一年的假期。我依然想得A.

    此致，
         敬礼

    %s
    2018年7月16日
    """%(name,name)
    print emailContent
```
## Lecture 6 - String
```  python
str1 = "Hello"
str2 = 'Python' * 3
print(str1+" "+str2)

int("123")
```
```  python
int(eval("123.22"))
float("123")
```
### String slicing
```  python
s = "I reallhy looooooove Python"

s[0]

s[0:3]

s[0:10:2]

bbb = "1234567890"

bbb[0:10:2]

ccc = "1234567890"

ccc[-1]

ccc[-5:-1:2]

ccc[::]

ccc[::2]

ccc[1::2]
```

``` python
s = "I love you"
print(s[-1::-1])
```

### Len Function
``` python
fruit = 'banana'
x = len(fruit)
print x
```

``` python
ss = "bananananana"
index=0
while index<len(ss):
    print(index,ss[index])
    index=index+1

for item in ss:print(item)

count=0
for char in ss:
    if char == "a":
        count = count + 1
print count
```

``` python
>>> ss
'banananananana'
>>> ss.upper()
'BANANANANANANA'
>>> ss.upper().lower()
'banananananana'
>>> ss.upper().lower().captalize()

>>> ss.capitalize()
'Banananananana'
```

``` python
>>> ccc="  i love python    \n"
>>> ccc
'  i love python    \n'
>>> print(ccc)
  i love python    

>>> ccc.strip()
'i love python'
>>> ccc.lstrip()
'i love python    \n'
>>> ccc.rstrip()
'  i love python'
```

``` python 
aaa="1234567890"
aaa.find("1")
```

``` python 
>>> ss
'banananananana'
>>> ss.find("a")
1
>>> ss.rfind("a")
13
>>> ss.index("a")
1
>>> ss.index("cc")
Traceback (most recent call last):
  File "<interactive input>", line 1, in <module>
ValueError: substring not found
>>> ss.find("cc")
-1
```

``` python
for index in range(len(ss)):
    if "a" == ss[index]:
        print("a is located at:", ss[index:].find("a") + index)
```

``` python
ilovepython = "i really love python"
for word in ilovepython.split(" "):
    print(word)
ilovephp =ilovepython.replace("python","php")
print(ilovephp)
```

``` python
ss="my email address is liyibo@pku.edu.cn 123";

print (ss[ss.rfind(" ",0,ss.find('@'))+1:ss.find(" ",ss.find('@')):1])
```

``` python
email="from hahaah@hahaah  emmm"
print(email[email[:email.find("@")].rfind(" ")+1:email[email.find("@"):].find(" ")+email.find("@")])


str = 'fhgfh gfghfghgf luozhekai@pku.edu.cn kjhkj hejibo@pku.edu.cn hjgj'
print [i for i in str.split() if '@' in i]
```

## Lecture 7 - List
```
alist = ["a", "b", "c"]
atuple = ("a", "b", "c")
astring="abc"
alist[1] = "python"
print(alist)

# atuple[1] = "python"
# astring[1] = "python"
```
### List & string slicing
Find "python" in list "alist"
```
alist = ["a", ' i really love python', 'c']
alist[1].split()[-1]
```
### List concatenation
``` python
a=[1,2,3]
b=[4,5,6]
c=a+b
print(c)
a.extend(b)
print(a)
a.append([4,5,6])
print(a)
```

``` python
a = [1,2,3]
b = [1,2,3]
c = [4,5,6]

print(a)
a.extend(b)
print(a)
d.append(b)
print(d)

alist = [1,2,3,4,5,6,7,8,9,0]
# Odd Number
alist[::2]
# Even Number
alist[1::2]
# Reverse
alist[-1::-1]

alist.pop(0)
alist.insert(0,1)
alist.reverse()
```

```
print(u"""同学，你真聪明，请教我一下Python，如何把下面得
字符串逆序输出""")
s=['u','o','y',' ','e','v','o','l',' ','I']
s.reverse()
print("".join(s))
```

### Using in as an Operator (Page 22 Lecture 7)
``` python
fhand = open(r'C:\Users\lenovo\Desktop\jibo lecture  script\mbox-short.txt')
for line in fhand:
    if not line.startswith('From'):
        continue
    email=line.rstrip().split()[1]
    print(email)
```

```
From hejibo@ueseo.org Sat Jan 5 09:14:16 2018
From hejibo@ueseo.org Sat Jan 5 09:14:16 2018
1
23
From hejibo@pku.edu.cn Sat Jan 5 09:14:16 2018
```

## Lecture 8 Dictionary
``` python
jjj = {'chuck':1, 'fred':42, 'jan':100}
print jjj
```

``` python
>>> len(cdict)
3
>>> cdict.keys()
[1, 'Xiaoming', 'Jibo']
>>> cdict.values()
[7, 59, 1]
>>> cdict.items()
[(1, 7), ('Xiaoming', 59), ('Jibo', 1)]
>>> len(cdict)
3
>>> cdict.keys()
[1, 'Xiaoming', 'Jibo']
>>> cdict.values()
[7, 59, 1]
>>> cdict.items()
[(1, 7), ('Xiaoming', 59), ('Jibo', 1)]
```
namecount.txt
```
zhen
marquard
cwen
csev
zhen
zhen
csev
marquard
csev
zhen
cwen
```

``` python
fhand=open('namecount.txt','r')
allStrings=fhand.readlines()
##alllines=""
##for line in allStrings:
##    alllines = alllines+line.strip()+" "
##print("^-^!")
##print(alllines)

fhand.close()
print(allStrings)

namecountDict={}
for item in allStrings:
    item=item.strip()
    if item not in namecountDict.keys():
        namecountDict[item]=1
    else:
        namecountDict[item]=namecountDict[item]+1
print namecountDict

# iterate dictionary by key
for key in namecountDict.keys():
    print("name %s appears %s times"%(key,namecountDict[key]))
print("---------------------------------")
for (name,times) in namecountDict.items():
    print("name %s appears %s times"%(name,times))
print("---------------------------------")


# sort by key
keys=namecountDict.keys()
print(keys)
keys.sort()
print(keys)
for key in keys:
    print("name %s appears %s times"%(key,namecountDict[key]))

# sort by value
reversedDict={str(value)+"-"+key:key for (key,value) in namecountDict.items()}
reversedList=reversedDict.keys()
print(reversedList)
reversedList.sort()
print(reversedList)
for key in reversedList:
    print("The one who appeared %sth times is named as  %s" % (key.split("-")[0], reversedDict[key]))

# sort by value only for values under 10
reversedDict={str(value)+"-"+key:key for (key,value) in namecountDict.items()}
reversedList=reversedDict.keys()
print(reversedList)
reversedList.sort()
print(reversedList)
for key in reversedList:
    print("The one who appeared %sth times is named as  %s"%(key.split("-")[0],reversedDict[key]))
```

## Lecture 9 Tuple
``` python
>>> dir(btuple)
['__add__',
 '__class__',
 '__contains__',
 '__delattr__',
 '__doc__',
 '__eq__',
 '__format__',
 '__ge__',
 '__getattribute__',
 '__getitem__',
 '__getnewargs__',
 '__getslice__',
 '__gt__',
 '__hash__',
 '__init__',
 '__iter__',
 '__le__',
 '__len__',
 '__lt__',
 '__mul__',
 '__ne__',
 '__new__',
 '__reduce__',
 '__reduce_ex__',
 '__repr__',
 '__rmul__',
 '__setattr__',
 '__sizeof__',
 '__str__',
 '__subclasshook__',
 'count',
 'index']
>>> dir(btuple)
*** Remote Interpreter Reinitialized  ***
>>> 
(1, 2, '4')
()
1
1
2
4
Traceback (most recent call last):
  File "C:\Users\lenovo\Desktop\jibo lecture  script\tupleDemo.py", line 15, in <module>
    btule[1]=3
NameError: name 'btule' is not defined
>>> 
*** Remote Interpreter Reinitialized  ***
>>> 
(1, 2, '4')
()
1
1
2
4
Traceback (most recent call last):
  File "C:\Users\lenovo\Desktop\jibo lecture  script\tupleDemo.py", line 15, in <module>
    btuple[1]=3
TypeError: 'tuple' object does not support item assignment
>>> btuple.count(1)
1
>>> btuple=(1,1,1,1,1,2,3,2,2,2)
>>> btuple.count(1)
5
>>> btuple.index(3)
6
>>>
```

```
atuple=()
btuple=(1,2,"4")
print(btuple)
print(atuple)

print(btuple[0])
#print(btuple[6])

len(btuple)


for item in btuple:
    print(item)
# demo unmutable property of a tuple
#btuple[1]=3

x=4
y="fred"
#(x,y,z,m)=(4,'fred')


fhand=open('namecount.txt','r')
allStrings=fhand.readlines()
##alllines=""
##for line in allStrings:
##    alllines = alllines+line.strip()+" "
##print("^-^!")
##print(alllines)

fhand.close()
print(allStrings)

namecountDict={}
for item in allStrings:
    item=item.strip()
    if item not in namecountDict.keys():
        namecountDict[item]=1
    else:
        namecountDict[item]=namecountDict[item]+1
#print(namecountDict)


reversedDict={(value,key):key for (key,value) in namecountDict.items()}
reversedList=list(reversedDict.keys())
print(reversedList)
reversedList.sort()
print(reversedList)
for (value,key) in reversedList:
    print("The one who appeared %sth times is named as  %s"%(value,key))
```

```
# sort by key
adict = {"Zhangshangfeng":100,"Xiaoming":69,"Jibo":99}
t=list(adict.items())
t.sort()
print(t)
# sort by value
bdict = {value:key for (key,value) in adict.items()}
t=list(bdict.items())
t.sort()
print(t)

# sort by key
adict = {"Zhangshangfeng":100,"Xiaoming":69,"Jibo":99,"Han meimei":99}
t=list(adict.items())
t.sort()
print(t)
# sort by value
bdict = {(value,key):key for (key,value) in adict.items()}
t=list(bdict.items())
t.sort()
print(t)
```

### Super one-liner solution
``` python
adict = {"Zhangshangfeng":100,"Xiaoming":69,"Jibo":99,"Han meimei":99}
print(sorted([(grade,name) for [name,grade] in adict.items()]))
```

## Lecture 10 Text File Processing
`fhand = open('touch-event-log-file.txt', 'r')`
* mode is optional and should be 'r' if we are planning reading the file and 'w' if we are going to write the file.

``` python
fhand = open("C:\Users\lenovo\Desktop\jibo lecture  script\mbox-short.txt")
count = 0
for line in fhand:
    count = count+1
print("this file has %s lines"%count)
fhand.close()
```

``` python
fhand =open('HelloWorld.txt','a')
#print >>fhand,"I love python"*10000
for i in range(10):
    fhand.write("%s\t"%i)
fhand.close()
```

## Lecture 11 Excel File Processing
