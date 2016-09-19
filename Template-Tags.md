Template tags are building blogs for templates and layouts. 
They are functions proividing small snippets of code that layout a specific piece of information like date, author, 
categories, ingredient list and so on.
These template tags can be used to make layouting easier. They offer quite a lot of parameters to control the look and feel of any layout. So if you want to create or change a layout it's probably a good idea to use these template tags.
However it's always possible to do the rendering of information from scratch in any layout file.

This page should give you an overview of the available template tags and their usage.

Usually there are two "forms" of any template tag. A `the_rpr_template_tag()` and a `get_the_rpr_template_tag()`. `the_rpr_template_tag()` will echo the rendered code, `get_the_rpr_template_tag()` will return it as a string.

#Taxonomy related templated tags
## `the_rpr_taxonomy_bar()`
## `the_rpr_taxonomy_terms()`

#Structured data related template tags
## `the_rpr_structured_data_header()`
## `the_rpr_structured_data_footer()`

#General helper functions
## `get_opt_tax_custom_id()`
## `recipe_is_embedded()`