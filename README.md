# Hi, I'm Chris Suzuki 👋

**Robotics Engineer** | MS Mechanical Engineering, Carnegie Mellon (CERLAB) | Pitt, PA
I build autonomous robots with ROS and C++: UAV exploration and planning at CMU, custom factory and construction robots at YKK AP.

[**Robotics portfolio**](https://chrisuzuki62.github.io/) · Project videos, engineering notes and résumé

📫 chrisuzuki62@gmail.com · [LinkedIn](https://www.linkedin.com/in/chrisuzuki62/)
🗣️ English, Japanese (fluent)

---

## What I work on

- **Planning and exploration:** sampling-based and heuristic planners (RRT, RRT*, PRM) for UAVs in unknown, dynamic environments
- **Perception:** RGB-D dynamic obstacle detection and tracking, Octomap/voxel mapping
- **Systems integration:** CAD (Fusion 360) through ROS/ROS2 and C++ to simulation, PX4, and real flights/tests

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**global_planner**](https://github.com/Zhefan-Xu/global_planner) | C++/ROS library of RRT, RRT*, and a heuristic-PRM exploration planner on Octomap. Co-authored at CERLAB. Basis of the ICRA 2024 paper (18–39% shorter paths, 15–23% faster exploration than TARE in simulation). | C++, ROS, Octomap |
| [**CERLAB UAV Autonomy Framework**](https://github.com/Zhefan-Xu/CERLAB-UAV-Autonomy) | Modular framework for UAV navigation, exploration, and inspection (simulation, mapping, detection, planning, control), tested in Gazebo, PX4 simulation, and real flights. Contributor. | C++, ROS, PX4, Gazebo |
| [**YKK AP Robotic Projects**](https://github.com/chrisuzuki62/REPO) | Modular code base that can be deplyed on various platforms for autonomous navigation that have been tested on UAV, Unitree GO2, AgileX Bunker, and custom swerve drive AMR. Also developed custom hexapod to climb vertical steel surfaces. | ROS2, C++ |

> Where I'm not the repo owner, I list my contribution explicitly (see below) so it's clear what I built.

### My contributions
- **global_planner:** co-developed the HIRE (Heuristic-based Incremental Probabilistic Roadmap Exploration) planner
- **Autonomy framework:** worked on the planner, dynamic obstacle detector, and trajectory optimizer modules; helped make the system robust through extensive real flight testing
- **Real flights:** many test flights in the lab and in a real tunnel in Otaru, Hokkaido, Japan.
- **YKK AP Projects:** Developed code base for Universal Robot Platform application and design and constructed two custom robots for factory usage. 

## Publications

- Xu\*, **Suzuki**\*, Zhan, Shimada. *Heuristic-based Incremental Probabilistic Roadmap for Efficient UAV Exploration in Dynamic Environments.* ICRA 2024. [[paper]](https://arxiv.org/abs/2309.09121) [[video]](https://youtu.be/fjVJCgDemjc) [[code]](https://github.com/Zhefan-Xu/global_planner)
- Xu\*, Zhan\*, Xiu, **Suzuki**, Shimada. *Onboard Dynamic-Object Detection and Tracking for Autonomous Robot Navigation with RGB-D Camera.* RA-L 2024. [[paper]](https://arxiv.org/abs/2303.00132) [[video]](https://youtu.be/9dKX3BRnxyw)
- Xu, Chen, Zhan, Xiu, **Suzuki**, Shimada. *A Vision-Based Autonomous UAV Inspection Framework for Unknown Tunnel Construction Sites with Dynamic Obstacles.* RA-L. [[paper]](https://arxiv.org/abs/2301.08422) [[video]](https://youtu.be/MSNp-hg9RCQ)

## Tech

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![ROS](https://img.shields.io/badge/ROS%20%7C%20ROS%202-22314E?logo=ros&logoColor=white)
![PX4](https://img.shields.io/badge/PX4-0E2A4F)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8)
![Fusion 360](https://img.shields.io/badge/Fusion%20360-FF6A00)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

---

*Open to robotics engineering roles in the United States.*
