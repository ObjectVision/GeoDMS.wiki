An empty domain is a [[domain|domain unit]] with zero elements.

The following example shows how such a domain and a set of [[attributes|attribute]] for this domain can be configured.

```
unit<uint32> empty_domain : nrofrows = 0
{
   attribute<uint32> int_data         : [ ];
   attribute<dpoint> poly_data (poly) : [ ];
}
```