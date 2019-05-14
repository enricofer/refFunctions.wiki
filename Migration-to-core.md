# QGIS Enhancement: Spatial references in Expressions

**Date** YYYY/MM/DD

**Author** FirstName SurName (@user)

**Contact** user at domain dot tld

**maintainer** @user

**Version** QGIS X.X

# Summary

The aim of this proposal is to add a set of new spatial reference functions in the Expression builder (AKA Field Calculator).

This new feature will allow the re-use of features attributes and geometry located in other layers but spatially related with the currently evaluated feature.

Expressions with spatailly related functions are particularly useful for defining complex symbologies, layouts and labels without the need to create new data from scratch or to run specific algorithms.

At the moment spatial reference in expressions can be performed with [refFunctions plugin](https://github.com/enricofer/refFunctions), available in QGIS plugins repository, that adds some new spatial reference functions in the expression builder and field calculator. This python solution has preformances and reliability limits, therefore It would preferable to have a stronger implementation in core.

## Proposed Solution

Adding a new function with the following syntax:

```
geometry_overlay(_LAYER_, _METHOD_, _OUTPUT_)
```

with these arguments:

-   `_LAYER_`: type "String" or "QgsVectorLayer", required: the layer id, layer name or layer object of the target layer on witch perform spatial reference
    
-   `_METHOD_`: type "String", required: spatial condition to verify
    
    -   "intersects"
        
    -   "within"
        
    -   "contains"
        
    -   ...
        
-   `_OUTPUT_`: type "String", an optional Expression:
    
    -   if `_OUTPUT_` argument is not provided the command returns a boolean value depending whether or not the provided spatial condition is satisfied.
        
    -   Otherwise the `_OUTPUT_` contains an expression to be performed on target layer context for extracting related informations such as `' "target_layer_field_name" '` , `' $geometry '`, `' $area '` or `' "field1" || "field2" * 3 + "field3" '`
        

A target value can be retrieved from the output list using an array function, for example array_first, array_cat, array_get, array_lenght or summarized with other aggregates functions ( sum, count, etc...).

At this point existing Array functions group lacks of many geometry and number aggregation functions so it would be useful to extend the aggregate functions group, which takes features from a layer source, using them for array too either by adding a new `aggregate_array(array, aggregate_method [, filter])` or by allowing the existing one to take an array as first parameter (instead of only layers). So this could be subject of a separate QEP.

The main function `geometry_overlay` will perform the spatial condition provided as parameter, but to improve discoverability by autocompletion search more self explained aliasies will be created:

`geometry_overlay_intersects(_LAYER ID_, _OUTPUT_)`

`geometry_overlay_touches(_LAYER ID_, _OUTPUT_)`

`geometry_overlay_within(_LAYER ID_, _OUTPUT_)`

`geometry_overlay_contains(_LAYER ID_, _OUTPUT_)`

and so on...

### Example(s)

`geometry_overlay('layer_e5313dca_be5e_4d28_95f9_8c58b41ef4ad','intersect')`: returns true or false (this method covers the most used case, can act as spatial modifier in rule symbology )

`array_sum(geometry_overlay_contains('layer_e5313dca_be5e_4d28_95f9_8c58b41ef4ad', ' "population" '))`: returns the sum of the values of field population of the features satisfying spatial condition

`array_lenght(geometry_overlay('layer_e5313dca_be5e_4d28_95f9_8c58b41ef4ad','contains',' "fid" '))`: returns the count of the features satisfying spatial condition (in this case the field parameter is needed to return an array of results to be counted)

`array_first(geometry_overlay_touch('layer_e5313dca_be5e_4d28_95f9_8c58b41ef4ad','$geometry'))` returns the first geometry from the features satisfying the "touch" spatial condition

`array_first(geometry_overlay_intersects('layer_e5313dca_be5e_4d28_95f9_8c58b41ef4ad','buffer($geometry,20)'))` returns the first buffered geometry from the features satisfying the "intersects" spatial condition

other aggregation modes would be possible taking vantage of aggregate function, extending them to apply to arrays as well as for layer features.

### Affected Files

core/expression/qgsexpressionfunction.cpp

## Performance Implications

**(required if known at design time)**

## Further Considerations/Improvements

*(optional)*

## Backwards Compatibility

**(required)**

## Issue Tracking ID(s)

*(optional)*

## Votes

(required)