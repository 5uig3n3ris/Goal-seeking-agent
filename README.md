# 🤖 Goal-Seeking AI Agent

[![GitHub issues](https://img.shields.io/github/issues/5uig3n3ris /Goal-seeking-agent)](https://github.com/5uig3n3ris /Goal-seeking-agent/issues)[![GitHub stars](https://img.shields.io/github/stars/5uig3n3ris /Goal-seeking-agent?style=social)](https://github.com/5uig3n3ris /Goal-seeking-agent/stargazers)[![GitHub forks](https://img.shields.io/github/forks/5uig3n3ris /Goal-seeking-agent?style=social)](https://github.com/5uig3n3ris /Goal-seeking-agent/network/members)



![Project Banner](assets/banner.png)

An interactive pathfinding project where an AI agent
navigates a 2D grid, avoids obstacles, and discovers
the shortest valid route to its destination.

## 🎮 Try It Live

Experience the interactive application:

**[Launch Goal-Seeking AI Agent](https://goal-seeking-agent-eedb2l86myjsrzkh4bh2qu.streamlit.app/)**

## 📸 Demo

![Application Demo](#)

## ✨ Features

- Interactive 8×8 grid environment
- Custom obstacle placement
- BFS shortest-path search
- Step-by-step agent movement
- Unreachable-goal detection
- Path length measurement
- Exploration counter

## 🧠 How It Works

The project uses Breadth-First Search (BFS)
to discover the shortest valid route.

The agent explores neighboring cells, avoids
obstacles, and reconstructs a path to the goal.

### Performance Metrics

- **Path Length:** Number of movements needed
  to reach the destination.
- **Cells Explored:** Number of cells dequeued
  and examined during BFS.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| BFS | Pathfinding algorithm |
| Git & GitHub | Version control |

## 💻 Run Locally

Clone the repository:

```bash
git clone YOUR_GITHUB_REPO_URL
```

Enter the project directory:

```bash
cd goal-seeking-agent
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch the application:

```bash
streamlit run app.py
```

## 📁 Project Structure

```text
goal-seeking-agent/
├── assets/
│   ├── banner.png
│   └── demo.gif
├── agent.py
├── grid.py
├── main.py
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Future Improvements

- [ ] Implement A* pathfinding
- [ ] Compare BFS and A* performance
- [ ] Introduce weighted environments
- [ ] Implement Q-learning
- [ ] Add performance visualizations

## 👨‍💻 Author

**Suigeneris**

[GitHub Profile](http://github.com/5uig3n3ris)

---

Built with curiosity and a desire to understand
intelligent systems.


