# 📐 Mohr’s Circle Diagram for 2D Stress Analysis

This project demonstrates the construction and visualization of **Mohr’s Circle for a 2D stress state** using MATLAB. Mohr’s Circle is a graphical method used in mechanics of materials to analyze normal and shear stresses acting on a plane.



## 📌 Project Overview

The script:
- Takes **normal stresses** in the x and y directions and **shear stress** as input
- Computes the **center** and **radius** of Mohr’s Circle
- Plots the Mohr’s Circle with proper scaling, grid, and axes
- Highlights key theoretical cases for better understanding


## 🧮 Input Parameters

The program requires three inputs from the user:

- **σx** → Normal stress in the x-direction  
- **σy** → Normal stress in the y-direction  
- **τxy** → Shear stress on the x–y plane  

These values define the 2D stress state.



## ⚙️ Mathematical Formulation

- **Center of the circle (C):**

\[
C = \frac{\sigma_x + \sigma_y}{2}
\]

- **Radius of the circle (R):**

\[
R = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}
\]

📍 The center of Mohr’s Circle always lies on the **σ-axis (x-axis)** at \((C, 0)\).



## 📊 Features

- Clears previous workspace and command window
- Interactive user input
- Accurate Mohr’s Circle construction
- Equal axis scaling for correct geometry
- Grid and reference axes included
- Center of the circle highlighted



## 🧪 Special Stress Cases

1. **σx = σy, τxy = 0**  
   - Mohr’s Circle reduces to a **single point on the σ-axis**

2. **σx = −σy, τxy ≠ 0**  
   - Circle center is at the **origin** with a finite radius

3. **σx = σy = τxy = 0**  
   - Mohr’s Circle collapses to the **origin**

4. **General Case**  
   - Center lies on the σ-axis with a finite radius



## 🛠️ Requirements

- MATLAB (any recent version)



## 🚀 How to Run

1. Open MATLAB
2. Clone or download this repository
3. Run the script
4. Enter stress values when prompted
5. View the Mohr’s Circle plot


## ✍️ Author

Self project for visualizing **2D stress transformation using Mohr’s Circle**.
