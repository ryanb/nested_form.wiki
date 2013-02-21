The hidden fields are being validated by the parameter `required` in HTML5.

To remove this parameter when removed fields are hided you could use the following snippet:

```javascript
jQuery(function ($) {
  $(document).on('nested:fieldRemoved', function (event) {
    $('[required]', event.field).removeAttr('required');
  });
});
```