# E-Puck Smart Ball-Pushing Robot

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Platform](https://img.shields.io/badge/platform-Webots-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-green)

## 📋 Project Overview

This project implements an intelligent E-Puck robot in Webots that pushes a ball up an inclined platform filled with dynamic obstacles. The robot uses multi-sensor fusion, adaptive control algorithms, and Q-learning reinforcement learning to accomplish its task.

**Key Features:**
- Multi-sensor integration (camera, proximity, ground, accelerometer, gyroscope)
- Real-time trajectory prediction and ball tracking
- Obstacle detection and avoidance
- Reinforcement learning (Q-learning) for strategy optimization
- Interactive feedback system (LEDs, speaker, scoring)
- Adaptive difficulty based on performance

## 🎯 Objective

Program the E-Puck robot to:
1. Detect and align with the ball
2. Push the ball up an inclined ramp
3. Navigate around dynamic obstacles
4. Maintain balance and prevent ball rollback
5. Learn and improve performance over multiple runs

**Scoring System:**
- ✅ +1 point for successfully pushing ball to goal
- ❌ -1 point for ball falling off or collision failure

## 🏗️ Project Structure

```
epuck-ball-pushing-robot/
├── controllers/
│   └── ball_pusher/
│       ├── ball_pusher.py          # Main controller
│       └── modules/
│           ├── vision.py            # Camera processing
│           ├── navigation.py        # Path planning
│           ├── control.py           # Motor control
│           └── learning.py          # Q-learning agent
├── worlds/
│   └── inclined_platform.wbt       # Webots world file
├── docs/
│   ├── proposal.pdf
│   ├── architecture_diagram.png
│   └── workflow_diagram.png
├── results/
│   └── performance_logs/
├── README.md
└── .gitignore
```

## 🔧 Installation

### Prerequisites
- **Webots R2023a** or later ([Download](https://cyberbotics.com/))
- **Python 3.8+**
- Required Python packages:
  ```bash
  pip install numpy opencv-python matplotlib
  ```

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Deepak-dv/epuck-ball-pushing-robot.git
   cd epuck-ball-pushing-robot
   ```

2. Open Webots and load the world file:
   ```
   File → Open World → worlds/inclined_platform.wbt
   ```

3. Run the simulation:
   - Click the ▶️ play button in Webots
   - The E-Puck will initialize and start the ball-pushing task

## 🚀 Usage

### Running the Simulation

```bash
# Start Webots with the world file
webots worlds/inclined_platform.wbt
```

### Configuration

Edit `controllers/ball_pusher/config.py` to modify:
- Learning rate and Q-learning parameters
- Sensor thresholds
- Motor speed limits
- Scoring rules

## 🧠 Technical Implementation

### System Architecture

1. **Sensor Integration Module**
   - Fuses data from all sensors
   - Constructs real-time state vector

2. **Vision Module**
   - Ball detection and tracking
   - Obstacle recognition
   - Goal area identification

3. **Trajectory Prediction Module**
   - Predicts ball movement
   - Calculates risk zones

4. **Control Module**
   - PID-based motor control
   - Adaptive torque adjustment
   - Ramp stabilization

5. **Decision Logic & Learning**
   - Q-learning agent
   - Obstacle navigation
   - Strategy optimization

6. **Feedback System**
   - LED status indicators
   - Audio feedback
   - Performance scoring

### Sensors Used

| Sensor | Purpose |
|--------|--------|
| Camera | Ball detection, obstacle recognition |
| Proximity (ps0-ps7) | Obstacle detection, distance measurement |
| Ground (gs0-gs2) | Edge detection, surface sensing |
| Light (ls0-ls7) | Goal area recognition |
| Accelerometer | Slope angle measurement |
| Gyroscope | Stability and orientation |
| Position sensors | Distance tracking |
| Motors | Movement and ball pushing |
| LEDs (led0-led9) | Status feedback |
| Speaker | Audio alerts |

## 📊 Results

*(Coming soon - will include performance metrics, learning curves, and demo videos)*

## 🎓 Academic Context

This project was developed as part of the **Advanced Robotics and Artificial Intelligence** module at Sheffield Hallam University.

**Learning Outcomes:**
- Multi-sensor fusion and integration
- Reinforcement learning in robotics
- Adaptive control systems
- Real-time decision making

## 📚 References

1. Cyberbotics Ltd. (2023). Webots User Guide. [Link](https://cyberbotics.com/doc/guide/index)
2. Mondada, F., et al. (2009). The e-puck, a Robot Designed for Education in Engineering.
3. Katona, K., et al. (2024). Obstacle Avoidance and Path Planning Methods for Autonomous Navigation.

## 📄 License

This project is for educational purposes.

## 👤 Author

**Deepak**
- GitHub: [@Deepak-dv](https://github.com/Deepak-dv)
- University: Sheffield Hallam University

## 🤝 Contributing

This is an academic project. Feedback and suggestions are welcome!

## 📝 AI Transparency Statement

Generative AI was used for project planning and structural guidance only (AI for Shaping). All implementation, coding, and critical analysis are original work.

---

⭐ Star this repository if you find it helpful!
