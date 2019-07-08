Hyperdock defines the parameter space as JSON. Parameters can be *fixed*, *grid*, or a *distribution*.

Below is a complete example containing three parameters: a (fixed), b (grid), c (distribution):
```json
{
  "a": "some_value",
  "b": [1, 2, 3],
  "c": {
      "hdock_distr": "expon",
      "hdock_samples": 2,
      "hdock_distr_kwargs": {
          "scale": 5
      },
      "hdock_seed": 1,
  }
}
```

This will generate _6_ parameter combinations, that is the cartesian product of three values of "b" and the two samples from "c":
```json
{"a": "some_value", "b": 1, "c": 2.698029186295927}
{"a": "some_value", "b": 2, "c": 2.698029186295927}
{"a": "some_value", "b": 3, "c": 2.698029186295927}
{"a": "some_value", "b": 1, "c": 6.370626265066521}
{"a": "some_value", "b": 2, "c": 6.370626265066521}
{"a": "some_value", "b": 3, "c": 6.370626265066521}
```

## Fixed Parameters
As the name implies is a constant. It can be anything except a list. If you want a list as your constant add your list inside another list. This will be treated as a grid parameter with only one value.

## Grid Parameters
Lists containing values used to create the cartesian product of the parameter space.

## Distribution Parameters
Are defined using an object containing the following keys:

- `hdock_distr` - the name of a [scipy.stats.distributions](https://docs.scipy.org/doc/scipy/reference/stats.html) distribution, e.g. "expon".
- `hdock_samples` - the number of samples to be drawn from the distribution.
- `hdock_distr_kwargs` _(optional)_  - keyword arguments passed to the distribution.
- `hdock_seed` _(optional)_ - the seed used when sampling from the distribution, default value is 0.

## Multiple Parameter Spaces
The entire parameter space can be in a list to define to allow for creating multiple disjoint spaces. See example below:

```json
[
  {
    "d": [1, 2],
    "e": [3, 4]
  },
  {
    "f": [5, 6],
    "g": 3
  }
]
```

Which output:
```json
{"d": 1, "e": 3}
{"d": 1, "e": 4}
{"d": 2, "e": 3}
{"d": 2, "e": 4}
{"f": 5, "g": 3}
{"f": 6, "g": 3}
```