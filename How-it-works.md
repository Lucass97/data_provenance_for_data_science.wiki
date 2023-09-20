This section aims to provide a broad overview of how the DPDS tool functions.

# Core

DPDS's main functionalities are encapsulated within the `ProvenanceTracker` class. This class serves the purpose of establishing the infrastructure for provenance capture and initializing and maintaining the data structures used in support. The idea is to offer a wrapper function that encapsulates the original functions of the `pd.DataFrame` class and adds provenance capture capabilities. In practice, thanks to this strategy, the invocation of all methods (not necessarily all of them) will trigger provenance capture.

Additional features of this wrapper method include the invocation of additional methods capable of performing change analysis to capture the differences between the input dataframe and the output of the original function. There is a method for each category of capturable provenance changes, such as data manipulation, data transformation, space transformation, and more.

Based on the aforementioned, a new object called `TrackedDataFrameMeta` has been defined. It leverages the concept of metaclasses in Python, allowing for the customization of class behavior. This metaclass is capable of inheriting all the properties and functions of a standard pandas dataframe, automatically wrapping all the methods inherited from the superclass using the wrapper function contained within `ProvenanceTracker`. Additionally, through the use of metaclasses, the `tracker_id` property is added to mark the resulting dataframe with a unique identifier. This unique ID allows for the isolation of the tracked dataframe from others. Unlike previous versions, thanks to this feature, it is possible to track multiple dataframes (n dataframes) instead of just one.

The `ProvenanceTracker` object provides the `subscribe()` function, which allows for subscribing to either 1 or n dataframes for provenance tracking. After calling the subscribe function, the corresponding tracked dataframes (`TrackedDataFrame`) are returned, with nearly all methods inherited from `pd.DataFrame` encapsulated for provenance capture.

# Data Structures

## DataframeState

Each tracked dataframe is associated with a `DataframeState`. The `ProvenanceTracker` stores, through a dictionary with the `tracker_id` as the key, all dataframes currently subscribed for provenance tracking.

| Property                    | Description                                                                                                      |
|-----------------------------|------------------------------------------------------------------------------------------------------------------|
| `tracker_id `                 | A unique identifier representing the individual dataframe.                                                       |
| `df_input`                    | The input dataframe.                                                                                             |
| `df_input_copy`               | A copy of the input dataframe.                                                                                    |
| `df_output`                   | The dataframe obtained after a transformation.                                                                   |
| `index_col_to_input_entities` | A dictionary mapping (index, col) pairs to their corresponding entities.                                           |
| `hash_df_input`               | An object containing the hash signature of each column of df_input.                                                |
| `hash_df_output`              | An object containing the hash signature of each column of df_output.                                               |
| `hash_df_output_common_index` | An object containing the hash signature of each column of df_output, but only for indices common with df_input.   |
| `hash_rows_to_indexes`        | An object containing the hash signature for each row of df_input.                                                  |

The objects that involve hash signature calculation are used to understand how the dataframe has changed. They are calculated at the end of each provenance capture step. In particular, `hash_df_output_common_index` is useful for identifying renamed features, which would otherwise be captured incorrectly within a Space Transformation Activity.

# The Wrapper Function

This following pseudocode outlines how the wrapper function within the `ProvenanceTracker` class is designed to capture provenance information for dataframe operations. It handles different scenarios, such as disabling provenance tracking, capturing changes, and handling specific operations like `merge` (join) and feature renaming. The wrap function is responsible for triggering provenance capture and managing the tracking of changes to dataframes.

