<p align="center">
  <img src="images/pychrono_sim_compressed.png" alt="UAV Sim PyChrono Logo" height="120"/>
</p>

<h1 align="center">
  <img src="https://img.shields.io/github/stars/andrealaffly/UAV_Sim_PyChrono?style=social" alt="GitHub Stars"/>
  <img src="https://img.shields.io/github/forks/andrealaffly/UAV_Sim_PyChrono?style=social" alt="GitHub Forks"/>
  <img src="https://img.shields.io/github/repo-size/andrealaffly/UAV_Sim_PyChrono" alt="Repo Size"/>
</h1>

---

<p align="center">
  <b>Welcome to the wiki of <a href="https://github.com/andrealaffly/UAV_Sim_PyChrono">UAV_Sim_PyChrono</a></b><br>
  <em>A PyChrono-Based High-Fidelity Simulator for UAVs</em>
</p>

---

# 🚁 Motivation

The scope of this simulator is to **bridge the gap between control theory and its application to UAV control systems**.

Multi-rotor UAVs, due to their relative simplicity and the simplicity of popular controllers for UAVs such as PID (proportional-integral-derivative), have been the focus for direct coding, testing, and tuning of control systems. However, as UAVs take on **more complex missions**—from last-mile delivery, exerting contact forces on surfaces, to transporting shared loads—the need for advanced control systems and rigorous testing grows.

Testing directly on hardware can be risky and inefficient. This simulator leverages the **high-fidelity physics engine [PyChrono](https://github.com/projectchrono)** to enable realistic simulation of UAV dynamics and control.

> ✨ **Real-world success:** We tuned a PID controller using this simulator and successfully transferred gains to a real UAV, achieving a stable first takeoff! Minimal additional tuning was required—a testament to the simulator's fidelity. This achievement enthused us and motivated us to invest in this long-term project.

---

# 🧑‍🔬 About the Project

The principal investigator of ACSL (Advanced Control Systems Lab) at Virginia Tech, Dr. L'Afflitto, champions the open sharing of research outcomes. Sometimes, peer-reviewed papers just aren't enough! This project is a step toward greater transparency and collaboration.

---

# ⭐🧩 Key features

> Balls that are free to roll in a case can be used as payloads. Payload dropping feature enabled

> Payloads connected to the UAV by flexible ropes can be included. Chrono's finite-element analysis tools guarantee high-quality simulations

> A growing array of control systems, which includes

* Proportional-integral-derivative control
* Robust model reference adaptive control
* Robust two-layer model reference adaptive control (https://lafflitto.com/Documents/LAfflitto_MRAC_Prescribed_Performance.pdf)
* Robust funnel model reference adaptive control with variable constraints (https://lafflitto.com/Documents/LAfflitto_2026_AIAA_SciTech_Paper.pdf)
* Robust model reference adaptive control for hybrid plant models (https://lafflitto.com/Documents/LAfflitto_MRAC_nonlinear_time_varying_hybrid.pdf)
* Robust two-layer model reference adaptive control for hybrid plant models (https://lafflitto.com/Documents/LAfflitto_Two_Layer_Hybrid_MRAC.pdf)

---

# 🤝 Get Involved

We hope the **aerospace community** and the **controls community** may find this project useful. Please:

- Upload new control systems
- Add features
- Share constructive feedback

Your contributions and insights are invaluable! Explore this wiki and the preloaded examples to get started.

---

<p align="center">
  <img src="images/ACSL_Logo_2.png" alt="Virginia Tech ACSL Logo" height="60"/>
</p>

<p align="center">
  <b>Enjoy exploring UAV_Sim_PyChrono!</b> <br>
  <em>Let's elevate UAV research together.</em>
</p>