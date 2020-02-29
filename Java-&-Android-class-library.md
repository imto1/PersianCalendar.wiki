## Usage:
Create an instance of persian calendar class and use its tools:


`PersianCalendar pc = new PersianCalendar();`

## Sub classes:
This class library divided to three sub class by type of function usages.

1. **Convert**

   1. <a href="#ctp">toPersian()</a>
   2. <a href="#ctg">toGregorian()</a>

2. **Now**
   1. <a href="#gn">Today()</a>
   2. <a href="#gy">Year()</a>
   3. <a href="#gm">Month()</a>
   4. <a href="#gd">Day()</a>


3. **Utility**

   1. <a href="#gyo">getYearOf()</a>
   2. <a href="#gmo">getMonthOf()</a>
   3. <a href="#gdo">getDayOf()</a>
   4. <a href="#ey">extractYear()</a>
   5. <a href="#em">extractMonth()</a>
   6. <a href="#ed">extractDay()</a>
   7. <a href="#gmd">getMaxDay()</a>
   8. <a href="#gdow">getDayOfWeek()</a>
   9. <a href="#gly">GregorianLeapYear()</a>
   10. <a href="#ply">PersianLeapYear()</a>

<br /><br /><br />
>### Convert
***

* <a id="ctp"></a>`toPersian()` Converting gregorian date to persian date.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

or String format as follow

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

_"MM-DD-YYYY"_

_"MM/DD/YYYY"_

Return value: _String_

Eg:
```
PersianCalendar pc = new PersianCalendar();

String date = pc.Convert.toPersian(1987, 1, 19);
String date = pc.Convert.toPersian("1-19-1987");        
```

***

* <a id="ctg"></a>`toGregorian()` Converting persian date to gregorian date.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

or String format as follow

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _String_

Eg:
```
PersianCalendar pc = new PersianCalendar();

String date = pc.Convert.toGregorian(1365, 10, 29);
String date = pc.Convert.toGregorian("1365/10/29");        
```

<br /><br /><br />
>### Now
***

* <a id="gn"></a>`Today()` Current system date in persian.

Return value: _String_

Eg:
```
PersianCalendar pc = new PersianCalendar();

String date = pc.Now.Today();       
```

***

* <a id="gy"></a>`Year()` Return the current persian Year.

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int year = pc.Now.Year();       
```

***

* <a id="gm"></a>`Month()` Return the current persian Month.

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int month = pc.Now.Month();       
```

***

* <a id="gd"></a>`Day()` Return the current persian Day.
Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int day = pc.Now.Day();       
```

<br /><br /><br />
>### Utility
***

* <a id="gyo"></a>`getYearOf()` Returns Year for the specified date in persian.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int year = pc.Utility.getYearOf(int Year, int Month, int Day);       
```

***

* <a id="gmo"></a>`getMonthOf()` Returns Month for the specified date in Persian.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int month = pc.Utility.getMonthOf(int Year, int Month, int Day);       
```

***

* <a id="gdo"></a>`getDayOf()` Returns Day for the specified date in persian.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int day = pc.Utility.getDayOf(int Year, int Month, int Day);       
```

***

* <a id="ey"></a>`extractYear()` Extracts the Year from the given date.

Arguments:

String format as follow:

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int year = pc.Utility.extractYear("1365/10/29");       
```

***

* <a id="em"></a>`extractMonth()` Extracts the Month from the date.

Arguments:

String format as follow:

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int month = pc.Utility.extractMonth("1365/10/29");       
```

***

* <a id="ed"></a>`extractDay()` Extracts the Day from the date.

Arguments:

String format as follow:

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int day = pc.Utility.extractDay("1365/10/29");       
```

***

* <a id="gmd"></a>`getMaxDay()` Number of days in specified Month.

Arguments:

Integer values for Year and Month

_int Year, int Month_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int maxDay = pc.Utility.getMaxDay(int Year, int Month);       
```

***

* <a id="gdow"></a>`getDayOfWeek()` Return the Day of week for specified date in persian.

Arguments:

String format as follow:

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
PersianCalendar pc = new PersianCalendar();

int weekDay = pc.Utility.getDayOfWeek("1365-10-29");       
```

***

* <a id="gly"></a>`GregorianLeapYear()` Return the leap year status for gregorian year.

Arguments:

Integer values for Year

_int Year_

Return value: _Boolean_

Eg:
```
PersianCalendar pc = new PersianCalendar();

boolean leap = pc.Utility.GregorianLeapYear(2017);       
```

***

* <a id="ply"></a>`PersianLeapYear()` Return the leap year status for persian year.

Arguments:

Integer values for Year

_int Year_

Return value: _Boolean_

Eg:
```
PersianCalendar pc = new PersianCalendar();

boolean leap = pc.Utility.PersianLeapYear(1396);       
```