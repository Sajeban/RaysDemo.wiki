# Printing Statements
Rays has 3 types of printing statements.<br>
printline-> Prints a statement and moves the cursor to the next line.<br>
e> g : printline "Hello World"<br>
print-> Prints a statement and the cursor stays in the same line<br>
>  print "Hello World"<br>
Speak-> Generates audio as an output<br>
> speak "Hello World"<br>
<h1>Assigning Values</h1>
<pre>
num = 5
value = 5.2
name = "Sajeban"
status = false
</pre>
<h1>Repetition Statements</h1>
<h2>Repeat Statement</h2>
<pre>
repeat 5 times
print "Hello World"
endrepeat
</pre>

<h2>While Statement</h2>
<pre>
x=3
while x > 0
printline "Rays in every line"
x=x-1
endwhile
</pre>

<h1>Conditional Statements</h1>
<h2>If Condition</h2>
<pre>
if condition
//statements
endif
</pre>
<h2>If & Else Condition</h2>
<pre>
if condition
//statements
else
//statements
endif
</pre>

<h2>Multiple Conditions</h2>
<pre>
if condition
//statements
elseif
//statements
//elseif
//statements
else
//statements
endif
</pre>

<h1>Type Casting</h1>
<pre>
number = "5" as int
value = 5 as string
status  = "true" as boolean
temperature = "95.4" as float
</pre>
<h1>Method</h1>
<h2>With Paramters</h2>
<pre>
method identifier with a
//statements
return a
endmethod

call identifier with 1
</pre>
<h2>Without Paramters</h2>
<pre>
method identifier
//statements
return "Hello World"
endmethod

call identifier
</pre>


<h1>Getting Input</h1>
<h2>Shorthand Way</h2>
<pre>
name = input
</pre>
<h2>Calling like a method</h2>
<pre>
name = call input
</pre>

<h1>Case Insensitivity</h1>
<pre>
    //keywords and identifiers are case insensitive
    number1 = 10
    printline Number1
    prIntLINE NuMber1

    //case sensitive for string literals
    //"hi" is not equal to "Hi"

    if "hi" equals "HI"
    speak "Same string"
    else
    speak "different string"
    endif

</pre>

