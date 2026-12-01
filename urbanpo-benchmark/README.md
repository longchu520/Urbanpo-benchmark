# UrbanPO Urban Layout Benchmark

A compact benchmark of **three author-constructed urban layout grids** for Beijing, Chicago, and Madrid at **three planning scales**:

| Scale | Folder | Grid size | Files |
|---|---|---|---|
| Block-Level | `data/block_8x8/` | 8 x 8 | `beijing.csv`, `chicago.csv`, `madrid.csv` |
| District-Level | `data/district_16x16/` | 16 x 16 | `beijing.csv`, `chicago.csv`, `madrid.csv` |
| City-Level | `data/city_20x20/` | 20 x 20 | `beijing.csv`, `chicago.csv`, `madrid.csv` |

## Grid format

- Comma-separated integers, **no header**.
- Each file is an `N x N` grid, where `N` is 8, 16, or 20.
- Cell values follow the land-use label set used in the UrbanPO manuscript:

| Value | Land-use type |
|---|---|
| 0 | Vacant land |
| 1 | Road |
| 2 | Residential |
| 3 | Commercial |
| 4 | Industrial |
| 5 | Public service facility |
| 6 | School |
| 7 | Green space |

Some cities do not use every label at every scale; this is expected and is recorded in `metadata.csv`.

## Repository layout

```text
urbanpo-benchmark/
├── README.md
├── metadata.csv
├── data/
│   ├── block_8x8/
│   │   ├── beijing.csv
│   │   ├── chicago.csv
│   │   └── madrid.csv
│   ├── district_16x16/
│   │   ├── beijing.csv
│   │   ├── chicago.csv
│   │   └── madrid.csv
│   └── city_20x20/
│       ├── beijing.csv
│       ├── chicago.csv
│       └── madrid.csv
└── scripts/
    ├── __init__.py
    └── load_benchmark.py
```

## Quick start

```python
import numpy as np

grid = np.loadtxt("data/district_16x16/beijing.csv", delimiter=",", dtype=int)
print(grid.shape)  # (16, 16)
```

or with pandas:

```python
import pandas as pd

grid = pd.read_csv(
    "data/city_20x20/madrid.csv",
    header=None,
).values
```

or with the bundled loader:

```python
from scripts.load_benchmark import load_city, load_all

beijing = load_city("beijing", "block_8x8")
all_grids = load_all()
```

Run the loader directly to check all nine grids:

```bash
python scripts/load_benchmark.py
```

## Metadata

`metadata.csv` contains one row per grid with:

- `scale`, `folder`, `city`, `grid_size`
- `file` (relative path)
- `num_cells`
- `count_0_vacant` ... `count_7_green_space`
- `sha256` checksum

## Data statement

All grid files in this repository were constructed by the authors.

## Citation

If you use this benchmark, please cite the UrbanPO manuscript:

> UrbanPO: Trajectory-Level Group Policy Optimization for Transportation-Aware Urban Layout Planning.

## License

The benchmark is original work by the repository authors. A license may be added by the repository owner if desired.
