This pseudocode outlines the process of capturing provenance information for both Value Transformation and Imputation activities in a single iteration,  unlike the previous version. It identifies changes in dataframe values and distinguishes between imputed values and value transformations. Activities and relations are created to represent these changes in the provenance data.

### Pseudocode

1. Initialize data structures.
2. Determine common columns.

3. For each index in the output dataframe:
    1. For each common column name:
        1. Get new_value from the output dataframe.
        2. Get previous used entity and old value from the same dataframe cell.
        
        3. If new value is not equal to old value:
            - If old value is null:
                - Imputation case.
            - Else:
                - Value change case.
                
            - Create the new entity.
            - Replace the new entity in the coordinates where the old one was present.
            - Create a derivation between the newly created entity and the used_entity.

> If a specific entry has been imputed, the corresponding column has been added to the imputed columns. If that same column is not present in the value transformation columns, it means that all entries for that specific feature have been imputed.

5. Create the activity and the corresponding relation only if entities were generated and used.