# Rubik's Cube Solver with CNN + Reinforcement Learning

This project combines computer vision and reinforcement learning to solve a 2x2 Rubik's Cube.

## 📦 Structure

- `cnn/`: CNN training, visualization, and result.
- `rl/`: Custom gym environment and PPO-based RL training.
- `dataset/`: Raw training data.
- `cube_images/`: Pre-generated cube state visuals.
- `notebooks/`: Full end-to-end pipeline in Jupyter notebook.

## ✅ Highlights

- Custom 2x2 Rubik’s Cube gym environment built from scratch.
- Trained CNN classifier to identify cube states visually.
- Used PPO with Stable-Baselines3 to learn solving strategies.
- Achieved high validation accuracy and successful cube solves.

## 🚀 Getting Started

```bash
pip install -r requirements.txt
python rl/train_rl.py
python cnn/cnn_training&val.py
