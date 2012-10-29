```ruby
def custom_nested_form_for(*args)
  options = args.extract_options!.reverse_merge(:builder => CustomNestedFormBuilder)
  form_for(*(args << options)) do |f|
    yield(f).to_s << after_nested_form_callbacks
  end
end
```

```ruby
class CustomNestedFormBuilder < ActionView::Helpers::FormBuilder
  include NestedForm::BuilderMixin
end
```