This page will showcase some examples related to capturing provenance for the *Imputation function*.

# Example #1

Capturing provenance using the `fillna` method.

```python
df = pd.DataFrame({'A': [0, 0, 1, 2, 0],
                       'B': [0, np.nan, 0, 1, 0],
                       'C': [0, 1, np.nan, 3, 4],
                       'D': [0, 1, 2, 3, 4]
                       })

tracker = ProvenanceTracker()

df = tracker.subscribe(df)

df = df.fillna(5)
```
## Activities

| Activity #1 | |
|:---|:---|
| id| activity:40da27d0-c8b7-4a9a-ad81-ef2baaedcd71  |
| function_name | Imputation |
| used_features | ['B', 'C'] |
| description | fillna |
| code | `df = df.fillna(5)` |
| code_line | 22 |
| tracker_id | tracker:0169d4ea-474f-4f5f-bfb2-1881b09c1b99 |
| operation_number | 1 |

# Example #2

Capturing provenance using the `applymap` method. The method takes as input a lambda function `lambda x: 5 if pd.isnull(x) else x`, which is applied to each element of the dataframe. Since the function contains a condition that ensures replacement only for null values, the *Imputation* is correctly detected for the '**C**' and '**B**' features.

```python
df = pd.DataFrame({'A': [0, 0, 1, 2, 0],
                       'B': [0, np.nan, 0, 1, 0],
                       'C': [0, 1, np.nan, 3, 4],
                       'D': [0, 1, 2, 3, 4]
                       })

tracker = ProvenanceTracker()

df = tracker.subscribe(df)

df = df.applymap(lambda x: 5 if pd.isnull(x) else x)
```
## Activities

| Activity #1 | |
|:---|:---|
| id| activity:03852922-54ab-4f5b-85cf-bfb639231824  |
| function_name | Imputation |
| used_features | ['C', 'B'] |
| description | applymap |
| code | `df = df.applymap(lambda x: 5 if pd.isnull(x) else x)` |
| code_line | 22 |
| tracker_id | tracker:75141cce-f341-485c-8e09-dfb12ddaeccc |
| operation_number | 1 |

# Example #3

Capturing provenance using assignment. In this example, a constant value is assigned to all elements of the '**A**' column using the `=` operator. Since the column '**A**' only has null values, the *Imputation function* will be detected instead of the *Value Transformation function*.

```python
df = pd.DataFrame({'A': [np.nan, np.nan, np.nan, np.nan, np.nan],
                       'B': [0, 2, 0, 1, 0],
                       'C': [0, 1, 1, 3, 4],
                       'D': [0, 1, 2, 3, 4]
                       })

tracker = ProvenanceTracker()

df = tracker.subscribe(df)

df =  df['A'] = 5
```
## Activities

| Activity #1 | |
|:---|:---|
| id| activity:06007494-d274-4b01-97e0-6f177a45d0bd |
| function_name | Imputation |
| used_features | ['A'] |
| description | \_\_setitem\_\_ |
| code | ` df['A'] = 5` |
| code_line | 22 |
| tracker_id | tracker:f21e2ecd-81c5-4208-94a6-e72bd6da3126 |
| operation_number | 1 |




