# QBioResImage

**Current release: v1.1.2**

QBioResImage (Quantification of Biomedical Research Images) is a standalone Windows application for routine quantitative analysis of biomedical images. It integrates four workflows:

- Western blot densitometry
- Confocal fluorescence quantification
- Oil Red O staining analysis
- BODIPY fluorescence analysis

The application provides visible analysis parameters, image overlays for quality control, batch-compatible tables, spreadsheet-ready outputs, and direct copying of results to Excel. The packaged Windows executable does not require Python or ImageJ.

## Main features

### Western blot densitometry

- Supports 6 to 15 lanes.
- Automatically estimates lane centers.
- Allows manual adjustment of lane regions by dragging.
- Provides adjustable ROI width, analysis-row range, and baseline percentile.
- Reports lane number, center position, ROI coordinates, and background-corrected optical-density peak area.
- Exports CSV data and annotated images.
- Supports direct copying of tab-delimited results into Excel.

### Confocal fluorescence quantification

- Supports single-frame RGB TIFF, PNG, JPEG, and BMP images.
- Provides selectable red, green, and blue channels.
- Uses Green (2/3) with a threshold of 45–255 by default.
- Reports positive pixels, Area, Mean, Min, Max, IntDen, RawIntDen, and Area Fraction.
- Supports threshold-overlay review, batch analysis, CSV export, and direct copying to Excel.

### Oil Red O staining analysis

- Reproduces the recorded RGB Stack workflow.
- Uses Green (2/3) with a threshold of 0–150 by default.
- Reports Area, Mean, Min, Max, IntDen, RawIntDen, and Area Fraction.
- Supports batch reanalysis, threshold-preview export, CSV export, and direct copying to Excel.

### BODIPY fluorescence analysis

The BODIPY module provides three selectable analysis modes.

#### Red bright puncta

- Detects red-dominant fluorescent objects.
- Uses a red-dominance threshold of 30 and a minimum object area of 5 px² by default.
- Reports object area, centroid, bounding box, mean detection score, circularity, object count, total area, and area fraction.
- Supports optional spatial calibration in µm/px.
- Generates numbered object outlines for visual verification.

#### Total green-positive area

This mode is designed for BODIPY images in which green fluorescence extends across the entire cell.

- Directly thresholds the green channel.
- Includes every pixel meeting the selected threshold.
- Does not apply object-size or circularity filtering.
- Reports positive area, area fraction, Mean, Min, Max, IntDen, and RawIntDen.
- Exports one `TOTAL` summary row for each image.
- Displays included pixels as a translucent magenta overlay.
- When no spatial calibration is supplied, IntDen and RawIntDen have the same numerical value.
- When calibration is supplied, IntDen is calculated using the calibrated area.

Definitions:

```text
Mean = average green-channel intensity of threshold-positive pixels

RawIntDen = sum of green-channel intensities of threshold-positive pixels

IntDen = Area × Mean
```

#### Dark circular objects

- Detects locally dark, approximately circular features within green-positive regions.
- Provides adjustable threshold, minimum area, maximum area, and circularity settings.
- Reports object area, centroid, bounding box, mean detection score, circularity, object count, total area, and area fraction.
- Generates cyan outlines for visual verification.
- Detected objects are defined by image morphology and should not be assigned as nuclei, vacuoles, or lipid droplets without independent biological validation.

## Download

Download the latest Windows executable from the repository's **Releases** page.

## Running the Windows application

1. Download `QBioResImage-v1.1.2-Windows-x64.exe` from the Releases page.
2. Double-click the executable to start the application.
3. Select an analysis mode.
4. Import one or more supported images.
5. Adjust the analysis parameters.
6. Review the ROI, threshold mask, or object outlines.
7. Copy the results to Excel or export them as CSV files.

Python and ImageJ are not required when using the packaged executable.

## Running from source

### Requirements

- Python 3.11 or later
- NumPy
- Pillow

Install the dependencies:

```bash
python -m pip install --upgrade numpy "Pillow>=12"
```

Run the application:

```bash
python QBioResImage.py
```

## Building the executable

Install PyInstaller:

```bash
python -m pip install --upgrade pyinstaller
```

Build the Windows executable:

```bash
python -m PyInstaller --noconfirm --clean --onefile --windowed --name QBioResImage-v1.1.2-Windows-x64 QBioResImage.py
```

The generated executable will be placed in the `dist` directory.

## Recommended analysis practice

- Use identical image-acquisition settings within each experimental comparison.
- Apply the same thresholds and analysis parameters to images being compared.
- Inspect every ROI, threshold mask, or segmentation overlay before accepting numerical results.
- Verify microscope calibration before interpreting measurements in µm².
- Use lossless image formats such as TIFF whenever possible.
- Report the software version and relevant analysis parameters in publications.
- Review all exported values before performing statistical analysis.

## Scope and limitations

QBioResImage implements defined and inspectable workflows rather than the full functionality of a general image-analysis platform.

The software does not:

- Determine Western blot saturation or assay linearity.
- Select loading controls or perform biological normalization.
- Analyze native multidimensional microscopy stacks.
- Perform z-stack reconstruction, time-series tracking, colocalization, or spectral unmixing.
- Segment individual cells automatically.
- Identify the biological identity of dark circular objects without independent markers.
- Separate touching objects when no below-threshold boundary is present.

Total green-positive area includes all pixels above the selected green-channel threshold. Therefore, background fluorescence or extracellular signal may also be included if threshold selection and image quality are inadequate.

The software output should be reviewed by the researcher and should not be treated as a substitute for experimental validation or statistical analysis.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Contact

For questions, bug reports, or feature requests, open an issue in this repository.
