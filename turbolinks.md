# Turbolinks

The gem has its javascript files which can not work if you are using [turbolinks](https://github.com/rails/turbolinks).

The correct way of using javascripts is by using [jQuery Turbolinks](https://github.com/kossnocorp/jquery.turbolinks).

Gemfile:
```
gem 'turbolinks'
gem 'jquery-turbolinks'
```

App's javascript:
```ruby
# app/assets/javascripts/application.js

//= require jquery2
//= require jquery.turbolinks
//= require jquery_ujs

//= require bootstrap
//= require bootstrap3-typeahead
//= require bootstrap3-autocomplete-input.min

//= require turbolinks

```

It is important that bootstrap.js and js for the gem are included AFTER 'jquery.turbolinks' and 'turbolinks' is the last included.
