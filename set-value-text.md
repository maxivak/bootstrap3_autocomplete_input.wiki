You can set the value displayed in a text field directly by using :value_text option.


```ruby
# view

= simple_form_for ...
  ...
  = f.input_field :category, :as => :autocomplete, 
    :source_query => autocomplete_category_name_categories_path, 
    :value_text => "your value"



```
