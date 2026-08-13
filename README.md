# 🚦 Pathfinding Visualizer

A high-performance pathfinding visualizer demonstrating **A*** and **Dijkstra's** algorithms with live traffic simulation.

## ✨ Features

- **A* Algorithm** - Manhattan distance heuristic for optimal paths
- **Dijkstra's Algorithm** - Unweighted search comparison
- **Live Traffic Mode** - Cells cost 10x more (dynamic rerouting)
- **Dynamic Obstacles** - Add/remove walls while algorithm runs
- **Real-time Stats** - Nodes explored, time, path length
- **Visual Sets** - Open (blue), Closed (dark blue), Path (gold)
- **10,000+ nodes/sec** - Optimized performance

## 🚀 Live Demo

**[Click here to try it live](https://aashimaa11.github.io/pathfinding-visualizer/)**

## 🛠️ Tech Stack

- HTML5
- CSS3 (Dark theme, Flexbox, Animations)
- Vanilla JavaScript (ES6+)
- Canvas API

## 🎮 How to Use

1. **Click** cells → Add/remove walls (gray)
2. **Shift+Click** → Set start point (green)
3. **Ctrl+Click** → Set end point (red)
4. **Click "Run A*"** → Find shortest path
5. **Click "Toggle Traffic"** → Enable traffic mode
6. **Click "Random Walls"** → Generate obstacles

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Run A* |
| `R` | Reset grid |
| `C` | Clear path |
| `T` | Toggle traffic |

## 📊 Performance

- **Nodes/sec**: 10,000+
- **Grid**: 30×40 (1,200 cells)
- **FPS**: 60
- **Memory**: ~10 MB

## 📈 Interview Topics

- **A* Algorithm** - Graph traversal with heuristic guidance
- **Priority Queue** - Min-heap for efficient node selection
- **Hash Maps** - O(1) lookups for g-scores and f-scores
- **Manhattan Distance** - Admissible and consistent heuristic
- **Dynamic Systems** - Real-time obstacle handling

## 🔧 Future Improvements

- [ ] Bidirectional A* for 2x speedup
- [ ] Maze generator (DFS/Kruskal)
- [ ] Path smoothing
- [ ] Speed control slider




