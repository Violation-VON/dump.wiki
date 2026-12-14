## Yaw

Horizontal rotation around the `Vector.Z` axis relative to the world forward direction, in degrees.

- North (-`Vector.Y`) is `-90`
- East (+`Vector.X`) is `0`
- South (+`Vector.Y`) is `90`
- West (-`Vector.X`) is `180` or `-180`

Compass heading $\theta \in [0, 360)$ can be calculated as:

$$
\theta = (\mathrm{Yaw} + 90) \bmod 360
$$

```lua
local heading = (Yaw + 90) % 360
```

```cpp
double heading = std::fmod(Yaw + 90 + 360, 360);
```

```ts
const heading = (Yaw + 90 + 360) % 360;
```
