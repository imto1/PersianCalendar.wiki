## Usage:
`<script language="javascript" type="text/javascript" src="js/calendar.js"></script>`

## Functions:
We have 3 categories of functions:

1. **Conversion**

   1. <a href="#jsctp">toPersian()</a>
   2. <a href="#jsctg">toGregorian()</a>

2. **<a href="#jsnow">Now</a>**

3. **Utilities**

   1. <a href="#jsgda">getDateAt()</a>
   2. <a href="#jse">Extract()</a>
   3. <a href="#jsgmd">getMaxDay()</a>
   4. <a href="#jsgdow">getDayOfWeek()</a>
   5. <a href="#jsgly">GregorianLeapYear()</a>
   6. <a href="#jsply">PersianLeapYear()</a>

<br /><br /><br />
>### Conversion
***

* <a id="jsctp"></a>`toPersian()` Converting gregorian date to persian date.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

for String format we have separate function. Because functions in Javascript are nonpolymorphic.

`toPersianByStr()` 

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

_"MM-DD-YYYY"_

_"MM/DD/YYYY"_

Return value: _String_

Eg:
```
var date = toPersian(1987, 1, 19);
var date = toPersianByStr("1-19-1987");        
```

***

* <a id="jsctg"></a>`toGregorian()` Converting persian date to gregorian date.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

for String format:

`toGregorianByStr()` 

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _String_

Eg:
```
var date = toGregorian(1365, 10, 29);
var date = toGregorian("1365/10/29");        
```

<br /><br /><br />
>### Now
***

* <a id="jsnow"></a>`Now()` Current system date in persian.

Return value: String

Eg:
```
let now = new Now();

alert(now.Today());     //Returns Current persian date as string.
alert(now.Year());      //Returns the Year of current persian date as int.
alert(now.Month());     //Returns the Month of current persian date as int.
alert(now.Day());       //Returns the Day of current persian date as int.
```

<br /><br /><br />
>### Utilities
***

* <a id="jsgda"></a>`getDateAt()` Return Year, Month, Day for the specified date in persian.

Arguments:

Integer values for Year, Month and Day

_int Year, int Month, int Day_

Return value: _Integer_

Eg:
```
let getDate = new getDateAt(int Year, int Month, int Day);

var year, month, day;
year = getDate.Year();
month = getDate.Month();
day = getDate.Day();
```

***

* <a id="jse"></a>`Extract()` Extracts the Year, Month, Day from given date.

Arguments:

String format as follow

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
let extract = new Extract("1365/10/29");

var year, month, dat;
year = extract.Year();
month = extract.Month();
day = extract.Day();
```

***

* <a id="jsgmd"></a>`getMaxDay()` Number of days in specified Month.

Arguments:

Integer values for Year and Month

_int Year, int Month_

Return value: _Integer_

Eg:
```
var maxDay = getMaxDay(int Year, int Month);       
```

***

* <a id="jsgdow"></a>`getDayOfWeek()` Return the Day of week for specified date.

Arguments:

String format as follow

_"YYYY-MM-DD"_

_"YYYY/MM/DD"_

Return value: _Integer_

Eg:
```
var weekDay = getDayOfWeek("1365-10-29");       
```

***

* <a id="jsgly"></a>`GregorianLeapYear()` Return the leap year status for gregorian year.

Arguments:

Integer values for Year

_int Year_

Return value: _Boolean_

Eg:
```
if(GregorianLeapYear(2017)){
    //Do something!
}
```

***

* <a id="jsply"></a>`PersianLeapYear()` Return the leap year status for persian year.

Arguments:

Integer values for Year

_int Year_

Return value: _Boolean_

Eg:
```
if(PersianLeapYear(1396)){
    //Do something!
}
```