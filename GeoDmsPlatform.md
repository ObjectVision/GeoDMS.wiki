*[[Miscellaneous functions]] GeoDmsPlatform*

## syntax

- GeoDmsPlatform()

## definition

GeoDmsPlatform() results in a string [[parameter]] indicating if the running GeoDMS executable is a **Win32 or X64 version**.

## since version

7.018

## example

<pre>
parameter&lt;string&gt; GeoDmsPlatform := <B>GeoDmsPlatform();</B>
</pre>
*result: GeoDmsPlatform = Win32 or GeoDmsPlatform = X64*