```python
def _wrapper_track_provenance(self, f, tracker_id: str):
    """
    Wrapper function for tracking provenance.

    This function acts as a wrapper for tracking provenance when a method of the TrackedDataFrame class is invoked.
    It triggers the wrap function to capture the provenance.

    :param f: The method or function to be wrapped for provenance tracking.
    :param tracker_id: The unique identifier of the tracker associated with the DataFrame.
    """

    def wrap(*args, **kwargs):
        
        # Retrieve the dataframe state from the global collection using tracker_id
        dataframe_state = self.global_state.dataframes_to_state[tracker_id]

        # Proceed if the property f is callable (i.e., it's a function)
        if callable(f):

            calling_function = inspect.stack()[1].function

            if f.__name__ == 'merge':
                kwargs['indicator'] = True

            result = f(*args, **kwargs)
            
            # Prevent recursive provenance capture
            if hasattr(dataframe_state.df_input, calling_function):
                return result

            dataframe_state.df_output = result

            # If the result is a dataframe, capture provenance.
            if isinstance(result, pd.DataFrame) or result is None:

                # In the case of an inplace operation or previously disabled provenance tracking
                if result is None:
                    dataframe_state.df_output = dataframe_state.df_input
                    dataframe_state.df_input = dataframe_state.df_input_copy

                if f.__name__ == '__setitem__':
                    dataframe_state.df_output = args[0]

                # Terminate provenance capture if it's disabled
                if not self.__dataframe_tracking:
                    
                    self.__prepare_for_next_operation(...)
                    
                    if result is None:
                        return result
                    else:
                        return self.create_tracked_dataframe(result, tracker_id=tracker_id)

                self.global_state.operation_number += 1

                dataframe_state.update_hash_df_output()
                dataframe_state.update_hash_df_output_common_index()

                # Handle the case where the invoked function is 'merge' (capture of join)
                if f.__name__ == 'merge':
                    
                    right_df_input = calculate_right_df(args, kwargs)

                    on = calculate_on(args, kwargs)
                    left_on = calculate_left_on(args, kwargs)
                    right_on = calculate_right_on(args, kwargs)
                    suffixes = calculate_suffixes(kwargs)

                    if on is not None:
                        left_on = on
                        right_on = on

                    if kwargs['how'] == 'cross':
                        left_on = set()
                        right_on = set()

                    # Retrieve the dataframe state for right_df_input
                    dataframe_state_right = self.global_state.dataframes_to_state[right_df_input.tracker_id]

                    dataframe_state.update_hash_row()
                    dataframe_state_right.update_hash_row()

                    # Capture provenance related to the join operation.
                    get_prov_join(...)
                else:
                    feature_mapping = get_prov_feature_rename(...)

                    get_prov_space_transformation(...)

                    get_prov_value_change(...)

                if not self.global_state.current_activities:
                    get_prov_no_change(...)

                self.__prepare_for_next_operation(...)


            if isinstance(result, pd.DataFrame):
                return self.create_tracked_dataframe(result, tracker_id=tracker_id)
            else:
                return result

    return wrap
```

# Provenance Capture Functions

As mentioned in the previous section, the wrapper function is responsible for adding provenance capture functionality to dataframe functions. The actual provenance capture functions are delegated to other functions:

| Function | Description | Explanation |
|---|---|---|
| *Feature Selection* | One or more features are removed. | [get_prov_space_transformation(...)](Space-Transformation-‐-explained) |
| *Instance Drop* | One or more records are removed. | [get_prov_space_transformation(...)](Space-Transformation---explained) |
| *Feature Augmentation* | One or more features are added. | [get_prov_space_transformation(...)](Space-Transformation---explained) |
| *Instance Generation* | One or more records are added. | [get_prov_space_transformation(...)](Space-Transformation---explained) |
| *Dimensionality Reduction* | Features and records are added/removed. The overall number of removed features and records is greater than those added. | [get_prov_space_transformation(...)](Space-Transformation---explained) |
| *Space Augmentation* | Features and records are added/removed. The overall number of added features and records is greater than those removed. | [get_prov_space_transformation(...)](Space-Transformation---explained) |
| *Space Transformation* | Features and records are added/removed. In this case, there can be a reduction in dimensionality for one axis and a space augmentation for the other. | [get_prov_space_transformation(...)](Space-transformation---explained) |
| *Value Transformation* | The values of one or more features are transformed. | [get_prov_value_change(...)](Data-Transformation---explained) |
| *Imputation* | Missing values in one or more features are filled with estimated values. | [get_prov_value_change(...)](Data-Transformation---explained) |
| *Feature Rename* | One or more features are renamed. | [get_prov_feature_rename(...)](Data-Manipulation---explained) |
| *Join* | Two datasets are combined based on a common attribute or key. | [get_prov_join(...)](Data-Combination---explained) |
| *Cartesian Product* | Two datasets are combined resulting in a Cartesian product. | [get_prov_join(...)](Data-Combination---explained) |