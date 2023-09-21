This pseudocode outlines the process of capturing provenance for join operations, including left join, right join, and cross join (cartesian product). It also handles the generation of provenance information and distinguishes between different types of join operations. Activities and relations are created to represent these changes in the provenance data. Provenance capture for the join operation requires specific parameters to be provided, including `left_keys`, `right_keys`, `suffixes`, and `_merge_feature`.

The `ProvenanceTracker`'s wrapper function recognizes when the merge function is invoked and adds `_merge_feature` to the parameters even if it wasn't explicitly specified, aiding in provenance generation. This function also computes suffixes externally. For more details, refer to the [How it works](how-it-works) page.

### Pseudocode

1. Determine the function name based on the 'how' parameter.
2. Initialize variables and sets of suffixes.
3. Identify common keys and columns.
4.  Iterate over each record in the output dataframe:
    1. Calculate hash values for the left and right rows.
    2. Iterate over output columns:
        1. Create a new entity for the output value.
        2. Replace the new entity in the coordinates where the old one was present.
        3. Handle the generated entity with relevant lists.
        4. Create a derivation relation between the used and generated entities.
        5. *Process cases where the column is present only on the left or in both dataframes:*
            - Get the indices of left rows with the same hash value.
            - For each index, if the column is present in the left or both dataframes have it in common:
                - Get the used entity from the left dataframe.
                - Handle the used entity with relevant lists.
                - Create a derivation relation between the used and generated entities.
        6. *Process cases where the column is present only on the right or in both dataframes:*
            - Get the indices of right rows with the same hash value.
            - For each index, if the column is present in the right dataframe or both dataframes have it in common:
                - Get the used entity from the right dataframe.
                - Handle the used entity with relevant lists.
                - Create a derivation relation between the used and generated entities.
5. Add all entities from the left and right dataframe to the invalidated list.
6. Create the activity and the corresponding relation only if entities were generated and used.