### Global settings 
After you published the package files with:
```bash
./artisan vendor:publish --provider="Scaffolder\ScaffolderServiceProvider"
```
Check out the `{laravel-root}/scaffolder-config` directory. The `app.json` file contains global settings about scaffolder, also you will get some demo files for models.

Relevant contents `app.json`:

```paths->migrations``` - Where migrations will be stored<br>
```paths->models``` - Where models will be stored<br>
```paths->repositories``` - Where repositories will be stored<br>
```paths->controllers``` - Where controllers will be stored<br>
```paths->views``` - Where views will be stored<br>
```paths->assets``` - Where assets will be stored<br>
```paths->routes``` - Path to your routes file<br>

```namespaces->models``` - Namespace of models<br>
```namespaces->repositories``` - Namespace of repositories<br>
```namespaces->controllers``` - Namespace of controllers<br>

```inheritance->controller``` - Controllers base class<br>
```inheritance->models``` - Models base class<br>

```routing->prefix``` - Route prefix<br>

### Helpers
If you pay attention to the fields `paths->x` of the `app.json` file, you will notice the usage of `app:some/path`. This means that you can use the [path helpers](http://laravel.com/docs/5.1/helpers#paths) from laravel:

`app_path()` = `app`<br>
`base_path()` = `base`<br>
`config_path()` = `config`<br>
`database_path()` = `database`<br>
`public_path()` = `public`<br>
`storage_path()` = `storage`<br>