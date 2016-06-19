# Examples

**Note**: see [Installing](https://github.com/controversial/livejson/wiki/Installing) for basic setup instructions.

## Basic usage

`livejson` is intentionally easy to use. Using `livejson` in its most basic form doesn't require much new knowledge, just use the same interface you're familiar with from `list`s and `dict`s.

### Initialization
To initialize a new file, just call `livejson.File`.
```python
import livejson
foo = livejson.File("test.json")
```
Now we have a new file, called `test.json`. It's as empty as JSON files get, it just contains `{}`.

You can open existing JSON files in exactly the same way, their contents will be preserved.

### Reading and writing
To read from and write to a `livejson.File`, just pretend it's a `dict`.

So, to write:
```python
foo["key"] = "value"
```
and to read it back:
```
bar = foo["key"]
```