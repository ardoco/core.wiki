The ArDoCo-Core is a maven project and can be embedded by using its specs (from the [pom](https://github.com/ArDoCo/Core/blob/main/pom.xml)). 

If you don't want to run the Core by its [main function](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L54) you can call [runTest()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L58) or [runDocumentation()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L62) directly.

The [documentation](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L2) or [test file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L3) can be specified in the [configuration file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties).

If you run the Core, all pipeline stages are executed.

The results that should be printed can be specified in the [FilesWriter](https://github.com/ArDoCo/Core/blob/63442034f6fadd34afc8ad36e79322c0acc7cd5a/src/main/java/modelconnector/helpers/FilesWriter.java#L34) and in [run()](https://github.com/ArDoCo/Core/blob/main/src/main/java/modelconnector/Starter.java#L66).

The output file is specified in the [config file](https://github.com/ArDoCo/Core/blob/main/src/main/resources/config.properties#L5).

# Development Setup
If you want to develop at this project, make sure to set the following to ensure unified code style.

## Formatter

Please use the provided [formatter](https://github.com/ArDoCo/Core/blob/main/formatter.xml).

Additionally, make use of the spotless-plugin for maven to format your code. You can run it via `mvn spotless:apply` ([more info](https://github.com/diffplug/spotless/tree/main/plugin-maven)).

## Save Actions

Go to your Eclipse Workspace folder and change the file `.metadata/.plugins/org.eclipse.core.runtime/.settings/org.eclipse.jdt.ui.prefs`.
There exchange all the `sp_cleanup.` properties to the following:

```
sp_cleanup.add_default_serial_version_id=true
sp_cleanup.add_generated_serial_version_id=false
sp_cleanup.add_missing_annotations=true
sp_cleanup.add_missing_deprecated_annotations=true
sp_cleanup.add_missing_methods=false
sp_cleanup.add_missing_nls_tags=false
sp_cleanup.add_missing_override_annotations=true
sp_cleanup.add_missing_override_annotations_interface_methods=true
sp_cleanup.add_serial_version_id=false
sp_cleanup.always_use_blocks=true
sp_cleanup.always_use_parentheses_in_expressions=true
sp_cleanup.always_use_this_for_non_static_field_access=false
sp_cleanup.always_use_this_for_non_static_method_access=false
sp_cleanup.convert_functional_interfaces=true
sp_cleanup.convert_to_enhanced_for_loop=true
sp_cleanup.convert_to_enhanced_for_loop_if_loop_var_used=false
sp_cleanup.correct_indentation=true
sp_cleanup.format_source_code=true
sp_cleanup.format_source_code_changes_only=false
sp_cleanup.insert_inferred_type_arguments=false
sp_cleanup.lazy_logical_operator=false
sp_cleanup.make_local_variable_final=true
sp_cleanup.make_parameters_final=false
sp_cleanup.make_private_fields_final=true
sp_cleanup.make_type_abstract_if_missing_method=false
sp_cleanup.make_variable_declarations_final=false
sp_cleanup.merge_conditional_blocks=false
sp_cleanup.never_use_blocks=false
sp_cleanup.never_use_parentheses_in_expressions=false
sp_cleanup.number_suffix=true
sp_cleanup.on_save_use_additional_actions=true
sp_cleanup.organize_imports=true
sp_cleanup.push_down_negation=false
sp_cleanup.qualify_static_field_accesses_with_declaring_class=false
sp_cleanup.qualify_static_member_accesses_through_instances_with_declaring_class=true
sp_cleanup.qualify_static_member_accesses_through_subtypes_with_declaring_class=true
sp_cleanup.qualify_static_member_accesses_with_declaring_class=false
sp_cleanup.qualify_static_method_accesses_with_declaring_class=false
sp_cleanup.remove_private_constructors=true
sp_cleanup.remove_redundant_modifiers=true
sp_cleanup.remove_redundant_semicolons=true
sp_cleanup.remove_redundant_type_arguments=true
sp_cleanup.remove_trailing_whitespaces=true
sp_cleanup.remove_trailing_whitespaces_all=true
sp_cleanup.remove_trailing_whitespaces_ignore_empty=false
sp_cleanup.remove_unnecessary_array_creation=false
sp_cleanup.remove_unnecessary_casts=true
sp_cleanup.remove_unnecessary_nls_tags=false
sp_cleanup.remove_unused_imports=true
sp_cleanup.remove_unused_local_variables=false
sp_cleanup.remove_unused_private_fields=true
sp_cleanup.remove_unused_private_members=false
sp_cleanup.remove_unused_private_methods=true
sp_cleanup.remove_unused_private_types=true
sp_cleanup.simplify_lambda_expression_and_method_ref=false
sp_cleanup.sort_members=false
sp_cleanup.sort_members_all=false
sp_cleanup.use_anonymous_class_creation=false
sp_cleanup.use_autoboxing=true
sp_cleanup.use_blocks=true
sp_cleanup.use_blocks_only_for_return_and_throw=false
sp_cleanup.use_directly_map_method=false
sp_cleanup.use_lambda=true
sp_cleanup.use_parentheses_in_expressions=false
sp_cleanup.use_this_for_non_static_field_access=true
sp_cleanup.use_this_for_non_static_field_access_only_if_necessary=true
sp_cleanup.use_this_for_non_static_method_access=true
sp_cleanup.use_this_for_non_static_method_access_only_if_necessary=true
sp_cleanup.use_unboxing=true
sp_cleanup.use_var=false
```
