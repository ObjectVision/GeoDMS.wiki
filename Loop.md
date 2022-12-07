---
title: Loop
permalink: /Loop/
---

*[MetaScript functions](/MetaScript_functions "wikilink") loop*

## syntax

-   loop(*template*, *number*)

## definition

loop(*template*, *number*) results in **a set of instantiated
*[template](/template "wikilink")*s**.

The number of instantiations is specified by the *number*
[argument](/argument "wikilink"). This *number* is a maximum, a stop
condition could result in less instantiations.

A currvalue and nextvalue item need to be configured within the
*template*.

## description

Optional a stop condition can be configured. This condition need to be
configured as a [parameter](/parameter "wikilink") with the name stop
and an [expression](/expression "wikilink") with a boolean condition.

If the condition becomes true, the loop will not continue.

The loop function is used for dynamic modelling.

## since version

5.15

## example

[`template`](/template "wikilink")` LoopTemplate`
`{`
`   `[`parameter`](/parameter "wikilink")<uint32>` NrIter;`
`   `[`container`](/container "wikilink")` currValue;`
`   `[`container`](/container "wikilink")` nextValue;`
`   `[`container`](/container "wikilink")` results;`
`   {`
`      `[`parameter`](/parameter "wikilink")<uint16>` LoopWaarde := NrIter;`
`   }`
`   `[`container`](/container "wikilink")` loop := `**`loop`**`(LoopTemplate, 5);`
`}`