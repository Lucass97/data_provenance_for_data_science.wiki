The following pseudocode describes how provenance is captured in relation to changes in the dimensionality of a dataframe, including various types of operations like feature selection, feature augmentation, instance drop, instance generation, dimensionality reduction, space augmentation, and space transformation:

### Pseudocode

```python
def get_prov_space_transformation(tracker, dataframe_state: DataFrameState,
                                  feature_mapping: dict = {}) -> None:
    """
    Captures the provenance related to a change in the dataframe's dimensionality.
    This function uses indexes and can only be used if the operation for capturing provenance does not involve reindexing.
    
    :param tracker: Provenance Tracker
    :param dataframe_state: Input and output DataFrame state.
    :param feature_mapping: Mapping between the features of the output DataFrame and the input DataFrame.
    :return: None
    """

    df_input = dataframe_state.df_input_copy
    df_output = dataframe_state.df_output

    # Split rows and columns to iterate specifically for these groups.
    dropped_rows = df_input.index.difference(df_output.index)
    dropped_cols = df_input.columns.difference(df_output.columns)
    augs_rows = df_output.index.difference(df_input.index)
    augs_cols = df_output.columns.difference(df_input.columns)
    int_rows = df_output.index.intersection(df_input.index)

    used_entities = []
    generated_entities = []
    used_cols = set()

    output_values = df_output.to_numpy()

    # Determine the type of function using some conditions based on the groups.
    function_name = (...)

    # Iterate over the removed rows to find values deleted due to an Instance Drop operation
    for index in dropped_rows:
        for _, col_name in feature_mapping.items():
            # Pop to remove and set aside the entity in question
            used_entity = dataframe_state.index_col_to_input_entities.pop((index, col_name), None)
            
            # Handle used_entity
            ...

    # Iterate over the added rows to find values added due to an Instance Generation operation
    for index in augs_rows:
        for col_name, _ in feature_mapping.items():
            
            generated_entity = tracker.global_state.create_entity(df_output[index, col_name])
            # Replace the new entity in the coordinates where the old one was present
            dataframe_state.index_col_to_input_entities[(index, col_name)] = generated_entity
            
            # Handle generated_entity with respective lists
            ...

    # Iterate over the remaining rows to find values added/removed due to feature removal/addition
    for index in int_rows:
        
        # Iterate over the removed columns
        for col_name in dropped_cols:
            
            # The column was not actually removed but renamed.
            if col_name in set(feature_mapping.values()):
                continue

            # Replace the new entity in the coordinates where the old one was present
            used_entity = dataframe_state.index_col_to_input_entities.pop((index, col_name), None)
            
            # Handle used_entity with respective lists
            ...
        
        # Iterate over the added columns
        for col_name in augs_cols:
            
            # The column was not actually added but renamed.
            if col_name in feature_mapping:
                continue

            generated_entity = global_state.create_entity(value=df_output[index, col_name])
            # Replace the new entity in the coordinates where the old one was present
            dataframe_state.index_col_to_input_entities[(index, col_name)] = generated_entity
            # Handle generated_entity with respective lists
            ...

    # Create the activity and the corresponding relation if and only if entities were generated and used.
    if len(generated_entities) > 0 or len(used_entities) > 0:
        act_id = global_state.create_activity(function_name, other_parameters=...)
        global_state.create_relation(act_id=act_id, other_parameters=...)
```