[简体中文](./README.md) | **English** | [← Back to Repository Home](../README.en.md)

# ASC170 All-Sky Imager — Mechanical Interface Specification

> **Manufacturer**: Anhui Yunnengtian Intelligent Technology Co., Ltd.  
> **Website**: [https://www.yunnengtian.com](https://www.yunnengtian.com)  
> **Drawing Revision**: Rev B, 2026-12-22 (dimensions taken from the 3D model; units: `mm`)

---

## 1. Visual Overview (3D & 2D)

### 3D Multi-View Overview
![ASC170 3D Overview](./preview/ASC170_3D_Overview.png)

> 💡 **Interactive 3D Preview**: Click [`3d/ASC170_Mechanical_Interface.stl`](./3d/ASC170_Mechanical_Interface.stl) on GitHub to orbit and zoom the 3D model directly in your browser.

### 2D Mechanical Interface Drawing
![ASC170 2D Mechanical Interface Drawing](./preview/ASC170_Mechanical_Interface_2D.png)

---

## 2. Deliverable Files

| Category | File | Format | Description |
| :--- | :--- | :---: | :--- |
| **3D Solid Model** | [`3d/ASC170_Mechanical_Interface.step`](./3d/ASC170_Mechanical_Interface.step) | STEP AP214 (`mm`) | Solid outline model for bracket design and clearance checks; no internal structure |
| **3D Preview Mesh** | [`3d/ASC170_Mechanical_Interface.stl`](./3d/ASC170_Mechanical_Interface.stl) | Binary STL (`mm`) | Lightweight Z-up mesh for interactive GitHub 3D viewing |
| **2D CAD Drawing** | [`2d/ASC170_Mechanical_Interface.dxf`](./2d/ASC170_Mechanical_Interface.dxf) | DXF R2010 (`mm`, 1:1) | Top / Front / Right / Bottom orthographic views with key dimensions (AutoCAD compatible) |
| **2D Printable Sheet** | [`2d/ASC170_Mechanical_Interface.pdf`](./2d/ASC170_Mechanical_Interface.pdf) | PDF (A4 Landscape) | Engineering drawing sheet with title block and notes for printing & fabrication review |
| **2D Vector Drawing** | [`2d/ASC170_Mechanical_Interface.svg`](./2d/ASC170_Mechanical_Interface.svg) | SVG | Lossless scalable 2D drawing for browser viewing |

---

## 3. Key Mechanical Specifications

| Parameter | Value | Notes |
| :--- | :--- | :--- |
| **Overall Dimensions (L × W × Total H)** | `67.0 × 57.0 × 43.7 mm` | Includes top fisheye lens dome protrusion (general tol. `±0.2 mm`) |
| **Base to Top Cover Surface** | `33.0 mm` | Lens extends `10.7 mm` above the top cover surface |
| **Bottom Mounting Pitch (L × W)** | **`61.0 × 51.0 mm`** | Symmetric across four corners; pattern center coincides with optical axis |
| **Mounting Holes** | **4× M3 threaded** | Depth `10.1 mm`; corner boss `Ø6.0 mm` |
| **Optical Window / Lens Axis** | Housing geometric center `(0, 0)` | Outer bezel `Ø20.0 mm`, clear aperture `Ø14.05 mm`, `180°` hemispherical FOV |
| **Side Waterproof Cable Grommet** | ID `Ø5.0 mm` / OD `Ø9.4 mm` | Axis `5.72 mm` above bottom face, `17.70 mm` offset from optical center (`10.82 mm` from side edge) |
| **Top RF Antenna Windows (Non-Metallic)** | GNSS: `11.8 × 11.8 mm`<br>Wi-Fi: `16.8 × 7.8 mm` | Located on top housing; **do not obstruct with metal brackets or shields** |
| **Weight** | `~400 g` | — |
| **Ingress Protection / Operating Temp** | `IP66` / `-50°C to +70°C` | Designed for continuous outdoor deployment |
| **Electrical Interface Reference** | `DC 12V` (or `DC 5V`); Ethernet + RS485 | See Field Deployment Manual for pinout and wiring details |

---

## 4. About the 3D Model

- `ASC170_Mechanical_Interface.step` is a single solid part, `ASC170_Envelope`. It shows the outline only, with no internal structure.
- The mounting holes are modelled without threads. Follow the M3 thread size on the 2D drawing.

---

## 5. Integration & Mounting Guidelines

1. **Unobstructed 180° Field of View**: Mount the ASC170 horizontally and keep the hemisphere above the lens apex free of masts, lightning rods, sunshades, or adjacent sensors.
2. **Keep RF Windows Clear of Metal**: The top housing integrates non-metallic GNSS and Wi-Fi antenna windows. Avoid placing metallic brackets or enclosures directly above these windows.
3. **Bottom Thermal Clearance**: The bottom housing features 7 mm CNC cooling fins. Use standoffs, spacers, or a ventilated mounting plate to maintain airflow underneath.
4. **Cable Bend Radius**: The cable grommet axis sits `5.72 mm` above the bottom mounting plane. Allow at least `25–30 mm` of lateral clearance on the cable-exit side for cable routing and waterproof glands.
