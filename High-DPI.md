It's highly recommended to use only Density-independent Pixel unit (`_dp`) to make your application correctly handle
systems with high DPI. In AUI, all units are density independent except `_px`. The only purpose of the `_px` unit is to
define lines of exact one or two pixels wide.

# AMetric
`AMetric` is used to store dimensions in scalable units (dp, pt, etc...).

## Initialization

Common usage:

```c++
AMetric a = 5_dp;
a.getValuePx() // 5 on 100% scale, 6 on 125% scale, etc
```

AMetric can be also initialized via value and unit:

```c++
AMetric a(5, T_DP);
```

AMetric can be also initialized with zero without unit specified (in this case, AMetric::getUnit will return T_PX):

```c++
AMetric zero1 = 0; // zero pixels
AMetric zero2 = {}; // also zero pixels
```

However, if you try to specify nonzero integer without unit, it will produce a runtime error:

```c++
AMetric a = 5; // runtime error
```



## Supported units

Here's table of currently supported units:

| Unit                       | Enum | Literal | Value                       |
| -------------------------- | ---- | ------- | --------------------------- |
| Density-independent Pixels | T_DP | _dp     | px * `scale_factor`         | 
| Typography point           | T_PT | _pt     | px * `scale_factor` * 4 / 3 |
| Pixels                     | T_PX | _px     | px                          |

