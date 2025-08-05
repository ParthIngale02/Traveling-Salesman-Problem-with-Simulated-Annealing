# Traveling-Salesman-Problem-with-Simulated-Annealing
# Traveling Salesman Problem Solver using Simulated Annealing

This project applies simulated annealing to approximate a solution to the classic Traveling Salesman Problem (TSP). The problem involves finding the shortest possible route that visits 50 cities exactly once and returns to the starting point.

---

## 🌐 Problem Setup

- 50 cities on a 2D plane (coordinates from `us50.txt`)
- Distance matrix calculated using Euclidean distance
- Simulated annealing with two types of “local” move sets:
  - Path segment reversal
  - Path segment insertion

---

## 🧰 Tools Used

- Python 3
- `numpy`
- `matplotlib`
- `random` (for path mutations)
- Simulated Annealing (custom logic)

---

## 📁 Files

| File             | Description                                    |
|------------------|------------------------------------------------|
| `tsp_solver.ipynb` | Notebook with full implementation and visual output |
| `us50.txt`       | Coordinates of 50 cities in 2D space           |

---

## 📊 Output

- Final route plotted with city labels
- Total distance of the best path found
