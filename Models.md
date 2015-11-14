## Settings
You can specify the models settings using the web interface, or by creating a file with the name of the model under the `{laravel-root}/scaffolder-settings/models` directory. Here are some things that you can configure:

### Validations
You can use the [validation rules](http://laravel.com/docs/5.1/validation#available-validation-rules) that laravel provides, and the notation is the same, each rule must be separated by a pipe.

### Schema column type
Here you can use the types defined by laravel, like `integer`, `string` and so on. Check out the list of all the [column types](http://laravel.com/docs/5.1/migrations#writing-migrations).

### Schema column modifiers
With this field, you can set the [modifiers](http://laravel.com/docs/5.1/migrations#writing-migrations), for instance, `nullable` or `unsigned`.

### Foreign key
Set a [foreign key](http://laravel.com/docs/5.1/migrations#foreign-key-constraints) field using the following notation: `field:table:referential option`