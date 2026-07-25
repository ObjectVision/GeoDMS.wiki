In modelling with data, it is often useful to apply the same model logic on different sets of parameters. The GeoDMS therefore uses templates.

*A template is defined as a set of calculation rules (model logic) with at least one [[case parameter]].*

A template can be compared with a function in a programming language.

In a template [[data items|data item]] can not be calculated, as the value(s) for the [[case parameters|case parameter]] are not known. To calculate the results, values need to be set for the case parameters.

*A case is defined as an instantiated template with values set for each case parameter.*

With the GeoDMS results of cases can easily be compared, as results of multiple cases can be available as different [[tree items|tree item]] simultaneously.

## how to configure a template

The following example shows a template used to:

-   Calculate the farthest distance of two distance attributes and
-   [[Instantiate another template|Case instantiation]] that aggregates the results to different spatial levels

```
Template CombineDistWithANDcond
{
  // begin case parameters
  attribute<meter> dist1 (bag/vbo);
  attribute<meter> dist2 (bag/vbo);
  // end case parameters

  attribute<meter> farest_dist (bag/vbo) := max_elem(dist1, dist2);

  container aggregations := Aggtemplate(farest_dist);
}
```

## name

The template CombineDistWithANDcond is the parent item of the template and also in use as name of the template.

Don't use [[function|Operators and functions]] names for templates.

## case parameters

In the example two case parameters are configured: dist1 and dist2. Case parameters are always configured as the first [[subitems|subitem]] of the template.

## model logic

After the configuration of the case parameter, an [[attribute]] and a [[container]] are configured. These items contain the model logic of this template. The case parameters are [[suppliers|supplier]] of the first attribute. This first attribute is supplier in the [[expression]] of the second item, the
container aggregations. This container calls another template, called Aggtemplate and uses the first attribute as case parameter for this Aggtemplate to
configure a case instantiation.

This way a nested structure of templates calling other templates can be set up.

## alternative syntax

The syntax:

```
container templateName: IsTemplate = "True"
```

is also supported, but the *Template* keyword syntax is preferred as it is shorter.

## see also

- [[Function-definition]] — from GeoDMS version 20.9.0, a **function** is a typed alternative to a template: its parameters and result carry declared types, it is checked once at its definition, and an application `F(args)` is an [[expression]] that nests like any other. See also [[Generic-function]], [[Function-signature]], [[Closure]] and [[Anonymous-function]].