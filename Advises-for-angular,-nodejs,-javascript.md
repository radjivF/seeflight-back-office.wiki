#General bugs with javascript

## Javascript 64bits
Javascript apparently uses 64-bit floating point numbers internally depend of the browser

## JavaScript has two distinct values for nothing, null and undefined.

undefined

undefined means, value of the variable is not defined. JavaScript has a global variable undefined whose value is "undefined" and typeof undefined is also "undefined". Remember, undefined is not a constant or a keyword. undefined is a type with exactly one value: undefined. Assigning a new value to it does not change the value of the type undefined.

8 Ways to get Undefined:
A declared variable without assigning any value to it.
Implicit returns of functions due to missing return statements.
return statements that do not explicitly return anything.
Lookups of non-existent properties in an object.
Function parameters that have not passed.
Anything that has been set to the value of undefined.
Any expression in the form of void(expression)
The value of the global variable undefined
null

null means empty or non-existent value which is used by programmers to indicate “no value”. null is a primitive value and you can assign null to any variable. null is not an object, it is a primitive value. For example, you cannot add properties to it. Sometimes people wrongly assume that it is an object, because typeof null returns "object".

Btw, null == undefined ref: history of typeof null

## the differences between == and ===

The simplest way of saying that, == will not check types and === will check whether both sides are of same type. So, == is tolerant. But under the hood it converts to its convenient type to have both in same type and then do the comparison.

=== compares the types and values. Hence, if both sides are not same type, answer is always false. For example, if you are comparing two strings, they must have identical character sets. For other primitives (number, boolean) must share the same value.

Rule for implicit coercion: Comparison by using == does implicit type conversion under the hood. And rules for implicit coercion are as follows-

If both operands are same type use ===
undefined == null
If one operands is string another is number, convert string to number
If one is boolean and another is non-boolean, convert boolean to number and then perform comparison
While comparing a string or number to an object, try to convert the object to a primitive type and then try to compare
Be careful while comparing objects, identifiers must reference the same objects or same array.

##How would you compare two objects in JavaScript?

Basics: JavaScript has two different approaches for testing equality. Primitives like strings and numbers are compared by their value, while objects like arrays, dates, and user defined objects are compared by their reference. This means it compares whether two objects are referring to the same location in memory.

Answer: Equality check will check whether two objects have same value for same property. To check that, you can get the keys for both the objects. If the number of properties doesn't match, these two objects are not equal. Secondly, you will check each property whether they have the same value. If all the properties have same value, they are equal.

or use lodash

## this, What the heck is this in JavaScript?

Answer: At the time of execution of every function, JavaScript engine sets a property to the function called this which refer to the current execution context. this is always refer to an object and depends on how function is called. There are 7 different cases where the value of this varies.

In the global context or inside a function this refers to the window object.
Inside IIFE (immediate invoking function) if you use "use strict", value of this is undefined. To pass access window inside IIFE with "use strict", you have to pass this.
While executing a function in the context of an object, the object becomes the value of this
Inside a setTimeout function, the value of this is the window object.
If you use a constructor (by using new keyword) to create an object, the value of this will refer to the newly created object.
You can set the value of this to any arbitrary object by passing the object as the first parameter of bind, call or apply
For dom event handler, value of this would be the element that fired the event

#General bug with angular

##Dom ready but nothing happens

Courant bug is in general about a problem with the refreshing of the Dom to check it use Jquery document ready function:
https://learn.jquery.com/using-jquery-core/document-ready/

##Be careful with directive
directive is not everytime the solution

##Function Angular conflict
Don't call you own function with "ng-something", just don't

##Can the angular application be initialized on only HTML element or ANY element?
Ans: ANY element

##Can an HTML page have multiple “ng-app” directive for bootstrapping multiple AngularJS application?
Ans: Yes
With more than one ng-app in an HTML document (an HTML page), are they automatically initialized? D

##the angularJS application initialization process with multiple ng-app in an HTML document/page.
Only one AngularJS application can be auto-bootstrapped. The first ‘ng-app’ found in the document will be used to define the root element to auto-bootstrap as an application. To run multiple applications in an HTML document, one must manually bootstrap them using angular bootstrap service. 

##Steps involved in bootstrapping an angular application
*Determine the element consisting of ng prefixes with “app”
*Check whethar an angular app already exists on the element
*Compile & link with the help of dependencies such as rootScope injected (used for linking).

##Can angular applications (ng-app) be nested within each other?
Ans: No

##What are various possible prefixes such as “ng-” using which Angular directives (for example, ng-app) can be defined?
Ans: “ng-”, “data-ng-”, “ng:”, “x-ng-”

##various possible ways angular application can be initialized
On an element, one could either put simply the attribute such as (ng-app, data-ng-app, ng:app, x-ng-app) or put the named attribute such as (ng-app=”demoApp”).

##multi-plicate angular applications be bootstrapped using same element
Just don't. An error is thrown such as “App Already Bootstrapped with this Element”

##Jquery and Angular

An important point to note is that whatever we do with jQuery can be done with Angular directives with much less code. So, before using jQuery try to figure out if the same thing can be done in a better way without any DOM manipulation. Try to minimize the use of jQuery with Angular.

#General bug with Nodejs

##windows suck when you want to install  
(TODO)

##Sudo problem on Unix System

```
sudo chown -R `whoami` /usr/local/lib/node_modules
```
#yeoman

If you have this problem:
````                          ^
Error: EACCES: permission denied, mkdir '/Users/radjiv/.config/configstore'
    at Error (native)
    at Object.fs.mkdirSync (fs.js:789:18)
    at Function.sync (/usr/local/lib/node_modules/yo/node_modules/configstore/node_modules/mkdirp/index.js:71:13)
    at Object.create.all.get (/usr/local/lib/node_modules/yo/node_modules/configstore/index.js:41:13)
    at Object.Configstore (/usr/local/lib/node_modules/yo/node_modules/configstore/index.js:27:44)
    at new Insight (/usr/local/lib/node_modules/yo/node_modules/insight/lib/index.js:36:34)
    at Object.<anonymous> (/usr/local/lib/node_modules/yo/lib/cli.js:117:15)
    at Module._compile (module.js:444:26)
    at Object.Module._extensions..js (module.js:462:10)
    at Module.load (module.js:339:32)
```
the solution is:
```
chown -R $USER:staff ~
```
##Other problems

npm is always the answer 