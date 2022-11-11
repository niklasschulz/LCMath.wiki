**To use LCMath just include the header in your project**
```cpp
#include "lcmath.h"
```

**Currently the below functions exist**
```
lcmath::sqrt()
lcmath::cbrt()
lcmath::round()
lcmath::ceil()
lcmath::floor()
lcmath::abs()
lcmath::max()
lcmath::min()
lcmath::sin()
lcmath::cos()
```

**Examples**

Square root
`std::cout << lcmath::sqrt(77.4) << std::endl;`
Output:
`8.79773`

Cubic root
`std::cout << lcmath::cbrt(77.4) << std::endl;`
Output:
`4.26216`

Round
`std::cout << lcmath::round(77.4) << std::endl;`
Output:
`77`

Ceiling
`std::cout << lcmath::ceil(77.4) << std::endl;`
Output:
`78`

Floor
`std::cout << lcmath::floor(77.4) << std::endl;`
Output:
`77`

Absolute
`std::cout << lcmath::abs(-77.8) << std::endl;`
Output:
`77.8`

Max
`std::cout << lcmath::max(72.3, 55.0) << std::endl;`
Output:
`72.3`

Min
`std::cout << lcmath::min(72.3, 55.0) << std::endl;`
Output:
`55.0`

Sin
`std::cout << lcmath::sin(12.56, 50) << std::endl;`
Output:
`-0.00637057`

Cos
`std::cout << lcmath::cos(64) << std::endl;`
Output:
`0.438371`