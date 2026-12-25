# VectorPDF Geo Extraction

<p align="center">
  <strong>Extracting geometric information from vector-based CAD floor plan PDFs using Python.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/PDF-Vector%20Analysis-red" />
  <img src="https://img.shields.io/badge/Visualization-Matplotlib-orange" />
  <img src="https://img.shields.io/badge/Library-PyMuPDF-green" />
</p>

---

## Overview

**VectorPDF Geo Extraction** is a Python-based project focused on extracting geometric information from vector-based architectural CAD PDF drawings.

The project analyzes PDF drawing paths to identify wall segments, classify their orientations, detect potential double-line walls, and generate visual representations of the extracted geometry.

The goal is to convert CAD floor plan drawings into structured geometric information that can eventually support automated architectural analysis and spatial data extraction.

## Features

- **Wall Detection:** Identifies wall-like line segments from vector PDF drawings.
- **Orientation Classification:** Categorizes detected walls into:
  - Horizontal walls
  - Vertical walls
  - Diagonal walls
- **Double-Line Detection:** Identifies potential walls represented by two parallel lines.
- **Wall Counting:** Calculates wall counts for individual PDF pages.
- **Visual Representation:** Generates annotated floor plan visualizations using Matplotlib.
- **Page-wise Processing:** Processes PDF documents page by page.
- **Geometric Analysis:** Uses vector coordinates and line measurements rather than relying entirely on raster image processing.

## How It Works

The current wall extraction workflow follows these steps:

1. **PDF Loading:** Opens the CAD PDF using PyMuPDF.
2. **Vector Extraction:** Retrieves drawing paths and geometric line elements from each page.
3. **Line Filtering:** Filters line segments based on a minimum length threshold.
4. **Orientation Detection:** Determines whether each segment is horizontal, vertical, or diagonal.
5. **Wall Pairing:** Searches for nearby parallel segments to identify potential double-line walls.
6. **Wall Classification:** Groups detected walls based on their orientation.
7. **Visualization:** Draws the extracted walls over the original vector geometry.
8. **Results:** Prints page-wise wall counts and saves annotated PNG images.

## Visualization

The project generates annotated visualizations to make detected wall segments easier to inspect.

### Wall Detection Output

The detected walls are represented using different colors:

| Color | Classification |
|---|---|
| Red | Horizontal walls |
| Blue | Vertical walls |
| Orange | Diagonal walls |
| Grey | Original drawing geometry |

Each detected wall is assigned a numerical label to make identification easier.

![Wall Detection Visualization](vector%20pdf%20simple%20floor%20plan_walls_page1.png)

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyMuPDF | PDF parsing and vector geometry extraction |
| Matplotlib | Geometric visualization and plotting |
| Math | Distance, angle, and geometric calculations |

## Project Structure

```text
VectorPDF-Geo-extraction/
│
├── pymu.py
│   └── Wall detection, classification and counting
│
├── somehow this give good image.py
│   └── Experimental wall visualization script
│
├── vector pdf simple floor plan.pdf
│   └── Sample CAD floor plan
│
├── vector pdf simple floor plan_walls_page1.png
│   └── Generated wall detection visualization
│
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ru5hikesh/VectorPDF-Geo-extraction.git
```

### 2. Navigate to the Project Directory

```bash
cd VectorPDF-Geo-extraction
```

### 3. Install Dependencies

```bash
pip install pymupdf matplotlib
```

## Usage

Run the wall detection script by providing the path to a vector-based CAD PDF.

```bash
python pymu.py "vector pdf simple floor plan.pdf"
```

You can also provide another PDF:

```bash
python pymu.py "path/to/your/floor-plan.pdf"
```

### Output

After execution, the program:

- Displays the detected wall geometry.
- Prints horizontal, vertical, diagonal, and total wall counts for each page.
- Generates an annotated PNG visualization for each processed page.

Generated images follow this naming convention:

```text
your-floor-plan_walls_page1.png
your-floor-plan_walls_page2.png
```

## Current Implementation

The current implementation primarily focuses on geometric wall extraction.

| Component | Status |
|---|---|
| Vector PDF parsing | Implemented |
| Line segment extraction | Implemented |
| Horizontal wall detection | Implemented |
| Vertical wall detection | Implemented |
| Diagonal wall detection | Implemented |
| Double-line wall pairing | Implemented |
| Wall counting | Implemented |
| Wall visualization | Implemented |
| Door extraction | Planned |
| Room name extraction | Planned |
| Room area calculation | Planned |
| Structured geometric data export | Planned |

## Limitations

- The current detection approach is heuristic-based and uses configurable geometric thresholds.
- It is designed primarily for vector-based CAD PDFs, not scanned floor plan images.
- Complex drawings, overlapping geometry, and unusual wall representations may affect detection accuracy.
- Double-line pairing is based on proximity and orientation, so it may require tuning for different drawing scales.
- Wall detection does not yet represent a complete architectural interpretation of the floor plan.

## Future Scope

The project aims to evolve into a more comprehensive architectural PDF geometry extraction system.

Potential improvements include:

- **Door Detection:** Identifying doors and their locations from CAD geometry.
- **Room Identification:** Extracting room names and associated labels.
- **Room Area Calculation:** Determining room boundaries and calculating enclosed areas.
- **Geometric Data Export:** Exporting extracted information into structured formats such as JSON or CSV.
- **Spatial Representation:** Converting extracted floor plan geometry into structured spatial data.
- **Improved Detection:** Enhancing geometric classification and handling complex architectural drawings.

## Contributing

Contributions, suggestions, and improvements are welcome.

If you find a bug or have an idea for improving the extraction process:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## Author

**Rushikesh**

GitHub: [@ru5hikesh](https://github.com/ru5hikesh)

## License

This project is licensed under the [GNU Affero General Public License v3.0 or later](LICENSE.md).

---

---

<p align="center">
  <strong>Turning architectural PDF drawings into structured geometric data.</strong>
</p>
