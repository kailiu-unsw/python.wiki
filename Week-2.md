# Lecture 5 Loops & Iterations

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