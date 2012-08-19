```ruby
def custom_nested_form_for(object, *args, &block)
  options = args.extract_options!.reverse_merge(:builder => CustomNestedFormBuilder)
  form_for(object, *(args << options), &block) << after_nested_form_callbacks
end
```

```ruby
class CustomNestedFormBuilder < ActionView::Helpers::FormBuilder
  include NestedForm::BuilderMixin
end
```