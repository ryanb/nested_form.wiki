In documentation hasn't been specified how to preview/show images after upload. The solution is very easy.

From the form helper object, you should be able to access the model object and the url your looking for like this:

`<%= image_tag f.object.image_url(:thumb) %>`
_haml:_
`= image_tag f.object.image_url(:thumb)`

**NB:** 

- `_**:thumb**_` is the style of the uploaded image. You can specify which style you would like to preview.
- `_**image_url**_` depends on how you named the attribute. In some cases it can also be **image** like: `f.object.image(:thumb)`