You can search for a substring in a field, just like this SQL

```SQL
SELECT * FROM users WHERE name like '%name%'
```

You just need to add the attribute **full: true**
Just check the example bellow

```ruby
class UsersController < ApplicationController
    # ... some filters here
    autocomplete :users, :name, { full: true }

    # ... some actions
end
```
