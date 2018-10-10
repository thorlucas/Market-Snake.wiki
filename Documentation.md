# `core.py`

## `class AbstractPeriod(object)`

Base class representing a period of anything. This is inherited by price period, or SMA period. It holds a dictionary of values which can be accessed simply as an attribute. It also defines how arithmetic between periods works. Additionally, it provides comparison functions which are used to maintain periods in order of date.

### `def __init__(self, timestamp, values)`

Creates a new period with a specific timestamp and with arbitrary values.

#### Parameters

* **timestamp** is a `datetime.datetime` object for when this period occurred.
* **values** is a dictionary of attribute value pairs, e.g. `{'ema':4.3}`. That value will then be accessible by `period.ema`

### `def __getattr__(self, key)`

#### Parameters

* **key** is the key to fetch from the `values` object.

### `def __lt__(self, other)`

Compares this period with either another period or directly with a datetime. It returns true if this period is *newer* than the other.

#### Parameters

* **other** is a either another period or a `datetime.datetime` object with which to compare.

#### Usage
```python
p1 < p2 # True if p1 is newer than p2.
```

### `def __gt__(self, other)`

This is the opposite of `__lt__(self, other)`, returning true if this period is older than the other.

### `def __eq__(self, other)`

Returns true if the two periods occurred at the same time.

**Note:** This does *not* mean that the values are the same. Just that the periods occurred simultaneously.