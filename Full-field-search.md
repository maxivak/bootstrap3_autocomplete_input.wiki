You can search for a substring in a field, just like this SQL

`SELECT * FROM users WHERE name like '%name%'`

You just need to add the attribute **full: true**
Just check the example bellow

`class UsersController < ApplicationController`

    `# ... some filter here`

    `autocomplete :users, :name, { full: true }`

    `# ... some actions`

`end`

It might be quite useful.