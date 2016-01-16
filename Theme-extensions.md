### Compilation order
1. Model compiler (For each model)
    1. Compile
    2. Run theme extension
2. Controller compiler (For each model)
    1. Compile
    2. Run theme extension
3. Migration compiler (For each model)
    1. Compile
    2. Run theme extension
4. Index view compiler (For each model)
    1. Compile
    2. Run theme extension
5. Create view compiler (For each model)
    1. Compile
    2. Run theme extension
6. Edit view compiler (For each model)
    1. Compile
    2. Run theme extension
7. Page layout compiler
    1. Compile
    2. Run theme extension
8. Create layout compiler
    1. Compile
    2. Run theme extension
9. Edit layout compiler
    1. Compile
    2. Run theme extension
10. Dashboard view compiler
    1. Compile
    2. Run theme extension
11. Welcome view compiler
    1. Compile
    2. Run theme extension
12. Login view compiler
    1. Compile
    2. Run theme extension

### Basic example
[mpaleo/scaffolder-theme-material](https://github.com/mpaleo/scaffolder-theme-material) already provides the basis to implement extensions. By default it returns the compiled stub as is, but you can hook up there and make the changes you want.


Let's [change](https://github.com/mpaleo/scaffolder-theme-material/blob/1f798185431f19b80a0c5b40098ec5a1c9f8b49e/src/ScaffolderTheme/MaterialThemeExtension.php#L29) the text "Starter material template" from the welcome view to "Extension working!"
```php
public function runAfterWelcomeViewIsCompiled($compiledStub, $scaffolderConfig)
{
    return str_replace('Starter material template', 'Extension working!', $compiledStub);
}
```


You could also add more functionalities to the generator using views. The theme should [load](https://github.com/mpaleo/scaffolder-theme-material/blob/1f798185431f19b80a0c5b40098ec5a1c9f8b49e/src/ScaffolderTheme/ScaffolderThemeServiceProvider.php#L17) the extension [views](https://github.com/mpaleo/scaffolder-theme-material/blob/master/resources/extension-views/extension.blade.php) using the `scaffolder.theme.extension` vendor. For instance, you can add more fields to the scaffolderConfig, and use them in the desired extension.

#### Important
Be careful to not screw up in the extension implementation, because is the last step in the compile pipeline, and the content returned by the extension, is what the compiler stores.