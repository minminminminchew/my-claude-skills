# Advanced Pandas Patterns

## Table of Contents
- [Window Functions](#window-functions)
- [Time Series Operations](#time-series-operations)
- [Multi-Index Operations](#multi-index-operations)
- [Complex Transformations](#complex-transformations)
- [Memory Optimization](#memory-optimization)

## Window Functions

### Rolling calculations
```python
# Rolling mean/sum
df['rolling_mean'] = df['value'].rolling(window=7).mean()
df['rolling_sum'] = df['value'].rolling(window=7, min_periods=1).sum()

# Expanding (cumulative)
df['cumsum'] = df['value'].expanding().sum()
df['cummax'] = df['value'].expanding().max()
```

### Ranked and shifted data
```python
# Rank within groups
df['rank'] = df.groupby('category')['value'].rank(method='dense')

# Lag/lead values
df['prev_value'] = df.groupby('id')['value'].shift(1)
df['next_value'] = df.groupby('id')['value'].shift(-1)

# Percent change
df['pct_change'] = df.groupby('id')['value'].pct_change()
```

## Time Series Operations

### Date parsing and indexing
```python
# Parse dates
df['date'] = pd.to_datetime(df['date'], format='%Y-%m-%d')
df = df.set_index('date')

# Date components
df['year'] = df.index.year
df['month'] = df.index.month
df['dayofweek'] = df.index.dayofweek
```

### Resampling
```python
# Downsampling (aggregate)
daily = df.resample('D').sum()
monthly = df.resample('M').agg({'sales': 'sum', 'count': 'mean'})

# Upsampling (fill)
hourly = df.resample('H').ffill()  # Forward fill
hourly = df.resample('H').interpolate()  # Linear interpolation
```

### Date range operations
```python
# Create date range
dates = pd.date_range('2024-01-01', periods=30, freq='D')

# Filter by date
df.loc['2024-01':'2024-03']  # Jan to March 2024
df.last('7D')  # Last 7 days
```

## Multi-Index Operations

### Creating MultiIndex
```python
# From groupby
grouped = df.groupby(['region', 'product']).sum()

# From columns
df = df.set_index(['region', 'product'])

# Access levels
df.loc['North']  # All North region
df.loc[('North', 'Widget')]  # Specific combination
df.xs('Widget', level='product')  # Cross-section
```

### Reshaping with stack/unstack
```python
# Wide to long
long_df = df.stack()

# Long to wide
wide_df = df.unstack(level='product')

# Reset multi-index
df.reset_index()
```

## Complex Transformations

### Conditional columns
```python
# np.where for binary conditions
df['flag'] = np.where(df['value'] > 100, 'high', 'low')

# np.select for multiple conditions
conditions = [
    df['value'] < 10,
    df['value'] < 50,
    df['value'] >= 50
]
choices = ['low', 'medium', 'high']
df['tier'] = np.select(conditions, choices)
```

### Explode nested data
```python
# List column to rows
df = df.explode('tags')

# JSON column to columns
df = pd.concat([df, df['json_col'].apply(pd.Series)], axis=1)
```

### Binning and categorization
```python
# Equal-width bins
df['bin'] = pd.cut(df['value'], bins=5)

# Custom bins
df['bin'] = pd.cut(df['value'], bins=[0, 10, 50, 100, float('inf')],
                   labels=['tiny', 'small', 'medium', 'large'])

# Quantile-based bins
df['quartile'] = pd.qcut(df['value'], q=4, labels=['Q1', 'Q2', 'Q3', 'Q4'])
```

## Memory Optimization

### Efficient dtypes
```python
# Downcast numeric types
df['int_col'] = pd.to_numeric(df['int_col'], downcast='integer')
df['float_col'] = pd.to_numeric(df['float_col'], downcast='float')

# Category for low-cardinality strings
df['status'] = df['status'].astype('category')

# Sparse arrays for mostly-null data
df['sparse_col'] = pd.arrays.SparseArray(df['sparse_col'])
```

### Memory usage inspection
```python
# Check memory usage
df.info(memory_usage='deep')
df.memory_usage(deep=True)

# Per-column optimization
for col in df.select_dtypes(include=['object']):
    if df[col].nunique() / len(df) < 0.5:
        df[col] = df[col].astype('category')
```

### Chunked processing
```python
# Process large files in chunks
chunks = pd.read_csv('large.csv', chunksize=100000)
result = pd.concat([process(chunk) for chunk in chunks])

# Or accumulate results
total = 0
for chunk in pd.read_csv('large.csv', chunksize=100000):
    total += chunk['value'].sum()
```
