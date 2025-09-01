# Tag-Relevant Functions

## Overview

Serval is a Rust-based tool designed for camera trap data processing, specifically for preparing data for Maze and Trapper analysis workflows. This guide covers the three core tag-related functions that form the backbone of camera trap metadata management.

## Background Concepts

### What is XMP (Extensible Metadata Platform)?

XMP is Adobe's standard for embedding metadata in digital files. In camera trap workflows, XMP files store:
- **Species classifications** - What animals were detected
- **Individual identifications** - Specific animal IDs 
- **Behavioral tags** - Count, sex, body parts visible
- **Temporal information** - When photos were taken
- **Rating systems** - Quality assessments

### XMP Namespace Structure Used by Serval

Serval works with multiple XMP namespaces to ensure compatibility across different photo management software:

1. **Adobe Lightroom** (`http://ns.adobe.com/lightroom/1.0/`)
   - Uses `hierarchicalSubject` array
   - Format: `Species|Lion`, `Individual|Lion_001`

2. **DigiKam** (`http://www.digikam.org/ns/1.0/`)
   - Uses `TagsList` array  
   - Format: `Species/Lion`, `Individual/Lion_001`

3. **Dublin Core** (`http://purl.org/dc/elements/1.1/`)
   - Uses `subject` array for general keywords


## 1. `serval observe` - Metadata Extraction Engine

### Principle
The observe function scans media files and extracts classification metadata from XMP sidecars or embedded EXIF/XMP data. It processes files in parallel using Rayon for performance.

### XMP Reading Strategy
Serval reads Adobe Lightroom hierarchicalSubject by default (it is also included in metadata when using digiKam for tagging).
1. Adobe Lightroom hierarchicalSubject (lr:hierarchicalSubject)

DigiKam TagsList (digiKam:TagsList) and Dublin Core subject (dc:subject) are also supported.

### Usage Examples

#### Basic Metadata Extraction
```bash
# Extract all metadata from media directory
serval observe /camera-trap-data/deployment-01

# Output: ./serval_output/serval_observe/
#   ├── species_stats.csv (species frequency analysis)
#   └── tags_deployment-01_media_20241201120000.csv (full metadata)
```

#### XMP Sidecar Mode
```bash
# Read from .xmp sidecar files instead of embedded metadata
serval observe /camera-trap-data/deployment-01 --xmp
```

#### Advanced Options
```bash
# Include file modification times and subject fields
serval observe /data --subject --modified-time

# Debug mode (includes all metadata fields)
serval observe /data --debug

# Process only specific media types
serval observe /data --image     # Images only
serval observe /data --video     # Videos only
```

## 2. `serval capture` - Temporal Independence Analysis

### Principle
Camera traps often capture multiple photos of the same animal within seconds. The capture function implements temporal independence analysis to identify unique detection "events" by grouping photos taken within a specified time window.

### Temporal Independence Logic
Two detections are considered independent if:
1. Different species, OR
2. Different deployment locations, OR  
3. Time difference > x minutes (x is configurable)

### Excluded Species
By default, these tags are excluded from independence analysis:
```
"", "Blank", "Useless data", "Unidentified", "Human", "Unknown", "Blur"
```

### Usage Examples

#### Basic Independence Analysis
```bash
# Analyze temporal independence
serval capture ./serval_output/serval_observe/tags_data_20241201.csv
```

#### Event Mode
```bash
# Generate unique event IDs for independent detections
serval capture tags.csv --event

```

## 3. `serval extract` - Targeted Resource Extraction

### Principle
After metadata extraction and independence analysis, researchers often need to extract specific subsets of data. The extract function provides flexible filtering and copying of media files based on various criteria.

### Filter Types Explained

#### Species Filter
```bash
# Extract all photos of Snow leopard
serval extract tags.csv --filter-type species --value "Snow leopard"

# Extract all non-empty species classifications
serval extract tags.csv --filter-type species --value "ALL_VALUES"
```

#### Path Filter  
```bash
# Extract from specific deployment (substring matching)
serval extract tags.csv --filter-type path --value "AS60"

# Useful for extracting data from specific camera locations
```

#### Individual Filter
```bash
# Extract photos of specific individual animal
serval extract tags.csv --filter-type individual --value "AS_SL01"
```

#### Rating Filter
```bash
# Extract only high-quality images (rating 4-5)
serval extract tags.csv --filter-type rating --value "4"
```

#### Event Filter
```bash
# Extract by event ID (requires prior capture --event analysis)
serval extract tags.csv --filter-type event --value "12"
```

### Advanced Options

#### Rename Mode
```bash
# Include tags in output filenames for easier identification
serval extract tags.csv --filter-type species --value "Snow leopard" --rename

# Output: Snow leopard_img001.jpg, Snow leopard_img002.jpg
```

#### Subdirectory Organization
```bash
# Organize outputs into species-based subdirectories
serval extract tags.csv --filter-type rating --value "ALL_VALUES" \
  --use-subdir --subdir-type species

# Output structure:
# serval_output/serval_extract/
# ├── Snow leopard/
# │   ├── img001.jpg
# │   └── img002.jpg
# └── Blue sheep/
#     └── img003.jpg
```

## Complete Workflow Example

Tag your media files using digiKam (or Adobe, if you prefer). Storing metadata in XMP sidecar files is suggested, as it helps avoid issues with unsupported video formats and provides faster performance when handling metadata.

### 1. Initial Setup
```bash
# Assuming camera trap photos with XMP sidecar files
ls /camera-data/deployment-AS60/
# AS600115.JPG  AS600115.JPG.xmp
# AS600116.JPG  AS600116.JPG.xmp
# ...
```

### 2. Extract Metadata
```bash
serval observe /camera-data/deployment-AS60 --xmp

# Creates: ./serval_output/serval_observe/
#   ├── species_stats_AS60_xmp_20241201150000.csv
#   └── tags_AS60_xmp_20241201150000.csv
```

### 3. Temporal Independence Analysis
```bash
serval capture ./serval_output/serval_observe/tags_AS60_xmp_20241201150000.csv --event

# Creates: ./serval_output/serval_capture/
#   ├── count_all.csv
#   ├── count_by_deployment.csv  
#   └── temporal-independence_species_30m_LR_events.csv
```

### 4. Extract Target Species
```bash
serval extract ./serval_output/serval_capture/temporal-independence_species_30m_LR_events.csv \
  --filter-type species --value "Snow leopard" --rename --use-subdir

# Creates: ./serval_output/serval_extract/Snow leopard/
#   ├── Snow leopard_AS600115.JPG
#   ├── Snow leopard_AS600116.JPG  
#   └── ...
