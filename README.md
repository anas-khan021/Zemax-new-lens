# Basic Lens Setup in Zemax OpticStudio

## Overview

This project presents the design and analysis of a simple optical imaging system created in **Zemax OpticStudio (Sequential Mode)**.

The system was developed to explore the fundamentals of optical system design, including image formation, ray propagation, and optical performance evaluation using standard Zemax analysis tools.

The optical setup consists of an object surface, an aperture stop, refractive lens elements using different optical glasses, and an image plane.

---

## Optical System Configuration

The lens system was designed using the following parameters:

| Surface | Description | Radius (mm) | Thickness (mm) | Material |
|----------|-------------|-------------|---------------|----------|
| OBJECT | Object at infinity | Infinity | Infinity | Air |
| STOP | First refractive surface | 41.758 | 3.000 | N-BK7 |
| Surface 2 | Second refractive surface | Infinity | 3.000 | N-SF1 |
| Surface 3 | Final refractive surface | 125.4 | 137.863 | Air |
| IMAGE | Image plane | Infinity | – | Air |

---

## Objectives

The purpose of this project was to:

- Learn optical system creation in Zemax OpticStudio
- Understand sequential ray tracing
- Study image formation through refractive optics
- Evaluate optical quality using Zemax analysis tools
- Gain practical experience in lens parameter definition

---

## Methodology

The optical system was constructed in the **Lens Data Editor (LDE)** by defining:

- Surface radii
- Lens thicknesses
- Optical materials
- Aperture dimensions

Performance evaluation was carried out through:

- Spot Diagram analysis
- Ray tracing
- Modulation Transfer Function (MTF)

---

## Results

### Lens Configuration

![Lens Configuration](description.png)

---

### Ray Diagram

![Ray Diagram](ray_diagram.png)

---

### Spot Diagram

![Spot Diagram](spot_diagram.png)

---

### Spot Angle Analysis

![Spot Angle Analysis](spot_angles.png)

---

### Modulation Transfer Function (MTF)

![MTF](mtf.png)

---

## Files Included

```text
LENS_khan_ex1.zmx      → Zemax project file
LENS_khan_ex1.ZDA      → Zemax analysis data
description.png        → Optical system configuration
ray_diagram.png        → Ray tracing result
spot_diagram.png       → Spot diagram
spot_angles.png        → Spot angle analysis
mtf.png                → MTF analysis
```

---

## Future Improvements

- Introduce lens optimization
- Compare different optical glass materials
- Perform aberration analysis
- Extend to multi element optical systems

---

## Software Used

- Zemax OpticStudio
- GitHub

---

## Khan

**Mohammad Anas Khan**  
Master in Photonic Engineering  
Université Jean Monnet Saint Étienne
