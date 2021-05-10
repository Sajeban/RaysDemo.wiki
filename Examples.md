<h1>Grade Calculation</h1>
</pre>
speak "Enter marks"
marks = input as int
if marks>=75
speak "A"
elseif marks>=60
speak "B"
elseif marks>=50
speak "C"
elseif marks>=35
speak "S"
else
speak "W"
endif

<pre>

<h1>Finding Leap Year</h1>
<pre>
//Finding leap year
repeat 5 times
printline "Enter year"
year = input as int
if year % 4 == 0
if year % 100 equals 0
if year % 400 == 0
printline year + " is leap year"
else
printline year + " is not leap year"
endif
else
printline year + " is leap year"
endif
else
printline year + " is not leap year"
endif
endrepeat
</pre>