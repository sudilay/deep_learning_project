# Data Extraction and Anonymization Process from XR Avanti-Optavue Application

This document provides a step-by-step guide on how to extract OCT/OCTA data from the XR Avanti-Optavue application and anonymize it for research purposes. The process involves extracting various scan types (B-scans, angiograms, fundus images) and ensuring patient privacy through proper anonymization techniques.

---

## 1. XR Avanti-Optavue Application Setup

### Initial Application Configuration
When first launching the XR Avanti-Optavue application, you may encounter a system permission request. It is essential to allow the application to make changes to your device for proper functionality. So click yes first.

![Application Permission Request](assets/Resim1.png)

**Key Step:** Click "No" when asked to turn on machine.

### Patient Search Interface
The application features a search function that allows medical staff to locate patient records using various identifiers. For our data extraction process, we use the patient's full name as the primary search criterion.

![Patient Search Interface](assets/Resim2.png)

**Search Procedure:** 
1. Enter the patient's first and last name in the search bar
2. Click the search button to retrieve all matching records
3. The application will display a list of available scans for that patient

### Scan Overview Display
Once a patient is selected, the application displays all available scans organized by eye (OD: right eye, OS: left eye) and scan type. The interface shows thumbnails of different scan modalities including Retina, Disc, and Fundus (HD Line) scans.

![Scan Overview Display](assets/Resim3.png)

**Available Scan Types:**
- **Retina Scans:** High-resolution cross-sectional images of the retinal layers
- **Disc Scans:** Focused on the optic disc region where blood vessels enter the eye
- **Fundus Scans (HD Line):** Wide-field images of the retinal surface

---

## 2. Exporting XML Metadata Files

### Accessing Export Options
The XR Avanti-Optavue application stores comprehensive patient information and scan metadata in XML format. To export these files:

![XML Export Menu](assets/Resim4.png)

**Export Path:** Navigate to `File > Export > XML` in the application's main menu. This option exports all metadata associated with selected scans, including acquisition parameters, patient demographics, and scan quality indicators.

### Scan Selection Interface
The export interface allows selective downloading of scans from different dates and modalities. Proper selection is crucial for obtaining complete datasets.

![Scan Selection Interface](assets/Resim5.png)

**Selection Process:**
1. Enter the patient name in the search bar and click search
2. Select all available scans from the left panel (including scans from different dates)
3. Check the "OCT data" checkbox in the right panel
4. Select all scan types in the sub-menu
5. Leave the protocol section untouched unless specific protocols are required

**Anonymization Setting:** The "Anonymous" checkbox in the bottom left, when selected, applies basic anonymization to the exported files. However, this feature does not remove all personally identifiable information, requiring additional processing steps.

### XML Anonymization Script
Despite the built-in anonymization feature, exported XML files may still contain sensitive information such as Turkish ID numbers (TC). The following Python script provides additional anonymization:

```python
import xml.etree.ElementTree as ET
import os

# Path to XML files
xml_path = "/path/to/xml/files"
xml_files = [f for f in os.listdir(xml_path) if f.endswith('.xml')]

for filename in xml_files:
    file_path = os.path.join(xml_path, filename)
    try:
        # Parse the XML file
        tree = ET.parse(file_path)
        root = tree.getroot()
        
        # Find and clear the EMR_ID tag (Turkish ID number)
        emr_id_tag = root.find('.//EMR_ID')  # Searches recursively for EMR_ID
        
        if emr_id_tag is not None:
            emr_id_tag.text = 'ANONYMIZED'  # Replace with anonymized value
            tree.write(file_path, encoding='utf-8', xml_declaration=True)
            print(f"Anonymized EMR_ID in {filename}")
        else:
            print(f"EMR_ID tag not found in {filename}")
    except ET.ParseError as e:
        print(f"Error parsing XML file {filename}: {e}")
    except Exception as e:
        print(f"An unexpected error occurred with {filename}: {e}")

print("Anonymization complete for all XML files.")
```

**Important Considerations:**
1. Always maintain a backup of original files before running anonymization scripts
2. Verify that all sensitive fields are properly cleared
3. Ensure compliance with institutional review board (IRB) requirements
4. Document all anonymization steps for reproducibility

---

## 3. Exporting Angiography Scans

