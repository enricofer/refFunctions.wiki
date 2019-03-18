refFunction plugin will soon be included to core.
The development is at very early stage and is preliminarly focused to overcome performance and stability issues.
Edit this document to suggest improvements and feature requests to forward to core developers:

## PROPOSED SYNTAX:

  geom_reference(_LAYER_ID_, _METHOD_, _OUTPUT_, _ATTRIBUTE_NAME_)

## ARGUMENTS

  _LAYER_ID_ Type "String": the layer id of the layer on witch perform spatial reference
  
- _METHOD_ Type "String": spatial condition to verify
  - "intersects"
  - "within"
  - "contains"
  - ...

- _OUTPUT_ Type "String":
  - "bool": returns true or false if spatial condition is satisfied
  - "geometry": returns the geometry of the first feature that satisfies the provided spatial condition
  - "count" returns the number of the features that satisfy the provided spatial condition
  - "attribute": returns a specified attribute (optional parameter _ATTRIBUTE_NAME_) of the first feature that satisfies the provided spatial condition
  - "sum": returns the sum of a specified numeric attribute (optional parameter _ATTRIBUTE_NAME_) of the first feature that satisfies the provided spatial condition

- _ATTRIBUTE_NAME_ Optional Argument, Type "String": Name of the attribute to extract for outputs "attribute" or "sum"


