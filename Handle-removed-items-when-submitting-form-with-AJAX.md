When using nested_form on a form that will be submitted via AJAX you can sometimes run into problems with the items that were previously removed. When an item is removed, nested_form simply hides the element from the users view and changes a few attributes to allow for deletion, but the element remains in the DOM. This is expected behavior because this data still needs to be submitted to the backend in order to delete the item. But when submitting the form via AJAX, the page is not refreshed and the user has the chance to submit the form again. This results in the data from a previously removed item being submitted again to the backend, which will throw an error this time since it is trying to delete an object that doesn't exist. In order to handle this, we need to remove the previously deleted items from the DOM so they are not submitted on the next request.

In order to do this, we add a listener on the 'ajax:success' event of the form, and when the form is submitted successfully through ajax, we remove any fields that had previously been hidden by the nested_form remove function.

```javascript
      $("#my_form").on("ajax:success", function(e, data, status, xhr) {
        $('div.fields:hidden', '#my_form').remove();
      });
```