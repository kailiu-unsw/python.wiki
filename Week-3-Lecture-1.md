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