# Math관련

## GCD(Greatest common divisor. 최대공약수)
    - C++17 이상만. 그 이하는 __gcd 함수 사용
    - [Reference](https://en.cppreference.com/w/cpp/numeric/gcd)
```cpp
#include <numeric>
int main() {
    constexpr int p {2 * 2 * 3};
    constexpr int q {2 * 3 * 3};
    static_assert(2 * 3 == std::gcd(p, q));
}
```

## LCM(Least Common Multiple. 최소공배수)
    - C++17 이상만. 그 이하는 __gcd 함수 사용해서 구현 필요
    - [Reference](https://en.cppreference.com/w/cpp/numeric/lcm)
```cpp
#include <numeric>
#include <iostream>

#define OUT(...) std::cout << #__VA_ARGS__ << " = " << __VA_ARGS__ << '\n'

constexpr auto lcm(auto x, auto y) {
    return std::lcm(x,y);
}
constexpr auto lcm(auto head, auto...tail) {
    return std::lcm(head, lcm(tail...));
}

int main() {
    constexpr int p {2 * 2 * 3};
    constexpr int q {2 * 3 * 3};
    static_assert(2 * 2 * 3 * 3 == std::lcm(p, q));
    static_assert(225 == std::lcm(45, 75));

    OUT(lcm(2*3, 3*4, 4*5));
    OUT(lcm(2*3*4, 3*4*5, 4*5*6));
    OUT(lcm(2*3*4, 3*4*5, 4*5*6, 5*6*7));
}
```
Output:
```bash
lcm(2*3, 3*4, 4*5) = 60
lcm(2*3*4, 3*4*5, 4*5*6) = 120
lcm(2*3*4, 3*4*5, 4*5*6, 5*6*7) = 840
```

## SQRT(Square root, 제곱근(루트))
    - [Reference](https://cplusplus.com/reference/cmath/sqrt/)
```cpp
/* sqrt example */
#include <stdio.h>      /* printf */
#include <math.h>       /* sqrt */

int main ()
{
  double param, result;
  param = 1024.0;
  result = sqrt (param);
  printf ("sqrt(%f) = %f\n", param, result );
  return 0;
}
```

## POW(Power, 거듭제곱)
    - [Reference](https://cplusplus.com/reference/cmath/pow/)
```cpp
/* pow example */
#include <stdio.h>      /* printf */
#include <math.h>       /* pow */

int main ()
{
  printf ("7 ^ 3 = %f\n", pow (7.0, 3.0) );
  printf ("4.73 ^ 12 = %f\n", pow (4.73, 12.0) );
  printf ("32.01 ^ 1.54 = %f\n", pow (32.01, 1.54) );
  return 0;
}
```