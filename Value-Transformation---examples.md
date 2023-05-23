# Example #1

Capturing provenance using the `apply` method.

```python
df = pd.DataFrame({'A': [0, 0, 1, 2, 0],
                       'B': [0, np.nan, 0, 1, 0],
                       'C': [0, 1, np.nan, 3, 4],
                       'D': [0, 1, 2, 3, 4]
                       })

tracker = ProvenanceTracker()

df = tracker.subscribe(df)

df['A'] = df['A'].apply(lambda x: x * 2)
```
## Activities



|Activity #1| |
|---|---|
| id|activity:6ede8767-f867-4db9-8a0f-e9e0f92574f9 |
| function_name | Value Transformation |
| used_features | ['A'] |
| description | \_\_setitem\_\_ |
| code | df['A'] = df['A'].apply(lambda x: x * 2) |
| code_line | 22 |
| tracker_id | tracker:af6c2f19-cafa-4408-a47e-8cf7691f9978 |
| operation_number | 1 |

## Graph Visualization

![graph](https://github.com/Lucass97/data_provenance_for_data_science/assets/22822809/131e54a0-e231-40a3-bd10-64f22dc26359)



