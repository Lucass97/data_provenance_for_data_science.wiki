This pseudocode outlines the process of capturing provenance for join operations, including left join, right join, and cross join (cartesian product). It also handles the generation of provenance information and distinguishes between different types of join operations. Activities and relations are created to represent these changes in the provenance data. Provenance capture for the join operation requires specific parameters to be provided, including `left_keys`, `right_keys`, `suffixes`, and `_merge_feature`.

The `ProvenanceTracker`'s wrapper function recognizes when the merge function is invoked and adds `_merge_feature` to the parameters even if it wasn't explicitly specified, aiding in provenance generation. This function also computes suffixes externally. For more details, refer to the [How it works](how-it-works) page.

### Pseudocode

```python
def get_prov_join(tracker, dataframe_state_left: DataFrameState, dataframe_state_right: DataFrameState, how: str,
                  left_keys: Set[str], right_keys: Set[str], suffixes: Tuple[str],
                  _merge_feature: bool = False) -> None:
    """
    Captures the provenance related to the join operation.
    Known issues to address: The merge operation can convert integer columns to float columns if they contain null values.
    Changing the type changes the hash of the row, resulting in missing corresponding indices.

    :param tracker: Provenance Tracker
    :param dataframe_state_left: The first input dataframe state.
    :param dataframe_state_right: The second input dataframe state.
    :param how: Type of join.
    :param left_keys: Set of keys used for the left dataframe.
    :param right_keys: Set of keys used for the right dataframe.
    :param suffixes: Suffixes for common keys.
    :param _merge_feature: Indicates if the merge feature has been previously generated for provenance.

    """
    
    # Determine the type of function based on the 'how' parameter
    function_name = "Join"
    if how == 'left':
        function_name = 'Left Join'
    if how == 'right':
        function_name = 'Right Join'
    if how == 'cross':
        function_name = 'Cartesian Product'
        left_keys = set()
        right_keys = set()

    used_features = set()
    left_suffix = suffixes[0]
    right_suffix = suffixes[1]

    # Get columns of left, right, and output dataframes
    left_columns = ...
    right_columns = ...
    output_columns = ...

    # Identify common keys and columns
    common_keys = ...
    common_columns = ...

    # Convert output dataframe to a dictionary of records
    records = ...

    index_col_to_input_entities = {}

    # Iterate over each record in the output dataframe
    for index, row in records.items():

        # Calculate hash values for the left and right rows
        left_hash_row = ...
        right_hash_row = ...

        # Iterate over output columns
        for col_name in output_columns:

            # Create a generated entity for the output value
            generated_entity = tracker.global_state.create_entity(...)
          
            # Replace the new entity in the coordinates where the old one was present
            dataframe_state.index_col_to_input_entities[(index, col_name)] = generated_entity
            
            # Handle generated_entity with respective lists
            ...

            index_col_to_input_entities[(index, col_name)] = generated_entity

            # Process left-only or both cases
            if row['_merge'] == 'left_only' or row['_merge'] == 'both':

                set_of_indexes = dataframe_state_left.hash_rows_to_indexes.get(left_hash_row, set())

                for left_index in set_of_indexes:

                    col_name_no_suffix = col_name.removesuffix(left_suffix)

                    if col_name in left_columns or col_name_no_suffix in common_columns or col_name in common_keys:

                        # Get and remove the used entity from the left dataframe state
                        used_entity = dataframe_state_left.index_col_to_input_entities[(left_index, col_name_no_suffix)]

                        # Handle used_entity with respective lists
                        ...

                        # Create a derivation relation between used and generated entities
                        tracker.global_state.create_derivation(used_entity, generated_entity)

            # Process right-only or both cases
            if row['_merge'] == 'right_only' or row['_merge'] == 'both':
                set_of_indexes = dataframe_state_right.hash_rows_to_indexes.get(right_hash_row, set())

                for right_index in set_of_indexes:

                    col_name_no_suffix = col_name.removesuffix(right_suffix)

                    if col_name in right_columns or col_name_no_suffix in common_columns or col_name in common_keys:

                        # Get and remove the used entity from the right dataframe state
                        used_entity = dataframe_state_right.index_col_to_input_entities.get([(right_index, col_name_no_suffix)])

                        # Handle used_entity with respective lists
                        ...

                        # Create a derivation relation between used and generated entities
                        tracker.global_state.create_derivation(used_entity, generated_entity)
    
    # Add all entities from the left dataframe to the invalidated list
    for index in dataframe_state_left.index_col_to_input_entities:
        ...
    
    # Add all entities from the right dataframe to the invalidated list
    for index in dataframe_state_right.index_col_to_input_entities:
        ...

    # Create an activity and relation in the global state
    act_id = tracker.global_state.create_activity(function_name=function_name, other_parameters=...)

    tracker.global_state.create_relation(act_id=act_id, other_parameters=...)

    # Update the index_col_to_input_entities for the left and right dataframe states
    dataframe_state_left.index_col_to_input_entities = index_col_to_input_entities
    dataframe_state_right.index_col_to_input_entities = {}

    # Remove the '_merge' column from the output dataframe if the merge feature is not required
    if not _merge_feature:
        del df_output['_merge']

```