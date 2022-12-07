---
title: Operator
permalink: /Operator/
---

An Operator is a symbolic representation of a function to be applied on
[operands](https://en.wikipedia.org/wiki/Operand). This application is
called an operation. [Operands](https://en.wikipedia.org/wiki/Operand)
can be [data items](/data_item "wikilink") or
[literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)).

In [expressions](/expression "wikilink") with multiple operators, the
precedence of the evaluation is based on the precedence order and the
associativity within this order. Operators with lower orders are
evaluated first.

### **Examples:**

-   -3^2 is evaluated as (-3)^2 or pow(neg(3), 2) due to the higher
    precedence order of the unary [sub](/Sub "wikilink") operator.
-   a / b \* c is evaluated as (a / b) \* c or mul(div(a,b), c) due to
    the equal order and left to right associativity of the
    [multiply](/mul "wikilink") and [divide](/div "wikilink") operator.
-   a?b:c?d:e is evaluated as a?b:(c?d:e) due to the right to left
    associativity of the immediate if operators.
-   a \|\| b && c is evaluated as a \|\| (b && c) or or(a, and(b, c) due
    to the higher precedence order of the and operator.

Use brackets to overrule the precedence rules.

<table>
<tbody>
<tr class="odd">
<td><p><strong>Operator</strong></p></td>
<td><p><strong>Name</strong></p></td>
<td><p><strong>Order Precedence</strong></p></td>
<td><p><strong>Associativity</strong></p></td>
<td><p><strong>Description</strong></p></td>
<td><p><strong>Equivalent Function</strong></p></td>
</tr>
<tr class="even">
<td><p>+ (unary)</p></td>
<td><p>plus</p></td>
<td><p>0</p></td>
<td><p>right to left</p></td>
<td><p><strong>+</strong>a means a</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>- (unary)</p></td>
<td><p>minus</p></td>
<td><p>0</p></td>
<td><p>right to left</p></td>
<td><p><strong>-</strong>a means -a</p></td>
<td><p><a href="/Sub" title="wikilink">sub</a></p></td>
</tr>
<tr class="even">
<td><p>#</p></td>
<td><p>nrofrows</p></td>
<td><p>0</p></td>
<td><p>-</p></td>
<td><p><strong>#</strong>u means number of rows of unit u</p></td>
<td><p><a href="/nrofrows" title="wikilink">nrofrows</a></p></td>
</tr>
<tr class="odd">
<td><p>^</p></td>
<td><p>power</p></td>
<td><p>1</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>^</strong> b means a to the b-th power</p></td>
<td><p><a href="/pow" title="wikilink">pow</a></p></td>
</tr>
<tr class="even">
<td><p>!</p></td>
<td><p>subitem</p></td>
<td><p>1</p></td>
<td><p>left to right</p></td>
<td><p>a<strong>!</strong>b means subitem(a, b)</p></td>
<td><p><a href="/subitem" title="wikilink">subitem</a></p></td>
</tr>
<tr class="odd">
<td><p>[..]</p></td>
<td><p>array access</p></td>
<td><p>1</p></td>
<td><p>left to right</p></td>
<td><p>a<strong>[</strong>b<strong>]</strong> means lookup(b, a) if b is a data item</p></td>
<td><p><a href="/lookup" title="wikilink">lookup</a></p></td>
</tr>
<tr class="even">
<td><p>[..]</p></td>
<td><p>value</p></td>
<td><p>1</p></td>
<td><p>left to right</p></td>
<td><p>a<strong>[</strong>b<strong>]</strong> means value(a,b) if b is a unit</p></td>
<td><p><a href="/value" title="wikilink">value</a></p></td>
</tr>
<tr class="odd">
<td><p>*</p></td>
<td><p>multiply</p></td>
<td><p>2</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>*</strong> b means a multiplied with b</p></td>
<td><p><a href="/mul" title="wikilink">mul</a></p></td>
</tr>
<tr class="even">
<td><p>/</p></td>
<td><p>divide</p></td>
<td><p>2</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>/</strong> b means a divided by b (spaces are necessary)</p></td>
<td><p><a href="/div" title="wikilink">div</a></p></td>
</tr>
<tr class="odd">
<td><p>%</p></td>
<td><p>modulo</p></td>
<td><p>2</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>%</strong> b means a modulo b</p></td>
<td><p><a href="/mod" title="wikilink">mod</a></p></td>
</tr>
<tr class="even">
<td><p>+(binary)</p></td>
<td><p>plus</p></td>
<td><p>3</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>+</strong> b means a plus b</p></td>
<td><p><a href="/add" title="wikilink">add</a></p></td>
</tr>
<tr class="odd">
<td><p>- (binary)</p></td>
<td><p>minus</p></td>
<td><p>3</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>-</strong> b means a minus b</p></td>
<td><p><a href="/sub" title="wikilink">sub</a></p></td>
</tr>
<tr class="even">
<td><p>==</p></td>
<td><p>equal to</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>==</strong> b means a equals b</p></td>
<td><p><a href="/eq" title="wikilink">eq</a></p></td>
</tr>
<tr class="odd">
<td><p>!=</p></td>
<td><p>not equal to</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong></strong>b means a not equals b</p></td>
<td><p><a href="/not" title="wikilink">not</a></p></td>
</tr>
<tr class="even">
<td><p>&lt;</p></td>
<td><p>less than</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>&lt;</strong> b means a less than b</p></td>
<td><p><a href="/lt" title="wikilink">lt</a></p></td>
</tr>
<tr class="odd">
<td><p>&lt;=</p></td>
<td><p>less than or<br />
equal to</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>&lt;=</strong> b means a less than or equal to b</p></td>
<td><p><a href="/le" title="wikilink">le</a></p></td>
</tr>
<tr class="even">
<td><p>&gt;</p></td>
<td><p>greater than</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>&gt;</strong> b means a greater than b</p></td>
<td><p><a href="/gt" title="wikilink">gt</a></p></td>
</tr>
<tr class="odd">
<td><p>&gt;=</p></td>
<td><p>greater than or<br />
equal to</p></td>
<td><p>4</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>&gt;=</strong> b means a greater than or equal to b</p></td>
<td><p><a href="/ge" title="wikilink">ge</a></p></td>
</tr>
<tr class="even">
<td><p>! (unary)</p></td>
<td><p>not</p></td>
<td><p>5</p></td>
<td><p>right to left</p></td>
<td><p><strong>!</strong>a means not a</p></td>
<td><p><a href="/not" title="wikilink">not</a></p></td>
</tr>
<tr class="odd">
<td><p>&amp;&amp;</p></td>
<td><p>and</p></td>
<td><p>6</p></td>
<td><p>left to right</p></td>
<td><p>a <strong>&amp;&amp;</strong> b means a and b</p></td>
<td><p><a href="/and" title="wikilink">and</a></p></td>
</tr>
<tr class="even">
<td><p><nowiki></p></td>
<td><p></nowiki></p></td>
<td><p>or</p></td>
<td><p>7</p></td>
<td><p>left to right</p></td>
<td><p>a '''<nowiki></p></td>
</tr>
<tr class="odd">
<td><p>? :</p></td>
<td><p>then else (in an iif expression)</p></td>
<td><p>8</p></td>
<td><p>right to left</p></td>
<td><p><em>cond-expr ? then-expr : else-expr</em></p></td>
<td><p><a href="/iif" title="wikilink">iif</a></p></td>
</tr>
</tbody>
</table>