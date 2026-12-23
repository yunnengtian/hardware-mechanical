**简体中文** | [English](./README.en.md)

# 云能天硬件设备 — 2D/3D 机械接口图纸库

本仓库由 **安徽云能天智能科技有限责任公司** 维护，提供公司全线硬件设备的客户对外版 **2D 机械接口工程图** 与 **3D 外形结构模型**，供系统集成商、科研院所及工程客户用于支架设计、结构干涉校核与现场安装对接。

---

## 产品目录

| 型号 | 产品名称 | 状态 | 外形尺寸（长×宽×高） | 安装孔距 | 详细文档 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **ASC170** | ASC170 型全天空成像仪 | ✅ 已发布 | `67.0 × 57.0 × 43.7 mm` | `61.0 × 51.0 mm`（4×M3 螺纹孔） | [查看 ASC170 机械接口](./ASC170/README.md) |
| **ASC200** | ASC200 型全天空成像仪 | 🚧 整理中 | — | — | 待发布 |

---

## 仓库结构

```text
hardware-mechanical/
├── README.md                                      # 仓库总览（简体中文）
├── README.en.md                                   # Repository Overview (English)
├── LICENSE                                        # 机械图纸参考使用许可
├── .gitignore
└── ASC170/
    ├── README.md                                  # ASC170 机械接口说明（简体中文）
    ├── README.en.md                               # ASC170 Mechanical Interface (English)
    ├── 3d/
    │   ├── ASC170_Mechanical_Interface.step       # 3D 实心外形模型（STEP AP214, mm）
    │   └── ASC170_Mechanical_Interface.stl        # 3D 网格预览（STL, mm，支持 GitHub 在线预览）
    ├── 2d/
    │   ├── ASC170_Mechanical_Interface.dxf        # AutoCAD 2D 工程图（DXF R2010, mm, 1:1）
    │   ├── ASC170_Mechanical_Interface.pdf        # A4 横版工程图纸 PDF（便于打印与审图）
    │   └── ASC170_Mechanical_Interface.svg        # 矢量 2D 工程图（浏览器无损缩放）
    └── preview/
        ├── ASC170_3D_Overview.png                 # 3D 四视角渲染预览图
        └── ASC170_Mechanical_Interface_2D.png     # 2D 机械接口尺寸标注预览图
```

---

## 使用说明

- **统一单位**：仓库内所有 3D（`.step` / `.stl`）与 2D（`.dxf` / `.pdf` / `.svg`）图纸单位均为 **毫米（mm）**。
- **CAD 软件兼容**：`.step` 文件采用纯 ASCII 命名规范（STEP AP214），可直接导入 SolidWorks、Creo、NX、AutoCAD、Fusion 360、Inventor、CATIA 与 FreeCAD，无中文乱码。
- **在线 3D 预览**：在 GitHub 上直接点击各产品 `3d/` 目录下的 `.stl` 文件，即可在浏览器内旋转、缩放查看三维外观。
- **技术支持**：
  - 官方网站：[https://www.yunnengtian.com](https://www.yunnengtian.com)
  - 如需定制安装支架或非标机械接口，请联系安徽云能天技术支持团队。
