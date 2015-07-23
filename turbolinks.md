# Turbolinks

The gem has its javascript files which can not work if you are using [turbolinks](https://github.com/rails/turbolinks).

The gem uses jQuery.

One of the known issue is that this autocomplete gem is not working for the first page loading, but it works after you refresh the page in browser.

The correct way of using javascripts is by using [jQuery Turbolinks](https://github.com/kossnocorp/jquery.turbolinks).

Gemfile:
```
gem 'jquery-turbolinks'
```

App's javascript `app/assets/javascripts/application.js`:
```ruby
//= require jquery2
//= require jquery.turbolinks
//= require jquery_ujs

//= require bootstrap
//= require bootstrap3-typeahead
//= require bootstrap3-autocomplete-input.min

// your other js files here...

//= require turbolinks

```

It is important that bootstrap.js and js for the gem are included AFTER 'jquery.turbolinks' and 'turbolinks' is the LAST included.
