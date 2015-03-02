Using javascript events you could add multiple fields with one click, e.g. add 3 fields at once:

```javascript
jQuery(function ($) {
  $(document).on('nested:fieldAdded', function (event) {
    for (var n = 2; n; n--) {
      event.field.clone().insertAfter(event.field);
    }
  });
});
```

this way can create multiple fields , but the fields have the same `index` value , that's not what I need , instead , I read the code and use this line , that works

```
$(function(){
    for (var n = 2; n; n--) {
        $(document).delegate('form a.add_nested_fields',    'click', nestedFormEvents.addFields)
    }
})
```