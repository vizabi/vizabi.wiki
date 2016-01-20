# Query
A query object is sent from the DataManager to a Reader. The reader handles the query, either by reading files and applying query to the data in the files or by encoding it and sending it to a server and handling the response. 

## query.select
An array with every concept for which a column is expected in the result.

```
query.select = ['year', 'geo', 'population'];
```
## query.where
An object which specifies what rows should be in the result. Specifies logic of what column-values a row should have to be included. Not all operators are or have to be supported yet. This definition is just the basis for future reference.

### IS-operator 
SQL: `WHERE geo = 'swe'`

Vizabi:
```
query.where = { geo: 'swe' }
```

### OR-operator  
SQL: `WHERE geo.is.country = true OR geo = 'eur'` 

Vizabi:
```
query.where = { 
  or: {
    geo.is.country: true
    geo: 'eur'
  } 
}
```

### AND-operator  
SQL: `WHERE geo.is.country = true AND geo.is.city = false`

Vizabi:
```
query.where = { 
  and: {
    geo.is.city: true
    geo.is.country: false
  } 
}
```
Possibly, we can have the shorthand that the first level of a query is interpreted as an AND, like it is now. This makes the above and below equivalent.
```
query.where = { 
  geo.is.city: true
  geo.is.country: false
}
```

### IN-operator 
SQL: `WHERE geo IN ['swe', 'usa', 'rus']` 

Vizabi:
```
query.where = { 
  geo: ['swe', 'usa', 'rus'] 
}
query.where = { 
  time_interval: ['2015', '2018', '2020'] 
}
```

### BETWEEN operator 
SQL: `WHERE time_interval BETWEEN 1900 AND 2000` 

Vizabi:
A second array within an IN operator
```
query.where = { 
  time_interval: [[1900,2000]] 
}
query.where = { 
  time_interval: [1850, [1900,2000], 2015] 
}
```

### NOT operator  
can be wrapped around any other clause
```
query.where = { 
  not: {
    geo: 'swe'
  }
}
```

## query.order_by


## query.group_by

# Query requirements for DDF
These are specific requirements for the Waffle Server Reader and DDF Reader but some are applied to all queries in Vizabi.

## query.select

A query cannot select both measures and dimension properties. This is to normalize the response and thus minimize its size. The size is smaller then because properties don't change over time and this way they are not repeated for every time_interval value.

```
Invalid: query.select = ['time_interval', 'geo', 'geo.name', 'population'];
Valid:   query.select = ['time_interval', 'geo', 'population'];
Valid:   query.select = ['geo', 'geo.name', 'geo.lat'];
```

## query.where
Query.where specifies the filters applied to the dimensions. Filters cannot be applied to measures (yet?)
```
Invalid: query.where = { population: [[2000,400000]] };
Valid:   query.where = { time_interval: [[1800,2000]] };
```

### Subdimensions
To filter entities of a certain dimension that only belong to a certain subdimension, use the `dimension.is.subdimension: boolean` construct. The old syntax `dimension.cat/subdim = [subdimension1,subdimension2]` is deprecated and should be replaced.

More about query.where time_interval: https://gist.github.com/korel-san/f45894e0685c5c28807b
