# NetworkLagrange

**Where should you put one server so users around the world get the lowest total latency?**

NetworkLagrange answers this with a small C++ optimizer. You give it cities, their coordinates and how much traffic each one sends. It finds the point on Earth that minimizes the total traffic-weighted distance to all of them.

The name comes from **Lagrange points** in orbital mechanics: spots where competing pulls balance out. Here, each city "pulls" the server towards itself, harder if it has more traffic.

## Result

With the 7 cities in [`nodes.csv`](nodes.csv):

| City | Weight (traffic) |
|------|------|
| New York | 800 |
| Tokyo | 700 |
| Mumbai | 600 |
| London | 500 |
| Rio de Janeiro | 400 |
| Sydney | 300 |
| Lagos | 300 |

the best spot is **42.93° N, 28.59° E**, in the Black Sea near Bulgaria. It takes about **4 ms** to compute.

Open [`map_result.geojson`](map_result.geojson) on GitHub or at [geojson.io](https://geojson.io) to see it on a map.

## How it works

1. **Distance:** the [Haversine formula](https://en.wikipedia.org/wiki/Haversine_formula) gives the real distance along the Earth's surface between two points, in km
2. **Cost:** for a possible server spot, add up `weight × distance` for every city. Lower is better
3. **Starting point:** the weighted average of all city coordinates
4. **Gradient descent:** check how the cost changes when the spot moves a tiny bit north/south and east/west (central differences). Then move "downhill", where the cost drops
5. **Slow down over time:** the step size shrinks by 0.5% every round, so the search settles on the answer instead of bouncing around it
6. **Stop** when the slope is almost flat, or after 3000 rounds

## Run it

```bash
g++ -O2 -o optimizer main.cpp optimizer.cpp
./optimizer
```

It prints the progress and the final location, and writes `map_result.geojson`.

**Use your own cities:** edit `nodes.csv`. One city per line:
```
name,latitude,longitude,weight
```

## Files

| File | What it does |
|------|-------------|
| `optimizer.hpp / .cpp` | Haversine distance, cost function, gradient descent |
| `main.cpp` | Reads `nodes.csv`, runs the optimizer, writes the GeoJSON map |
| `nodes.csv` | Input cities |
| `map_result.geojson` | Output map: red marker is the server |

## Limitations and next steps

- **Distance ≠ latency.** Real latency depends on fiber routes and hops, not straight-line distance. A next step is to use measured ping data
- **Longitude is clamped, not wrapped,** at ±180°. A server near the Pacific date line can't "wrap around"
- **May find a local best, not the global best,** because the starting point is a flat average of lat/lon. Trying several starting points would fix this
- **One server only.** Placing *k* servers is a k-median problem, a natural extension

## License

MIT, see [LICENSE](LICENSE).