### Angiography Scan Types
Each patient typically has four types of angiography scans:
1. OD (Right Eye) Angio Disc
2. OD (Right Eye) Angio Retina
3. OS (Left Eye) Angio Disc
4. OS (Left Eye) Angio Retina

![OverVue Interface](assets/Resim6.png)

**Accessing Export Function:** Click the "OverVue" button on the right side of the interface to access angiography visualization and export tools.

### Angiography Export Process
Each angiography scan exports as four separate PNG images, resulting in 16 PNG files per patient (assuming complete data).

![Angiography Export Interface](assets/Resim7.png)

**Export Procedure:**
1. Select the desired angiography scan
2. Click the "Export Angio" button on the right panel
3. Choose the destination folder
4. Four PNG files will be exported for the selected scan:
   - En face angiography image
   - Cross-sectional angiography image
   - Vessel density map
   - Perfusion density map

**Data Completeness:** Ensure all four scan types are exported for each patient. Missing scans should be documented in a data log.

---

## 4. Exporting B-Scan Images

### B-Scan Access Interface
B-scans provide detailed cross-sectional views of retinal layers. They are the center slice of 3D volumes. To access B-scan export functionality:

![B-Scan Tool Panel](assets/Resim8.png)

**Access Path:** After selecting a scan, click the B-scan icon in the small tool panel at the bottom left of the interface.

### B-Scan Customization and Export
The B-scan viewer allows adjustment of image properties and layer visualization before export.

![B-Scan Customization Interface](assets/Resim9.png)

**Customization Options:**
- **Contrast Adjustment:** Use the right panel tools to optimize image contrast
- **Layer Visibility:** Toggle individual retinal layer visibility for analysis (for example layers are set visible as shown above)
- **Measurement Tools:** Access calipers and measurement functions

**Export Procedure:**
1. Adjust the B-scan to desired settings
2. Click the camera icon to export as PNG
3. Save the image with appropriate naming convention
4. Click the save button at the bottom to exit the B-scan viewer

**Quality Control:** Ensure exported B-scans have appropriate contrast and all relevant layers are visible. Poor quality scans should be flagged for potential re-acquisition.

---

## 5. Exporting Fundus Data and Retina Maps

### Fundus Scan Identification
Fundus images are extracted from:
- OD Enhanced HD Line scans (Right eye)
- OS Enhanced HD Line scans (Left eye)

### Bulk Export Procedure
Unlike other scan types, fundus data and retina maps can be exported in bulk:

**Export Path:** Navigate to `File > Export > Current visit` from the main menu after opening either the OD or OS Enhanced HD Line scan.

**Export Content:** This single export action downloads 24 files containing:
- Fundus images for both eyes
- Retina maps for both eyes
- Various analysis overlays and measurements

**Efficiency Note:** There's no need to export separately from both right and left eye scans. Either scan will export the complete dataset for both eyes.

### Anatomical Reference
- **Disc:** The region where blood vessels enter and exit the eye (optic disc)
- **Macula:** The central retinal area responsible for detailed vision (yellow spot)

---

## Summary of Extracted Data per Patient

| Data Type | Files per Patient | Format | Notes |
|-----------|-------------------|--------|-------|
| XML Metadata | Variable (1 per export session) | XML | Contains scan metadata and patient info (anonymized) |
| Angiography Scans | 16 PNG files | PNG | 4 scans × 4 images each (En face, cross-section, vessel density, perfusion) |
| B-Scans | Variable (multiple per volume) | PNG | Center slice of 3D OCT volumes (2D grayscale image) |
| Fundus Data | 24 files | Mixed (PNG, CSV) | Includes fundus images and retina maps for both eyes |

## Ethical and Practical Considerations

1. **Data Security:** All extracted data must be stored on encrypted drives with access controls
2. **Anonymization Verification:** Regularly verify that all personally identifiable information has been removed
3. **Data Integrity:** Maintain checksums or hash values to ensure data hasn't been corrupted during transfer

## Troubleshooting Common Issues

1. **Missing Scans:** If scans are missing, verify the patient has completed all required imaging protocols
2. **Export Errors:** Ensure sufficient disk space and proper write permissions on destination folders
3. **Quality Issues:** Poor quality scans may require re-acquisition; document all quality concerns
4. **Anonymization Failures:** Manually verify anonymization for a subset of files to ensure script effectiveness

---

*Institution: Istanbul Technical University, Artificial Intelligence and Data Engineering*
