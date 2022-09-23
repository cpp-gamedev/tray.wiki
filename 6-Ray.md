## Introduction

A ray is a line with a fixed starting point (but no endpoint). This can be modelled using two vectors: a position and a direction.

## Code

### Unit Vectors

A unit vector is simply one whose length is exactly `1.0`. They are useful to indicate directions, since the magnitude of such a vector is mostly irrelevant, and also for further computation as the magnitude is always 1. We shall use a right-handed coordinate system: +x goes right, +y goes up, and +z goes away from the screen (which means -z goes "ahead" in the scene), with the origin at the centre of the space. Let's establish that by defining some constant vectors:

```cpp
template <typename Type>
constexpr auto zero_v = Type{};
template <typename Type>
constexpr auto one_v = static_cast<Type>(1);

template <typename Type = float>
constexpr auto left_v = Vec<Type, 3>{-one_v<Type>, zero_v<Type>, zero_v<Type>};
template <typename Type = float>
constexpr auto right_v = Vec<Type, 3>{one_v<Type>, zero_v<Type>, zero_v<Type>};
template <typename Type = float>
constexpr auto up_v = Vec<Type, 3>{zero_v<Type>, one_v<Type>, zero_v<Type>};
template <typename Type = float>
constexpr auto down_v = Vec<Type, 3>{zero_v<Type>, -one_v<Type>, zero_v<Type>};
template <typename Type = float>
constexpr auto forward_v = Vec<Type, 3>{zero_v<Type>, zero_v<Type>, -one_v<Type>};
template <typename Type = float>
constexpr auto backward_v = Vec<Type, 3>{zero_v<Type>, zero_v<Type>, one_v<Type>};
```

Now a class can encapsulate the unit vector invariant:

`nvec3.hpp`

```cpp
class nvec3 {
 public:
  nvec3() = default;
  nvec3(fvec3 const vec) : m_vec{normalize(vec)} {}

  fvec3 const& vec() const { return m_vec; }
  operator fvec3 const&() const { return vec(); }

 private:
  fvec3 m_vec{forward_v<>};
};
```

Defaults to pointing forwards (z = -1), and provides a constructor to normalize any arbitrary input. Ideally the input should not be zero: although we've handled that in `normalize`, the resulting `nvec3` would not really be a unit vector. (It would have otherwise held `inf` / `NaN` or thrown a hardware floating point exception for division by zero; in my opinion this is a bit more acceptable.)

### Ray

With all that in hand, the class for Ray is just a POD:

```cpp
struct Ray {
  fvec3 origin{};
  nvec3 direction{};
};
```

It will be useful to obtain a point on a ray via its parametric form: `p = ray.origin + t * ray.direction`, where `t` is a positive float. (Negative `t` means that the point will be in the opposite direction of the ray.)

Let's add a member function to compute that:

```cpp
constexpr fvec3 at(float const t) const { return origin + t * direction.vec(); }
```

TODO: incorporate the above into image output, minimizing additional complexity
