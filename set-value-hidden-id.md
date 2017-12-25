Set value for hidden field.

Use :value option for input.

view:
```
= simple_form_for ...
  ...
  = f.input_field :category, :as => :autocomplete, 
    :source_query => autocomplete_category_name_categories_path, 
    :value => 15

```