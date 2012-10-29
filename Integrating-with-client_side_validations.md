As of [#211](https://github.com/ryanb/nested_form/pull/211), client_side_validations can tell what fields you specify in your nested_form blueprints, and will therefore automatically generate javascript validators for them. As of [bcardarella/client_side_validations#421](https://github.com/bcardarella/client_side_validations/pull/421), client_side_validations can match those validators to new items added by nested fields. So integration looks like this:

1. Install and set up client_side_validations (> 3.2.1) and nested_form (> 0.3.0). If you're using simple_form or formtastic, make sure to also install and configure client_side_validations-simple_form or client_side_validations-formtastic.

2. Make sure your form builder is set up properly in client_side_validations. Depending on your form builder, you may need some js like this:
```
ClientSideValidations.formBuilders['NestedForm::Builder'] = ClientSideValidations.formBuilders['ActionView::Helpers::FormBuilder'];
```
or like this:
```
ClientSideValidations.formBuilders['NestedForm::SimpleBuilder'] = ClientSideValidations.formBuilders['SimpleForm::FormBuilder'];
```
or like this:
```
ClientSideValidations.formBuilders['NestedForm::FormtasticBuilder'] = ClientSideValidations.formBuilders['Formtastic::FormBuilder'];
```
I add this js to a file named something like `app/assets/javascripts/rails.validations.nested_form.js`, and include it in my application.js manifest after both client_side_validations javascripts:
```
//= require rails.validations
//= require rails.validations.simple_form
//= require rails.validations.nested_form
```
3. Make a nested_form_for with :validate => true. At this point you should be getting client side validations for nested fields that exist when the form loads, but not for new fields.

4. Enable client_side_validations for your new fields by adding some javascript like this:
```
$('form').on('nested:fieldAdded', function(event) {
  $(event.target).find(':input').enableClientSideValidations();
});
```