### Compilation order
1. Model compiler (For each model)
    1. Compile
    2. Run extensions
2. Controller compiler (For each model)
    1. Compile
    2. Run extensions
3. Migration compiler (For each model)
    1. Compile
    2. Run extensions
4. Index view compiler (For each model)
    1. Compile
    2. Run theme extension
    3. Run extensions
5. Create view compiler (For each model)
    1. Compile
    2. Run theme extension
    3. Run extensions
6. Edit view compiler (For each model)
    1. Compile
    2. Run theme extension
    3. Run extensions
7. Page layout compiler
    1. Compile
    2. Run theme extension
    3. Run extensions
8. Create layout compiler
    1. Compile
    2. Run theme extension
    3. Run extensions
9. Edit layout compiler
    1. Compile
    2. Run theme extension
    3. Run extensions
10. Dashboard view compiler
    1. Compile
    2. Run theme extension
    3. Run extensions
11. Welcome view compiler
    1. Compile
    2. Run theme extension
    3. Run extensions
12. Login view compiler
    1. Compile
    2. Run theme extension
    3. Run extensions

### Theme extension
[mpaleo/scaffolder-theme-material](https://github.com/mpaleo/scaffolder-theme-material) already provides the basis to implement extensions. By default it returns the compiled stub as is, but you can hook up there and make the changes you want.


Let's [change](https://github.com/mpaleo/scaffolder-theme-material/blob/abe0578f110166e6722054d2e491d205a4397cdb/src/ScaffolderTheme/MaterialThemeExtension.php#L44) the text "Starter material template" from the welcome view to "Theme extension working!"
```php
public function runAfterWelcomeViewIsCompiled($compiledStub, $scaffolderConfig)
{
    return str_replace('Starter material template', 'Extension working!', $compiledStub);
}
```


You could also add more functionalities to the generator using views. The theme must [tag](https://github.com/mpaleo/scaffolder-theme-material/blob/abe0578f110166e6722054d2e491d205a4397cdb/src/ScaffolderTheme/ScaffolderThemeServiceProvider.php#L21) the extension [views](https://github.com/mpaleo/scaffolder-theme-material/blob/master/resources/extension-views/extension.blade.php) using the `scaffolder.theme.extension` tag. For instance, you can add more fields to the scaffolderConfig, and use them in the desired extension.

### Extensions
Besides of the theme extensions, you can use extensions that are not necessarily related to theme implementations. These extensions works in the same way as the theme extensions, but have a little more of flexibility.  
Requirements:
+ The extension must implement `Scaffolder\Support\Contracts\ScaffolderExtensionInterface`
+ The view must be tagged with `scaffolder.extension`
+ The instance must be tagged with `scaffolder.extension`
 
[Try it out!](https://github.com/mpaleo/scaffolder-extension)

#### Important
Be careful to not screw up in the extension implementation, because is the last step in the compile pipeline, and the content returned by the extension, is what the compiler stores.