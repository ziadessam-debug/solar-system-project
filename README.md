# 🌌 3D Solar System Simulation

A 3D graphical simulation of the Solar System built using **C++**, **OpenGL**, and the **GLUT** library. The project demonstrates celestial mechanics, including planetary orbits and axial rotation, set against a fully textured 3D space background.

---

## 📌 Table of Contents
1. [Overview](#-overview)
2. [Features](#-features)
3. [Tech Stack](#-tech-stack)
4. [Visual Previews](#-visual-previews)
5. [How to Run](#-how-to-run)
6. [License](#-license)

---

## 🪐 Overview
This project is a visual simulation designed to model the movement of planets within our Solar System. It utilizes OpenGL for 3D rendering and implements a custom Skybox to create an immersive, endless space environment around the rotating planets.

---

## 🚀 Features

*   **Planetary Revolution & Rotation:** Accurate mathematical simulation of planets orbiting the Sun while simultaneously rotating on their own axes.
*   **3D Skybox Environment:** A cubic mapped background (Skybox) that surrounds the camera, rendering a realistic, continuous space texture.
*   **Texture Mapping:** 2D images wrapped onto 3D spheres to represent the surfaces of the Sun and the planets.
*   **Real-time Rendering:** Smooth graphical updates utilizing the GLUT display loop.

---

## 🛠️ Tech Stack

*   **Language:** C++
*   **Graphics API:** OpenGL
*   **Utility Toolkit:** GLUT / FreeGLUT

---

## 📸 Visual Previews

*Here is a look at the simulation in action:*

### 1. Solar System View
<p align="center">
  <img src="screenshots/system_view.png" alt="Solar System View" width="800">
</p>
<p align="center">
  <em>Figure 1: Main view showcasing the planets, their orbits, and the space skybox.</em>
</p>

### 2. Simulation Demo (GIF)
<p align="center">
  <img src="screenshots/simulation_demo.gif" alt="Simulation Demo" width="800">
</p>
<p align="center">
  <em>Figure 2: Animated demo showing the real-time rotation and revolution of the planets.</em>
</p>

---

## ⚙️ How to Run

### Prerequisites
Make sure you have a C++ compiler installed along with the **OpenGL** and **GLUT** (or FreeGLUT) libraries configured on your system.

### Compilation (Linux / MinGW)
1. Clone the repository to your local machine.
2. Open the terminal in the project directory.
3. Compile the code using the following command:
```bash
   g++ main.cpp -o SolarSystem -lGL -lGLU -lglutر