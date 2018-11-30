# Implementing Consistent Coding Conventions in DotNet Projects 

## Using EditorConfig

- Install the [EditorConfig Language Service Extension]() to enable the creation and edition of the .editorconfig file. 


root=true

[*.cs]
csharp_style_var_for_built_in_types = false:error
dotnet_style_object_initializer = true:warning

dotnet_sort_system_directives_first=true:error


# Example: Pascal Casing
[*.{cs,vb}]
dotnet_naming_rule.methods_and_properties_must_be_pascal_case.severity = error
dotnet_naming_rule.methods_and_properties_must_be_pascal_case.symbols  = method_and_property_symbols
dotnet_naming_rule.methods_and_properties_must_be_pascal_case.style    = pascal_case_style

dotnet_naming_symbols.method_and_property_symbols.applicable_kinds           = method,property,class
dotnet_naming_symbols.method_and_property_symbols.applicable_accessibilities = *

dotnet_naming_style.pascal_case_style.capitalization = pascal_case


### Important Links
https://ardalis.com/roslynator-for-vs-2017
https://gist.github.com/jmarolf/f53955b5ebc5f8ff8f3ce6ad5f64ce31
