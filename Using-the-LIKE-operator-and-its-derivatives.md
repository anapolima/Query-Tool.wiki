# LIKE operator and its derivatives
The value of the `LIKE` operator and its derivatives can have wild cards:
* percent sign `%`: matches any sequence of zero or more characters;
* underscore sign `_`: matches any single character.

Underscores can be used inside the key `value`, for example: 
```
where: {
   name: {
      operator: "like",
      value: “Isabel_",
   },
},
```
Will return values for Isabela, Isabele and other possible variations.

To use the wild card `%`, is recommended to add the `percent` key to the object, which can take the values `start`, `end` and `both`, indicating whether `%` will be placed at the beginning, `‘%foo’`, at the end, `‘foo%’`, or both, `‘%foo%’`, respectively. 

See an example:
```
where: {
   name: {
      operator: "like",
      value: "Ana",
      percent: "end",
   },
},
```

If the `percent` key is not specified when using the `LIKE` operator and is derivatives, the wild card won’t be used.