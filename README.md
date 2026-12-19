# TheraPlan: Radiotherapy Department Design and Planning

Architectural layout for a radiotherapy and diagnostic imaging department, drawn in AutoCAD, with room zoning and standards-based design considerations.

![design](AutoCAD_Layout.png)

## Overview

TheraPlan is a design project for a modern radiotherapy department. It covers the spatial layout of the department, room-specific requirements, medical equipment placement, safety infrastructure, IT systems and cost planning, with reference to IAEA, NCRP and IEC guidance. The layout places clinical, imaging, teletherapy and support areas so that patient flow, radiation safety and accessibility are considered together.

## Key features

- Standards-based design referencing IAEA Safety Reports, NCRP 151, IEC 60601-x series and ISO standards
- Functional zoning: reception, clinical consultation, imaging and planning, teletherapy, brachytherapy
- Radiation safety through shielding and room isolation
- Infrastructure planning: UPS, HVAC, quench systems, structural loading and EMI mitigation
- Health Information System (HIS) and Oncology Information System (OIS) integration with HL7 and DICOM support
- HIS user-interface mockup for clinical and administrative workflows
- Room and device sizing with cost estimates per modality

## Tech stack and standards

- AutoCAD (floor plan)
- IAEA Safety Reports No. 47 / SSR-47
- NCRP 151 (Shielding for Medical Use of X-Rays and Gamma Rays)
- IEC 60601-1 and 60601-2-x series (electrical safety and modality-specific requirements)
- DICOM and HL7
- ISO 13485 and ISO 9001

## Repository structure

```
.
├── AutoCAD_Layout.pdf   # Floor plan (vector)
├── AutoCAD_Layout.png   # Floor plan (image used in this README)
├── LICENSE
└── README.md
```

The floor plan shows the following areas: reception, IT room, two ultrasound rooms, mammography, X-ray, MRI, CT, PET-CT, LINAC (linear accelerator) bunker, operator rooms, doctor offices, WC and dressing rooms, storage, dirty and cleaning utility rooms, staff lockers, and a central corridor. Dimensions on the drawing are in metres.

## Installation

No installation is needed for the repository itself. Open `AutoCAD_Layout.pdf` in any PDF viewer.

## Usage

Clone the repository and open the layout:

```bash
git clone https://github.com/Ziyad-HF/TheraPlan.git
cd TheraPlan
# open AutoCAD_Layout.pdf with your PDF viewer
```

## Credits

Ziyad ElFayoumy (Ziyad-HF)

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Contact

LinkedIn: https://www.linkedin.com/in/ziyad-el-fayoumy
