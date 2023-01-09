An Operator is a symbolic representation of a function to be applied on [operands](https://en.wikipedia.org/wiki/Operand). This application is
called an operation. [Operands](https://en.wikipedia.org/wiki/Operand) can be [data items](data_item "wikilink") or
[literals](https://en.wikipedia.org/wiki/Literal_(computer_programming)).

In [[expressions|expression]] with multiple operators, the precedence of the evaluation is based on the precedence order and the associativity within this order. Operators with lower orders are evaluated first.

### **Examples:**

-   -3^2 is evaluated as (-3)^2 or pow(neg(3), 2) due to the higher precedence order of the unary [[sub]] operator.
-   a / b \* c is evaluated as (a / b) \* c or mul(div(a,b), c) due to the equal order and left to right associativity of the [[multiply|mul]] and [[divide|div]] operator.
-   a?b:c?d:e is evaluated as a?b:(c?d:e) due to the right to left associativity of the immediate if operators.
-   a \|\| b && c is evaluated as a \|\| (b && c) or or(a, and(b, c) due to the higher precedence order of the and operator.

Use brackets to overrule the precedence rules.

<table>
<tbody>
<tr class="odd">
<td><strong>Operator</strong></td>
<td><strong>Name</strong></td>
<td><strong>Order Precedence</strong></td>
<td><strong>Associativity</strong></td>
<td><strong>Description</strong></td>
<td><strong>Equivalent Function</strong></td>
</tr>
<tr class="even">
<td>+ (unary)</td>
<td>plus</td>
<td>0</td>
<td>right to left</td>
<td><B>+</B>a means a</td>
<td></td>
</tr>
<tr class="odd">
<td>- (unary)</td>
<td>minus</td>
<td>0</td>
<td>right to left</td>
<td><strong>-</strong>a means -a</td>
<td><a href="/Sub" title="wikilink">sub</a></td>
</tr>
<tr class="even">
<td>#</td>
<td>nrofrows</td>
<td>0</td>
<td>-</td>
<td><strong>#</strong>u means number of rows of unit u</td>
<td><a href="/nrofrows" title="wikilink">nrofrows</a></td>
</tr>
<tr class="odd">
<td>^</td>
<td>power</td>
<td>1</td>
<td>left to right</td>
<td>a <strong>^</strong> b means a to the b-th power</td>
<td><a href="/pow" title="wikilink">pow</a></td>
</tr>
<tr class="even">
<td>!</td>
<td>subitem</td>
<td>1</td>
<td>left to right</td>
<td>a<strong>!</strong>b means subitem(a, b)</td>
<td><a href="/subitem" title="wikilink">subitem</a></td>
</tr>
<tr class="odd">
<td>[..]</td>
<td>array access</td>
<td>1</td>
<td>left to right</td>
<td>a<strong>[</strong>b<strong>]</strong> means lookup(b, a) if b is a data item</td>
<td><a href="/lookup" title="wikilink">lookup</a></td>
</tr>
<tr class="even">
<td>[..]</td>
<td>value</td>
<td>1</td>
<td>left to right</td>
<td>a<strong>[</strong>b<strong>]</strong> means value(a,b) if b is a unit</td>
<td><a href="/value" title="wikilink">value</a></td>
</tr>
<tr class="odd">
<td>*</td>
<td>multiply</td>
<td>2</td>
<td>left to right</td>
<td>a <strong>*</strong> b means a multiplied with b</td>
<td><a href="/mul" title="wikilink">mul</a></td>
</tr>
<tr class="even">
<td>/</td>
<td>divide</td>
<td>2</td>
<td>left to right</td>
<td>a <strong>/</strong> b means a divided by b (spaces are necessary)</td>
<td><a href="/div" title="wikilink">div</a></td>
</tr>
<tr class="odd">
<td>%</td>
<td>modulo</td>
<td>2</td>
<td>left to right</td>
<td>a <strong>%</strong> b means a modulo b</td>
<td><a href="/mod" title="wikilink">mod</a></td>
</tr>
<tr class="even">
<td>+(binary)</td>
<td>plus</td>
<td>3</td>
<td>left to right</td>
<td>a <strong>+</strong> b means a plus b</td>
<td><a href="/add" title="wikilink">add</a></td>
</tr>
<tr class="odd">
<td>- (binary)</td>
<td>minus</td>
<td>3</td>
<td>left to right</td>
<td>a <strong>-</strong> b means a minus b</td>
<td><a href="/sub" title="wikilink">sub</a></td>
</tr>
<tr class="even">
<td>==</td>
<td>equal to</td>
<td>4</td>
<td>left to right</td>
<td>a <strong>==</strong> b means a equals b</td>
<td><a href="/eq" title="wikilink">eq</a></td>
</tr>
<tr class="odd">
<td>!=</td>
<td>not equal to</td>
<td>4</td>
<td>left to right</td>
<td>a <strong></strong>b means a not equals b</td>
<td><a href="/not" title="wikilink">not</a></td>
</tr>
<tr class="even">
<td>&lt;</td>
<td>less than</td>
<td>4</td>
<td>left to right</td>
<td>a <strong>&lt;</strong> b means a less than b</td>
<td><a href="/lt" title="wikilink">lt</a></td>
</tr>
<tr class="odd">
<td>&lt;=</td>
<td>less than or<br />
equal to</td>
<td>4</td>
<td>left to right</td>
<td>a <strong>&lt;=</strong> b means a less than or equal to b</td>
<td><a href="/le" title="wikilink">le</a></td>
</tr>
<tr class="even">
<td>&gt;</td>
<td>greater than</td>
<td>4</td>
<td>left to right</td>
<td>a <strong>&gt;</strong> b means a greater than b</td>
<td><a href="/gt" title="wikilink">gt</a></td>
</tr>
<tr class="odd">
<td>&gt;=</td>
<td>greater than or<br />
equal to</td>
<td>4</td>
<td>left to right</td>
<td>a <strong>&gt;=</strong> b means a greater than or equal to b</td>
<td><a href="/ge" title="wikilink">ge</a></td>
</tr>
<tr class="even">
<td>! (unary)</td>
<td>not</td>
<td>5</td>
<td>right to left</td>
<td><strong>!</strong>a means not a</td>
<td><a href="/not" title="wikilink">not</a></td>
</tr>
<tr class="odd">
<td>&amp;&amp;</td>
<td>and</td>
<td>6</td>
<td>left to right</td>
<td>a <strong>&amp;&amp;</strong> b means a and b</td>
<td><a href="/and" title="wikilink">and</a></td>
</tr>
<tr class="even">
<td><nowiki></td>
<td></nowiki></td>
<td>or</td>
<td>7</td>
<td>left to right</td>
<td>a '''<nowiki></td>
</tr>
<tr class="odd">
<td>? :</td>
<td>then else (in an iif expression)</td>
<td>8</td>
<td>right to left</td>
<td><em>cond-expr ? then-expr : else-expr</em></td>
<td><a href="/iif" title="wikilink">iif</a></td>
</tr>
</tbody>
</table>