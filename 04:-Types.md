What do we mean when we say types? Well in a Grapple context, a type is descriptor
function that tells grapple what type a Django Models field is represented by 
in GraphQL.

We have created a bunch of built-in types for you to use in but you can always
create your own using [Graphene](https://github.com/graphql-python/graphene) (Grapples underlying library) and take advantage of Grapple's generic ``GraphQLField`` type.


## Available Types:

### String
A basic field type is string. Commonly used for CharField, TextField, UrlField or any other Django field that returns a string as it's value.

import from `grapple.types.GraphQLString`

```
...
from grapple.types import GraphQLString

class BlogPage(Page):
    author = models.CharField(max_length=255)
    
    graphql_fields = [
        GraphQLString("author"),
    ]
```

