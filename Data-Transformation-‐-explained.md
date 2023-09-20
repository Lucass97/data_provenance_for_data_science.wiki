This pseudocode outlines the process of capturing provenance information for both Value Transformation and Imputation activities in a single iteration,  unlike the previous version. It identifies changes in dataframe values and distinguishes between imputed values and value transformations. Activities and relations are created to represent these changes in the provenance data.

### Pseudocode

```python
def get_prov_value_change(tracker, dataframe_state: DataFrameState, extra_used_features: set = None)
    """
    """
    Captures the provenance related to a change in the values of the DataFrame.
    The type of generated activity can be of two types:
    Value Transformation: generic case.
    Imputation: the DataFrame column has undergone a replacement of null values.

    :param tracker: Provenance Tracker
    :param dataframe_state: Input and output DataFrame state.
    :param extra_used_features: Extra features used in the input. Indicates additional features that contribute to the generation of new entities.
    :return: None
    """

    df_input = dataframe_state.df_input_copy
    df_output = dataframe_state.df_output

    # Determine common columns
    int_columns = df_output.columns.intersection(df_input.columns)

    imp_cols = set()
    trans_cols = set()

    if extra_used_features is None:
        used_features = set()

    for index in df_output.index:

        for col_name in int_columns:

            new_value = df_output[i][col]

            used_entity = dataframe_state.index_col_to_input_entities[index, col_name]

            if used_entity is None:
                continue

            old_value = used_entity['value']

            if new_value != old_value:
                
                if old_value is None: # Imputation case
                    imp_cols.add(col_name)
                else: # Value change case
                    trans_cols.add(col_name)

                entity = tracker.global_state.create_entity(...)

                # Replace the new entity in the coordinates where the old one was present.
                dataframe_state.index_col_to_input_entities[(index, col_name)] = entity
                
                # Create a derivation between the newly created entity and the used_entity
                tracker.global_state.create_derivation(entity, used_entity)

                # Extra features to add
                for used_feature in used_features:

                    used_entity = dataframe_state.index_col_to_input_entities[(index, col_name)]

                    if used_entity is None:
                        continue

                    tracker.global_state.create_derivation(entity, used_entity)

    # If a specific entry has been imputed, the corresponding column has been added to imp_cols earlier.
    # If the same column is not present in trans_cols, it means that all entries for that specific feature have been imputed.
    imp_cols = imp_cols.difference(trans_cols)

    if len(imp_cols) > 0: 
        act_id = tracker.global_state.create_activity(function_name="Imputation", other_parameters=...)
        tracker.global_state.create_relation(act_id=act_id, other_parameters=...)
    if len(trans_cols) > 0:
        act_id = tracker.global_state.create_activity(function_name="Value Transformation", other_parameters=...)
        tracker.global_state.create_relation(act_id=act_id, other_parameters=...)
```