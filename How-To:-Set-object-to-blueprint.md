If you want to render another fields_for block into the nested_form you need to build this first.
So model_object option could provide this:

```ruby
<%= fields_for :objective do |fo| %>
  <%= fo.text_field :title %>
  <%= fo.fields_for :tasks, :model_object => Task.default do |ft| %>
    ....
  <% end %>
<% end %>
```
Or you could use it in #link_to_add

```ruby 
<%= f.link_to_add :tasks, :model_object => Task.default %>
```
Or
```ruby
<%= f.link_to_add :tasks, :model_object => TaskBuilder.default_for(current_user) %>
```