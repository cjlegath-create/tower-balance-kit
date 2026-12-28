# tower-balance-kit
A small offline calculator for comparing tower damage and cost efficiency.


## Use

Download the repository and open `index.html` in a modern browser. No build step, dependencies, network requests, or account are required.

Enter damage per hit, seconds between hits, and total cost for each tower. Results update as you type.

## Model

- DPS = damage per hit / seconds between hits.
- Efficiency = DPS * 1,000 / total cost.

This is a sustained single-target estimate. It does not model range, splash damage, targeting, buffs, or downtime.
Include upgrade costs in the total when comparing upgraded towers.

## License

MIT; see LICENSE.
