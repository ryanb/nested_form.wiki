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

