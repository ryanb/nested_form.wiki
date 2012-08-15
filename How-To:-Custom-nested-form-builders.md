```ruby
def custom_nested_form_for(object, *args, &block)
  options = args.extract_options!
  form_for(object, *(args << options.merge(:builder => CustomNestedFormBuilder)), &block)
end
```

```ruby
class CustomNestedFormBuilder < ActionView::Helpers::FormBuilder
  include NestedForm::BuilderMixin
end
```