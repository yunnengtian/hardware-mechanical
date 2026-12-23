[简体中文](./README.md) | **English**

# Yunnengtian Hardware — 2D/3D Mechanical Interface Drawings & CAD Models

Maintained by **Anhui Yunnengtian Intelligent Technology Co., Ltd.**, this repository provides customer-facing **2D mechanical interface drawings** and **3D outer-envelope CAD models** across Yunnengtian hardware products, designed for mounting bracket engineering, clearance checks, and field integration.

---

## Product Index

| Model | Product Name | Status | Overall Dimensions (L×W×H) | Mounting Pitch | Documentation |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ASC170** | ASC170 All-Sky Imager | ✅ Released | `67.0 × 57.0 × 43.7 mm` | `61.0 × 51.0 mm` (4×M3 threaded) | [ASC170 Mechanical Interface](./ASC170/README.en.md) |
| **ASC200** | ASC200 All-Sky Imager | 🚧 Coming Soon | — | — | Upcoming |

---

## Repository Structure

```text
hardware-mechanical/
├── README.md                                      # Repository Overview (Simplified Chinese)
├── README.en.md                                   # Repository Overview (English)
├── LICENSE                                        # Mechanical Reference License
├── .gitignore
└── ASC170/
    ├── README.md                                  # ASC170 Mechanical Interface (Simplified Chinese)
    ├── README.en.md                               # ASC170 Mechanical Interface (English)
    ├── 3d/
    │   ├── ASC170_Mechanical_Interface.step       # 3D Solid Outline Model (STEP AP214, mm)
    │   └── ASC170_Mechanical_Interface.stl        # 3D Preview Mesh (STL, mm, interactive on GitHub)
    ├── 2d/
    │   ├── ASC170_Mechanical_Interface.dxf        # AutoCAD 2D Drawing (DXF R2010, mm, 1:1)
    │   ├── ASC170_Mechanical_Interface.pdf        # Printable A4 Landscape Engineering Drawing (PDF)
    │   └── ASC170_Mechanical_Interface.svg        # Scalable Vector 2D Drawing (SVG)
    └── preview/
        ├── ASC170_3D_Overview.png                 # 4-View 3D Shaded Overview Render
        └── ASC170_Mechanical_Interface_2D.png     # High-Res 2D Dimensioned Interface Preview
```

---

## Usage Notes

- **Units**: All 3D (`.step` / `.stl`) and 2D (`.dxf` / `.pdf` / `.svg`) files use **millimeters (mm)**.
- **CAD Compatibility**: `.step` assemblies follow pure ASCII naming (STEP AP214) and import cleanly into SolidWorks, Creo, NX, AutoCAD, Fusion 360, Inventor, CATIA, and FreeCAD without encoding issues.
- **Browser 3D Preview**: Click any `.stl` file under `<Product>/3d/` directly on GitHub to orbit and inspect the 3D envelope in your browser.
- **Technical Support**:
  - Website: [https://www.yunnengtian.com](https://www.yunnengtian.com)
  - For custom mounting brackets or non-standard mechanical interfaces, please contact Yunnengtian technical support.
