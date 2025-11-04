# Cognite Diagram Parsing: Comprehensive Technical Guide

**Version:** 1.0  
**Date:** November 4, 2025  
**Purpose:** Complete technical guide for evaluating, implementing, and deploying Cognite's Diagram Parsing feature for P&ID contextualization.

---

## Table of Contents

1. [Introduction & Business Context](#1-introduction--business-context)
2. [Core Concepts & Architecture](#2-core-concepts--architecture)
3. [Prerequisites & Setup](#3-prerequisites--setup)
4. [File Management in CDF](#4-file-management-in-cdf)
5. [UI-Based Diagram Parsing Workflow](#5-ui-based-diagram-parsing-workflow)
6. [SDK-Based Diagram Parsing Workflow](#6-sdk-based-diagram-parsing-workflow)
7. [Advanced Configuration & Optimization](#7-advanced-configuration--optimization)
8. [Results Analysis & Accuracy Evaluation](#8-results-analysis--accuracy-evaluation)
9. [Production Deployment Strategy](#9-production-deployment-strategy)
10. [Troubleshooting & Best Practices](#10-troubleshooting--best-practices)
11. [References & Learning Resources](#11-references--learning-resources)

---

## 1. Introduction & Business Context

### 1.1 Overview

**Cognite Diagram Parsing** is an AI-powered contextualization feature designed to automatically extract and link information from engineering diagrams—particularly **P&IDs (Piping and Instrumentation Diagrams)**—to digital assets within Cognite Data Fusion (CDF). This feature leverages advanced OCR (Optical Character Recognition) and machine learning to:

- **Detect and identify** asset tags from diagram images and PDFs
- **Extract symbols** representing equipment, pipes, and connections
- **Map relationships** between diagram elements and CDF assets
- **Create interactive diagrams** that serve as rich digital representations

### 1.2 Business Objectives

The objectives of this testing and evaluation exercise are:

1. **Assess Accuracy:** Evaluate parsing accuracy on your specific diagram types and asset hierarchies
2. **Determine Production Readiness:** Verify whether the feature meets your operational requirements
3. **Knowledge Transfer:** Enable team members to understand and implement this feature confidently

### 1.3 Expected Outcomes

By the end of this exercise, you will have:
- ✅ A measured understanding of parsing accuracy for your diagrams
- ✅ A documented approach to integrate diagram parsing into your workflows
- ✅ Trained team members who can operate the feature in production
- ✅ Clear guidelines for when and how to use diagram parsing

---

## 2. Core Concepts & Architecture

### 2.1 Diagram Parsing Architecture

Cognite's Diagram Parsing consists of several interconnected components:

```
┌─────────────────────────────────────────────────────────────┐
│                    DIAGRAM PARSING WORKFLOW                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. INPUT FILES                                             │
│     └─ PDF, PNG, JPEG, TIFF files (P&IDs)                 │
│                                                              │
│  2. FILE MANAGEMENT (CDF)                                   │
│     └─ Upload & Store in CogniteFile instances             │
│                                                              │
│  3. DETECTION ENGINE                                        │
│     ├─ OCR (Text Extraction)                               │
│     ├─ Symbol Detection                                     │
│     └─ Connection Analysis                                  │
│                                                              │
│  4. ENTITY MATCHING                                         │
│     └─ Link detected tags to CDF Assets                    │
│                                                              │
│  5. VISUALIZATION & REVIEW                                  │
│     ├─ Interactive Diagrams (SVG)                          │
│     ├─ Symbol/Tag Annotations                              │
│     └─ Connection Graphs                                    │
│                                                              │
│  6. OUTPUT - CDF Data Model                                 │
│     ├─ DiagramAnnotations                                  │
│     ├─ Symbol Instances                                    │
│     └─ Connection Metadata                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Key Concepts

#### **Symbols**
- Visual representations of equipment (valves, pumps, instruments)
- Each symbol is mapped to an asset class and asset type
- Multiple geometries represent variations of the same symbol
- Stored in symbol libraries

#### **Tags/Asset Identifiers**
- Text labels in the diagram (e.g., "PT-101", "V-203")
- The primary element for mapping to CDF assets
- Detected via OCR with fuzzy matching capabilities

#### **Annotations (CogniteDiagramAnnotation)**
- Bridge between diagram elements and CDF resources
- Connect detected tags and symbols to Assets, Files, or other resources
- Have approval status: Pending → Approved/Rejected

#### **Symbol Libraries**
- Project-specific collections of symbols
- Can be based on templates or created from scratch
- Define which objects are detectable in diagrams

#### **Connections**
- Logical relationships between symbols (e.g., pipes connecting equipment)
- Extracted from diagram topology
- Useful for process flow analysis

#### **Diagrams**
- Individual pages from parsed files
- Can be vectorized (SVG-based) or rasterized (scanned PDFs)
- Contain annotations and detected symbols

### 2.3 Data Flow

```
┌─────────────┐
│  Raw Diagram│      ┌──────────────────┐
│  (PDF/Image)├─────→│  OCR Text        │
└─────────────┘      │  Extraction      │
                     └────────┬─────────┘
                              │
                     ┌────────▼─────────┐
                     │ Tag Detection &  │
                     │ Fuzzy Matching   │
                     └────────┬─────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
         ┌────▼────┐  ┌──────▼──────┐ ┌─────▼────┐
         │ Tag Map │  │   Symbols   │ │Connection│
         │to Assets│  │   Detected  │ │Relations │
         └────┬────┘  └──────┬──────┘ └─────┬────┘
              │               │               │
         ┌────▼───────────────▼───────────────▼────┐
         │        CDF Data Model                    │
         │  (Assets, Annotations, Metadata)        │
         └────────────────────────────────────────┘
```

---

## 3. Prerequisites & Setup

### 3.1 System Requirements

**Cognite CDF Project Access:**
- Active CDF project with data modeling enabled
- Admin or appropriate contextualization permissions
- Files API access capability

**Technical Requirements:**
- Python 3.7+ (if using SDK approach)
- Cognite Python SDK installed: `pip install cognite-sdk>=6.0.0`
- Network access to CDF environments
- Secure credential management (API keys or OAuth)

**Diagram Requirements:**
- Supported formats: `application/pdf`, `image/jpeg`, `image/png`, `image/tiff`
- Recommended resolution: Minimum 300 DPI for scanned PDFs
- File size: Typically < 50 MB per file
- Clarity: Better quality = higher detection accuracy

### 3.2 Permission & Capability Requirements

Ensure your user/service account has these capabilities in CDF:

| Capability | Required For | Notes |
|-----------|-------------|-------|
| `files:READ` | Accessing diagram files | Minimal read permission |
| `files:WRITE` | Uploading diagrams | Necessary for file import |
| `assets:READ` | Retrieving asset data | For entity matching |
| `diagrams:READ` | Viewing parsed results | UI-based operations |
| `diagrams:WRITE` | Creating annotations | SDK and UI-based operations |
| `contextualization:READ` | Reading diagram jobs | Retrieving job status |
| `contextualization:WRITE` | Creating detection jobs | Running parsing operations |

### 3.3 SDK Installation & Configuration

**Step 1: Install the Cognite Python SDK**

```bash
pip install cognite-sdk
```

**Step 2: Configure Authentication**

The SDK supports multiple authentication methods. The recommended approach is environment variables:

```bash
# Set environment variables (Linux/Mac)
export COGNITE_PROJECT=your-project-name
export COGNITE_BASE_URL=https://your-cluster.cognitedata.com
export COGNITE_CLIENT_ID=your-client-id
export COGNITE_CLIENT_SECRET=your-client-secret

# Or on Windows PowerShell
$env:COGNITE_PROJECT = "your-project-name"
$env:COGNITE_BASE_URL = "https://your-cluster.cognitedata.com"
$env:COGNITE_CLIENT_ID = "your-client-id"
$env:COGNITE_CLIENT_SECRET = "your-client-secret"
```

**Step 3: Initialize the Client**

```python
from cognite.client import CogniteClient

# Automatically reads from environment variables
client = CogniteClient()

# Or explicitly provide credentials
client = CogniteClient(
    project="your-project",
    credentials={"client_id": "xxx", "client_secret": "yyy"},
    base_url="https://your-cluster.cognitedata.com"
)

# Verify connection
print(client.api_version)
```

---

## 4. File Management in CDF

### 4.1 Understanding CogniteFile

In CDF's data model, diagrams are stored as **CogniteFile** instances. Each file has:

- **Metadata:** external_id, name, mime_type, labels, data_set
- **Content:** The actual file bytes (uploaded separately)
- **Relationships:** Links to assets, datasets, or locations

### 4.2 Uploading Diagrams via UI

**Step-by-Step:**

1. Navigate to **Data Management** → **Upload Files**
2. Click **Drag & Drop** or **Browse** to select your PDF/image
3. Fill in metadata:
   - **Name:** Human-readable name (e.g., "Process P&ID")
   - **External ID:** Unique identifier (e.g., "pid:main_process_flow_2025")
   - **MIME Type:** Select from dropdown or type:
     - `application/pdf`
     - `image/jpeg`
     - `image/png`
     - `image/tiff`
   - **Labels:** Tag for easy filtering (e.g., "engineering", "p&id", "production")
   - **Data Set:** Select appropriate dataset if applicable
4. Click **Upload**
5. Verify the file appears in the file browser

### 4.3 Uploading Diagrams via Python SDK

**Basic Upload:**

```python
from cognite.client import CogniteClient

client = CogniteClient()

# Method 1: Using file path directly
file_path = "path/to/your/diagram.pdf"
file_external_id = "pid:production_unit_a_2025"

# Create file metadata
response = client.files.upload(
    path=file_path,
    external_id=file_external_id,
    name="Production Unit A P&ID",
    mime_type="application/pdf",
    labels=["engineering", "p&id", "production"],
    data_set_id=None  # Optional: if using datasets
)

print(f"File uploaded: {response}")
```

**Batch Upload Multiple Files:**

```python
import os
from pathlib import Path

# Directory containing your diagrams
diagrams_dir = "path/to/diagrams"

# Collect all PDF files
pdf_files = list(Path(diagrams_dir).glob("*.pdf"))

for idx, pdf_path in enumerate(pdf_files, 1):
    try:
        response = client.files.upload(
            path=str(pdf_path),
            external_id=f"pid:diagram_{idx}_{pdf_path.stem}",
            name=pdf_path.stem,
            mime_type="application/pdf",
            labels=["engineering", "p&id"]
        )
        print(f"✓ Uploaded: {pdf_path.name}")
    except Exception as e:
        print(f"✗ Failed to upload {pdf_path.name}: {str(e)}")
```

**Retrieve File Information:**

```python
# Get file by external ID
file = client.files.retrieve(external_id="pid:production_unit_a_2025")
print(f"File ID: {file.id}")
print(f"File Name: {file.name}")
print(f"MIME Type: {file.mime_type}")
print(f"Created: {file.created_time}")

# List all files with specific labels
files = client.files.list(labels=["p&id"], limit=50)
for f in files:
    print(f"- {f.name} ({f.external_id})")
```

### 4.4 File Organization Best Practices

```
diagrams/
├── production_unit_a/
│   ├── pid_main_process.pdf
│   ├── pid_water_system.pdf
│   └── pid_compressed_air.pdf
├── production_unit_b/
│   ├── pid_main_process.pdf
│   └── pid_utilities.pdf
└── archive/
    └── old_diagrams/
```

**Metadata Convention:**

```
External ID Format: pid:<unit>:<system>:<version>
Example: pid:unit_a:main_process:2025_nov
```

---

## 5. UI-Based Diagram Parsing Workflow

### 5.1 Complete Step-by-Step Guide

#### **Phase 1: Preparation**

**Step 1: Navigate to Diagram Parsing**

1. Open CDF Web Interface
2. Go to **Data Management** → **Contextualize** → **Diagram Parsing**
3. You'll see three options:
   - Parse diagrams
   - Create interactive diagrams
   - Review results

#### **Phase 2: Initial Parsing**

**Step 2: Select Location & Files**

1. Click **Parse Diagrams**
2. Select the **Location** containing your diagrams (if applicable)
3. Select one or more files to parse:
   - Use checkboxes to select individual files
   - Use **Filter** options to narrow down:
     - By name
     - By data set
     - By labels
     - By file type (PDF, PNG, etc.)

**Step 3: Configure Parsing Settings**

1. Choose parsing mode:
   - **Quick Parse:** Uses default settings for fast results
   - **Advanced Parse:** Allows configuration of detection parameters

2. If selecting **Advanced Parse:**
   - **Text Detection Settings:**
     - Min Fuzzy Score: 0.0-1.0 (higher = stricter matching)
     - Case Sensitive: Toggle for exact case matching
     - Remove Leading Zeros: "A0001" matches "A1"
     - Substitutions: Define character substitutions (e.g., 0↔O, 1↔l)
   
   - **Connection Settings:**
     - Natural Reading Order: Only connect text in reading order
     - No Text In-Between: Only connect adjacent text regions
     - Direction Weights: Control connection distances in each direction
   
   - **Entity Matching:**
     - Search Field: Which asset field to match against (usually "name")
     - Partial Match: Allow fuzzy/partial matches
     - Min Tokens: Minimum tokens for a valid match (typically 2)

**Step 4: Select Symbol Library**

1. Choose a symbol library for detecting equipment symbols:
   - **Standard Templates:** Pre-built libraries for common equipment
   - **Custom Libraries:** Organization-specific symbol definitions
   - **None:** Skip symbol detection (tag-only parsing)

**Step 5: Run Parsing Job**

1. Click **Run Parsing** or **Run Advanced Parsing**
2. Processing begins immediately
3. Job status is displayed:
   - "Queued" → "Running" → "Completed" or "Failed"
4. Processing time typically: 30 seconds to 5 minutes per diagram page

#### **Phase 3: Review & Verification**

**Step 6: Access Parsing Results**

Once completed, the diagram viewer opens with three tabs:

1. **Symbol Tab:**
   - View all detected symbols (equipment)
   - Each symbol shows:
     - Bounding box on the diagram
     - Equipment type (valve, pump, gauge, etc.)
     - Current asset mapping
     - Confidence score (if available)
   
   - Actions available:
     - **Verify:** Confirm correct mapping
     - **Detach:** Remove incorrect symbol mapping
     - **Link:** Connect symbol to correct asset
     - **Add to Library:** Save as new symbol variant

2. **Mapping Tab:**
   - View all detected tags and their asset links
   - Status indicators:
     - 🔵 **Blue:** Approved mapping
     - 🟣 **Purple:** Suggested/pending mapping
     - ⚪ **White:** Unlinked tags
   
   - For each mapping, you can:
     - Approve ✓
     - Reject ✗
     - Change mapping
     - Delete mapping

3. **Connection Tab:**
   - Visualize connections between symbols
   - Verify pipe and line connections
   - Edit connections:
     - Remove incorrect connections
     - Add missing connections between symbols

**Step 7: Manual Verification & Correction**

For each detected tag/symbol:

| Scenario | Action | Steps |
|----------|--------|-------|
| Correct detection | Approve | Click **Verify** or **Approve** button |
| Mapped to wrong asset | Correct | Click **Change mapping** → Select correct asset |
| Missed detection | Add manually | Click **+ Add mapping** → Draw bounding box → Select asset |
| False positive | Remove | Click **Delete** or **Reject** |
| Symbol variant | Save | Click **Add to Library** for future use |

**Step 8: Save Results**

1. Once satisfied with all reviews, click **Save**
2. All approved mappings are stored as CogniteDiagramAnnotation objects
3. Diagrams can now be used as interactive references

### 5.2 UI Color Coding & Status Indicators

```
Mapping Status:
├─ 🔵 BLUE       → Approved mapping (confirmed correct)
├─ 🟣 PURPLE     → Suggested mapping (pending review)
├─ ⚪ UNLINKED   → No asset mapping yet
└─ 🔴 RED        → Detection error or conflict

Symbol Status:
├─ 🔵 BLUE       → Linked to approved annotation
├─ 🟣 PURPLE     → Linked to suggested annotation
└─ ⚪ UNMAPPED   → Symbol detected but not linked
```

### 5.3 Interactive Diagrams

**Converting to Interactive SVG:**

1. After parsing is complete and reviewed
2. Click **Create Interactive Diagrams**
3. Select the diagrams to convert
4. Choose **Save as SVG**
5. Specify naming convention:
   - Keep same names
   - Add prefix (e.g., "interactive_")
   - Add suffix (e.g., "_interactive")
6. Click **Save Files**
7. SVG files are now available for:
   - Web viewing
   - Embedded in applications
   - Interactive exploration

---

## 6. SDK-Based Diagram Parsing Workflow

### 6.1 Overview

The Python SDK allows you to:
- Automate diagram parsing for large batches
- Integrate parsing into CI/CD pipelines
- Build custom applications using parsing results
- Implement intelligent retry logic
- Store job metadata for audit trails

### 6.2 Complete SDK Example

**Step 1: Get Assets to Match**

```python
from cognite.client import CogniteClient

client = CogniteClient()

# Retrieve all assets under a specific root asset
root_asset = client.assets.retrieve(name="Production Unit A")

# Get all descendant assets
all_assets = client.assets.retrieve_subtree(id=root_asset.id)

# Display assets for reference
print(f"Found {len(all_assets)} assets:")
for asset in all_assets[:10]:
    print(f"  - {asset.name} (ID: {asset.id})")
```

**Step 2: Retrieve File to Parse**

```python
# Option A: Retrieve by external_id
file = client.files.retrieve(external_id="pid:production_unit_a_2025")

# Option B: Retrieve by ID
file = client.files.retrieve(id=12345)

# Option C: Search and retrieve first match
files = client.files.list(labels=["p&id"], limit=1)
file = files[0] if files else None

if not file:
    print("File not found!")
    exit()

print(f"Parsing file: {file.name} (ID: {file.id})")
```

**Step 3: Execute Diagram Detection**

```python
from cognite.client.data_classes.contextualization import DiagramDetectConfig, ConnectionFlags
import time

# Prepare entities to detect (assets)
entities_to_detect = [
    {"name": asset.name, "id": asset.id} 
    for asset in all_assets
]

# Optional: Configure advanced detection parameters
config = DiagramDetectConfig(
    case_sensitive=False,
    partial_match=True,
    min_fuzzy_score=0.8,
    remove_leading_zeros=True,
    connection_flags=ConnectionFlags(
        natural_reading_order=True,
        no_text_inbetween=False
    )
)

# Start the detection job
print("Starting diagram detection job...")
detect_job = client.diagrams.detect(
    entities=entities_to_detect,
    search_field="name",
    file_ids=[file.id],
    partial_match=True,
    min_tokens=2,
    configuration=config
)

print(f"Job ID: {detect_job.job_id}")
print(f"Initial Status: {detect_job.status}")
```

**Step 4: Monitor Job Progress**

```python
# Method 1: Automatic (blocking until completion)
print("Waiting for job completion...")
detect_job.wait_for_completion(timeout=600)  # 10 minute timeout

# Method 2: Manual polling with custom logic
import time
max_wait_time = 600  # seconds
check_interval = 5    # seconds
elapsed = 0

while elapsed < max_wait_time:
    detect_job.update_status()
    status = detect_job.status
    print(f"Job Status: {status} (elapsed: {elapsed}s)")
    
    if status in ["Completed", "Failed"]:
        break
    
    time.sleep(check_interval)
    elapsed += check_interval

if detect_job.status == "Failed":
    print(f"Job failed: {detect_job.error_message}")
    exit()
```

**Step 5: Retrieve and Analyze Results**

```python
# Get results
results = detect_job.result

# Access result structure
print(f"\nDetection Results:")
print(f"Number of items: {len(results['items'])}")

for item in results['items']:
    print(f"\n--- File: {item.get('file_external_id', 'N/A')} ---")
    
    # Check for errors
    if 'error_message' in item and item['error_message']:
        print(f"  ⚠ Error: {item['error_message']}")
        continue
    
    annotations = item.get('annotations', [])
    print(f"  Found {len(annotations)} annotations")
    
    # Display first 5 annotations
    for idx, annotation in enumerate(annotations[:5]):
        print(f"\n  Annotation {idx + 1}:")
        print(f"    - Text: {annotation.get('text', 'N/A')}")
        print(f"    - Bounding Box: {annotation.get('boundingBox', {})}")
        
        # Show matched entities
        entities = annotation.get('entities', [])
        if entities:
            print(f"    - Matched Assets:")
            for entity in entities[:3]:
                print(f"      • {entity.get('name', 'N/A')} "
                      f"(Score: {entity.get('score', 'N/A')})")
        else:
            print(f"    - No matches found")
```

**Step 6: Save Results as Annotations**

```python
# Extract all detected annotations and create DiagramAnnotations in CDF
# This step creates the actual CogniteDiagramAnnotation objects

# Note: This is typically done through the UI or via the Annotations API
# Example structure of what gets saved:

annotation_data = []
for item in results['items']:
    for annotation in item.get('annotations', []):
        if annotation.get('entities'):
            # Take first (best-matched) entity
            matched_asset = annotation['entities'][0]
            
            annotation_data.append({
                'file_id': item['file_id'],
                'asset_id': matched_asset['id'],
                'text': annotation.get('text'),
                'confidence': matched_asset.get('score'),
                'bounding_box': annotation.get('boundingBox')
            })

print(f"\nCollected {len(annotation_data)} annotations to save")
```

**Step 7: Convert to Interactive SVG (Optional)**

```python
# After detection is complete, convert to interactive SVG
print("Converting to interactive SVG format...")

convert_job = client.diagrams.convert(detect_job=detect_job)
print(f"Conversion Job ID: {convert_job.job_id}")

# Wait for conversion
convert_job.wait_for_completion(timeout=300)

# Access SVG results
svg_results = convert_job.result

print(f"\nGenerated {len(svg_results.get('items', []))} SVG files")
for item in svg_results.get('items', []):
    print(f"  - SVG URL: {item.get('svg_url')}")
    print(f"  - PNG URL: {item.get('png_url')}")
```

### 6.3 Advanced SDK Patterns

**Batch Processing Multiple Files:**

```python
def process_diagrams_batch(client, file_external_ids, asset_subtree_id):
    """
    Process multiple diagrams in a single batch job
    """
    # Retrieve all files
    files_to_process = []
    for ext_id in file_external_ids:
        try:
            file = client.files.retrieve(external_id=ext_id)
            files_to_process.append(file)
        except Exception as e:
            print(f"Failed to retrieve file {ext_id}: {e}")
    
    # Get assets
    assets = client.assets.retrieve_subtree(id=asset_subtree_id)
    entities = [{"name": a.name, "id": a.id} for a in assets]
    
    # Run detection on all files
    detect_job = client.diagrams.detect(
        entities=entities,
        search_field="name",
        file_ids=[f.id for f in files_to_process],
        partial_match=True,
        min_tokens=2
    )
    
    return detect_job

# Usage
job = process_diagrams_batch(
    client,
    ["pid:unit_a", "pid:unit_b", "pid:unit_c"],
    asset_subtree_id=12345
)
results = job.result
```

**Error Handling & Retry Logic:**

```python
def detect_with_retry(client, entities, file_id, max_retries=3):
    """
    Attempt detection with retry logic
    """
    for attempt in range(max_retries):
        try:
            print(f"Attempt {attempt + 1}/{max_retries}...")
            
            job = client.diagrams.detect(
                entities=entities,
                file_ids=[file_id],
                partial_match=True
            )
            
            job.wait_for_completion(timeout=600)
            
            if job.status == "Completed":
                print(f"✓ Success on attempt {attempt + 1}")
                return job.result
            else:
                raise Exception(f"Job failed: {job.error_message}")
                
        except Exception as e:
            print(f"✗ Attempt {attempt + 1} failed: {e}")
            if attempt < max_retries - 1:
                wait_time = (attempt + 1) * 10
                print(f"Retrying in {wait_time} seconds...")
                time.sleep(wait_time)
            else:
                print(f"All {max_retries} attempts failed")
                raise

# Usage
try:
    results = detect_with_retry(client, entities, file_id=12345)
    print("Detection successful!")
except Exception as e:
    print(f"Detection failed: {e}")
```

**Processing Results with Pandas:**

```python
import pandas as pd

def results_to_dataframe(results):
    """
    Convert diagram detection results to pandas DataFrame for analysis
    """
    records = []
    
    for item in results['items']:
        file_id = item.get('file_id')
        file_external_id = item.get('file_external_id')
        
        annotations = item.get('annotations', [])
        
        for annotation in annotations:
            text = annotation.get('text')
            entities = annotation.get('entities', [])
            
            if entities:
                # Take top match
                best_match = entities[0]
                records.append({
                    'file_id': file_id,
                    'file_external_id': file_external_id,
                    'detected_text': text,
                    'matched_asset': best_match.get('name'),
                    'asset_id': best_match.get('id'),
                    'confidence_score': best_match.get('score'),
                    'bounding_box': annotation.get('boundingBox')
                })
            else:
                records.append({
                    'file_id': file_id,
                    'file_external_id': file_external_id,
                    'detected_text': text,
                    'matched_asset': None,
                    'asset_id': None,
                    'confidence_score': None,
                    'bounding_box': annotation.get('boundingBox')
                })
    
    df = pd.DataFrame(records)
    return df

# Usage
df = results_to_dataframe(results)
print(df.head(10))

# Analysis
print(f"\nTotal annotations detected: {len(df)}")
print(f"Matched annotations: {df['confidence_score'].notna().sum()}")
print(f"Unmatched annotations: {df['confidence_score'].isna().sum()}")
print(f"\nAverage confidence: {df['confidence_score'].mean():.2%}")
```

---

## 7. Advanced Configuration & Optimization

### 7.1 Detection Configuration Parameters

#### **Text Detection Settings**

```python
from cognite.client.data_classes.contextualization import DiagramDetectConfig

config = DiagramDetectConfig(
    # Case sensitivity for tag matching
    case_sensitive=False,  # "PT-101" matches "pt-101"
    
    # Fuzzy matching parameters
    min_fuzzy_score=0.8,   # 0.0-1.0, higher=stricter
    
    # Handle leading zeros
    remove_leading_zeros=True,  # "A0001" matches "A1"
    
    # Custom character substitutions
    substitutions={
        "0": ["O", "Q"],      # 0 can match O or Q
        "1": ["l", "I", "|"], # 1 can match l, I, or |
        "5": ["S"],
        "8": ["B"]
    }
)
```

#### **Connection Configuration**

```python
from cognite.client.data_classes.contextualization import (
    DiagramDetectConfig, 
    ConnectionFlags,
    DirectionWeights
)

config = DiagramDetectConfig(
    # Connection flags for text graph
    connection_flags=ConnectionFlags(
        natural_reading_order=True,  # Top-to-bottom, left-to-right only
        no_text_inbetween=True       # Only connect adjacent text
    ),
    
    # Direction weights (lower = larger distance allowed)
    direction_weights=DirectionWeights(
        left=1.0,
        right=1.0,
        up=1.5,
        down=1.5
    ),
    
    # Angle threshold for text connection
    direction_delta=45.0  # Max angle between boxes
)
```

#### **Annotation Extraction**

```python
config = DiagramDetectConfig(
    # Read embedded text (PDF text layer)
    read_embedded_text=True,  # Overrides OCR where available
    
    # Extract SHX embedded fonts
    annotation_extract=False  # For specific CAD file types
)
```

### 7.2 Optimization Strategies

**For High-Accuracy Scenarios:**

```python
high_accuracy_config = DiagramDetectConfig(
    case_sensitive=True,
    min_fuzzy_score=0.95,  # Stricter matching
    remove_leading_zeros=False,
    connection_flags=ConnectionFlags(
        natural_reading_order=True,
        no_text_inbetween=True
    )
)
```

**For High-Recall Scenarios (Catch Everything):**

```python
high_recall_config = DiagramDetectConfig(
    case_sensitive=False,
    min_fuzzy_score=0.6,   # More lenient
    remove_leading_zeros=True,
    connection_flags=ConnectionFlags(
        natural_reading_order=False,
        no_text_inbetween=False
    )
)
```

**For Mixed Diagram Quality:**

```python
adaptive_config = DiagramDetectConfig(
    case_sensitive=False,
    min_fuzzy_score=0.75,
    remove_leading_zeros=True,
    substitutions={
        "0": ["O"],
        "1": ["l", "I"],
    }
)
```

---

## 8. Results Analysis & Accuracy Evaluation

### 8.1 Evaluation Framework

#### **Define Ground Truth**

Before evaluation, establish baseline truth:

```
Manually review one representative diagram:
- Count total actual tags present
- Note which tags should match which assets
- Mark any ambiguous cases

Example:
Tag Name | Expected Match | Actual Count
---------|----------------|-------------
PT-101   | Pressure Tank  | 1
V-203    | Valve 203      | 1
P-104    | Pump 104       | 1
```

#### **Define Metrics**

```
Precision = TP / (TP + FP)
  Interpretation: Of detected tags, how many are correct?
  Formula: (Correct Detections) / (All Detections)

Recall = TP / (TP + FN)
  Interpretation: Of actual tags, how many were detected?
  Formula: (Correct Detections) / (All Actual Tags)

F1-Score = 2 × (Precision × Recall) / (Precision + Recall)
  Interpretation: Harmonic mean of precision and recall
  Range: 0.0 - 1.0 (higher is better)

Accuracy = (TP + TN) / (TP + TN + FP + FN)
  Interpretation: Overall correctness
```

### 8.2 Comprehensive Evaluation Checklist

**Test Diagram Analysis Template:**

```
Test Diagram: ________________
File Name: ________________
Test Date: ________________
Tested By: ________________

PREPARATION:
□ Diagram is clear and legible
□ All asset tags are visible in diagram
□ Asset hierarchy exists in CDF
□ Symbol library is configured

DETECTION RESULTS:
□ Tag detection completed
□ Symbol detection completed (if applicable)
□ Connections identified

ACCURACY MEASUREMENT:
┌─────────────────────────────────────────────────┐
│ Metric                    │ Count │ % Score      │
├─────────────────────────────────────────────────┤
│ Total actual tags         │ ___   │              │
│ Correctly detected (TP)   │ ___   │              │
│ False positives (FP)      │ ___   │              │
│ False negatives (FN)      │ ___   │              │
├─────────────────────────────────────────────────┤
│ Precision                 │       │ ___% = TP/(TP+FP) │
│ Recall                    │       │ ___% = TP/(TP+FN) │
│ F1-Score                  │       │ ___  (0-1 scale) │
└─────────────────────────────────────────────────┘

ASSET MATCHING ACCURACY:
┌─────────────────────────────────────────────────┐
│ Correctly matched assets  │ ___   │ ___% │
│ Incorrectly matched       │ ___   │ ___% │
│ Unmatched tags            │ ___   │ ___% │
└─────────────────────────────────────────────────┘

ISSUE CLASSIFICATION:
□ OCR errors (misread text)
□ Fuzzy matching issues
□ Asset hierarchy mismatches
□ Symbol detection failures
□ Connection errors
□ Other: ________________

OBSERVATIONS:
- What worked well:
  •
  •
  •

- What needs improvement:
  •
  •
  •

RECOMMENDATIONS:
- Parameter adjustments:
  •
  •
  
- Process improvements:
  •
  •

READY FOR PRODUCTION: □ YES □ NO

Sign-off: ________________ Date: ________________
```

### 8.3 Comparative Analysis Script

```python
import pandas as pd
import json

def evaluate_parsing_accuracy(detected_results, ground_truth_file):
    """
    Compare detected results against manually verified ground truth
    
    Args:
        detected_results: dict from client.diagrams.detect().result
        ground_truth_file: JSON file with format:
            {
                "file_id": 123,
                "expected_detections": [
                    {"text": "PT-101", "asset_id": 456, "asset_name": "Pressure Tank"}
                ]
            }
    """
    
    # Load ground truth
    with open(ground_truth_file) as f:
        ground_truth = json.load(f)
    
    expected = {item['text']: item for item in ground_truth['expected_detections']}
    
    # Extract detected results
    detected = {}
    for item in detected_results['items']:
        for annotation in item.get('annotations', []):
            text = annotation['text']
            entities = annotation.get('entities', [])
            
            if entities:
                detected[text] = {
                    'asset_id': entities[0]['id'],
                    'asset_name': entities[0]['name'],
                    'score': entities[0].get('score', 0)
                }
            else:
                detected[text] = None
    
    # Calculate metrics
    true_positives = 0
    false_positives = 0
    false_negatives = 0
    correct_matches = 0
    incorrect_matches = 0
    
    # Check each expected tag
    for text, expected_info in expected.items():
        if text in detected:
            if detected[text] is not None:
                true_positives += 1
                if (detected[text]['asset_id'] == expected_info['asset_id']):
                    correct_matches += 1
                else:
                    incorrect_matches += 1
            else:
                false_negatives += 1
        else:
            false_negatives += 1
    
    # Check for false positives
    for text, detected_info in detected.items():
        if text not in expected and detected_info is not None:
            false_positives += 1
    
    # Calculate scores
    precision = true_positives / (true_positives + false_positives) if (true_positives + false_positives) > 0 else 0
    recall = true_positives / (true_positives + false_negatives) if (true_positives + false_negatives) > 0 else 0
    f1 = 2 * (precision * recall) / (precision + recall) if (precision + recall) > 0 else 0
    
    # Return evaluation report
    return {
        'total_expected': len(expected),
        'total_detected': len([d for d in detected.values() if d is not None]),
        'true_positives': true_positives,
        'false_positives': false_positives,
        'false_negatives': false_negatives,
        'correct_matches': correct_matches,
        'incorrect_matches': incorrect_matches,
        'precision': precision,
        'recall': recall,
        'f1_score': f1,
        'detection_rate': true_positives / len(expected) if expected else 0,
        'accuracy_rate': correct_matches / len(expected) if expected else 0
    }

def print_evaluation_report(evaluation):
    """Pretty print evaluation results"""
    print("\n" + "="*60)
    print("DIAGRAM PARSING EVALUATION REPORT")
    print("="*60)
    
    print(f"\nDETECTION RESULTS:")
    print(f"  Expected Tags:        {evaluation['total_expected']}")
    print(f"  Detected Tags:        {evaluation['total_detected']}")
    print(f"  True Positives:       {evaluation['true_positives']}")
    print(f"  False Positives:      {evaluation['false_positives']}")
    print(f"  False Negatives:      {evaluation['false_negatives']}")
    
    print(f"\nASSET MATCHING:")
    print(f"  Correct Matches:      {evaluation['correct_matches']}")
    print(f"  Incorrect Matches:    {evaluation['incorrect_matches']}")
    
    print(f"\nACCURACY METRICS:")
    print(f"  Precision:            {evaluation['precision']:.1%}")
    print(f"  Recall:               {evaluation['recall']:.1%}")
    print(f"  F1-Score:             {evaluation['f1_score']:.3f}")
    print(f"  Detection Rate:       {evaluation['detection_rate']:.1%}")
    print(f"  Accuracy Rate:        {evaluation['accuracy_rate']:.1%}")
    
    print("\nRECOMMENDATION:")
    f1 = evaluation['f1_score']
    if f1 >= 0.95:
        print("  ✓ EXCELLENT - Production ready")
    elif f1 >= 0.85:
        print("  ✓ GOOD - Can deploy with human review")
    elif f1 >= 0.70:
        print("  ⚠ FAIR - Requires significant manual intervention")
    else:
        print("  ✗ POOR - Not production ready, needs parameter tuning")
    
    print("="*60 + "\n")

# Usage
# evaluation = evaluate_parsing_accuracy(results, "ground_truth.json")
# print_evaluation_report(evaluation)
```

---

## 9. Production Deployment Strategy

### 9.1 Pre-Production Checklist

```
TECHNICAL REQUIREMENTS:
□ All required permissions configured
□ API keys/credentials securely managed
□ Network connectivity verified
□ File storage quota sufficient
□ Backup and disaster recovery plan in place

TESTING & VALIDATION:
□ Parsing tested on 10+ sample diagrams
□ Accuracy metrics meet requirements (F1 > 0.85)
□ Edge cases identified and handled
□ Error scenarios tested
□ Performance benchmarks met

OPERATIONAL READINESS:
□ Monitoring & alerting configured
□ Escalation procedures documented
□ Team trained on operations
□ Runbooks created for common issues
□ Support contacts established

DATA GOVERNANCE:
□ Data classification policy applied
□ Data retention policy defined
□ Audit logging enabled
□ Access controls enforced
□ Privacy compliance verified

DOCUMENTATION:
□ Technical documentation complete
□ Process documentation created
□ Training materials prepared
□ Troubleshooting guides written
□ Change logs maintained
```

### 9.2 Deployment Architecture

```
PRODUCTION ENVIRONMENT:

┌──────────────────────────────────────────────────┐
│          CDF Production Instance                 │
├──────────────────────────────────────────────────┤
│                                                  │
│  ┌─────────────────┐     ┌──────────────────┐  │
│  │  File Storage   │     │  Asset Data      │  │
│  │  (Diagrams)     │────→│  (Hierarchy)     │  │
│  └────────┬────────┘     └──────────────────┘  │
│           │                                     │
│           ▼                                     │
│  ┌─────────────────────────────────────────┐  │
│  │  Diagram Parsing Service                │  │
│  │  - Detection Engine                     │  │
│  │  - Entity Matching                      │  │
│  │  - Annotation Creation                  │  │
│  └────────┬────────────────────────────────┘  │
│           │                                     │
│           ▼                                     │
│  ┌─────────────────┐     ┌──────────────────┐  │
│  │ Annotations     │     │  Interactive     │  │
│  │ (Results)       │────→│  Diagrams (SVG)  │  │
│  └─────────────────┘     └──────────────────┘  │
│                                                  │
└──────────────────────────────────────────────────┘

EXTERNAL INTEGRATIONS:

┌───────────────┐     ┌────────────────┐
│ Python Apps   │     │ Custom Web     │
│ (SDK)         │────→│ Applications   │
└───────────────┘     └────────────────┘
       │                       │
       └───────────┬───────────┘
                   │
                   ▼
           ┌──────────────┐
           │ CDF Instance │
           └──────────────┘
```

### 9.3 Batch Processing Pipeline

```python
import logging
from datetime import datetime
from enum import Enum

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

class DiagramProcessingPipeline:
    """Production-ready batch processing pipeline"""
    
    def __init__(self, client, config):
        self.client = client
        self.config = config
        self.results = []
        self.errors = []
    
    def run(self, diagram_external_ids, asset_root_id):
        """Execute complete pipeline"""
        
        try:
            logger.info("=" * 60)
            logger.info("Starting Diagram Parsing Pipeline")
            logger.info(f"Diagrams to process: {len(diagram_external_ids)}")
            logger.info("=" * 60)
            
            # Phase 1: Retrieve resources
            logger.info("\n[Phase 1] Retrieving diagrams and assets...")
            diagrams = self._retrieve_diagrams(diagram_external_ids)
            assets = self._retrieve_assets(asset_root_id)
            
            if not diagrams or not assets:
                logger.error("Failed to retrieve required resources")
                return False
            
            logger.info(f"✓ Retrieved {len(diagrams)} diagrams")
            logger.info(f"✓ Retrieved {len(assets)} assets")
            
            # Phase 2: Run detection
            logger.info("\n[Phase 2] Running diagram detection...")
            detect_results = self._run_detection(diagrams, assets)
            
            # Phase 3: Analyze results
            logger.info("\n[Phase 3] Analyzing results...")
            analysis = self._analyze_results(detect_results)
            
            # Phase 4: Generate report
            logger.info("\n[Phase 4] Generating report...")
            self._generate_report(analysis)
            
            logger.info("\n" + "=" * 60)
            logger.info("Pipeline completed successfully")
            logger.info("=" * 60)
            
            return True
            
        except Exception as e:
            logger.error(f"Pipeline failed: {e}", exc_info=True)
            return False
    
    def _retrieve_diagrams(self, external_ids):
        """Retrieve diagram files"""
        diagrams = []
        for ext_id in external_ids:
            try:
                file = self.client.files.retrieve(external_id=ext_id)
                diagrams.append(file)
            except Exception as e:
                logger.warning(f"Failed to retrieve {ext_id}: {e}")
                self.errors.append({"type": "retrieval", "id": ext_id, "error": str(e)})
        return diagrams
    
    def _retrieve_assets(self, root_id):
        """Retrieve asset hierarchy"""
        try:
            assets = self.client.assets.retrieve_subtree(id=root_id)
            return assets
        except Exception as e:
            logger.error(f"Failed to retrieve assets: {e}")
            self.errors.append({"type": "asset_retrieval", "error": str(e)})
            return []
    
    def _run_detection(self, diagrams, assets):
        """Run detection on all diagrams"""
        entities = [{"name": a.name, "id": a.id} for a in assets]
        
        try:
            job = self.client.diagrams.detect(
                entities=entities,
                file_ids=[d.id for d in diagrams],
                partial_match=True,
                min_tokens=2,
                configuration=self.config
            )
            
            logger.info(f"Detection job started (ID: {job.job_id})")
            job.wait_for_completion(timeout=3600)  # 1 hour timeout
            
            if job.status == "Completed":
                logger.info("✓ Detection completed successfully")
                return job.result
            else:
                raise Exception(f"Detection failed: {job.error_message}")
                
        except Exception as e:
            logger.error(f"Detection failed: {e}")
            self.errors.append({"type": "detection", "error": str(e)})
            raise
    
    def _analyze_results(self, results):
        """Analyze detection results"""
        analysis = {
            'total_files': len(results.get('items', [])),
            'total_annotations': 0,
            'matched_annotations': 0,
            'unmatched_annotations': 0,
            'by_file': []
        }
        
        for item in results.get('items', []):
            file_analysis = {
                'file_id': item.get('file_id'),
                'annotations': len(item.get('annotations', [])),
                'matched': 0,
                'unmatched': 0
            }
            
            for ann in item.get('annotations', []):
                analysis['total_annotations'] += 1
                
                if ann.get('entities'):
                    analysis['matched_annotations'] += 1
                    file_analysis['matched'] += 1
                else:
                    analysis['unmatched_annotations'] += 1
                    file_analysis['unmatched'] += 1
            
            analysis['by_file'].append(file_analysis)
        
        return analysis
    
    def _generate_report(self, analysis):
        """Generate summary report"""
        logger.info("\n" + "-" * 60)
        logger.info("PARSING RESULTS SUMMARY")
        logger.info("-" * 60)
        logger.info(f"Files processed:      {analysis['total_files']}")
        logger.info(f"Total annotations:    {analysis['total_annotations']}")
        logger.info(f"Matched:              {analysis['matched_annotations']}")
        logger.info(f"Unmatched:            {analysis['unmatched_annotations']}")
        
        if analysis['total_annotations'] > 0:
            match_rate = analysis['matched_annotations'] / analysis['total_annotations']
            logger.info(f"Match rate:           {match_rate:.1%}")
        
        if self.errors:
            logger.info(f"\nErrors encountered:   {len(self.errors)}")
            for error in self.errors[:5]:
                logger.info(f"  - {error['type']}: {error.get('error', error.get('id'))}")

# Usage in production
from cognite.client import CogniteClient
from cognite.client.data_classes.contextualization import DiagramDetectConfig

client = CogniteClient()

config = DiagramDetectConfig(
    case_sensitive=False,
    partial_match=True,
    min_fuzzy_score=0.8
)

pipeline = DiagramProcessingPipeline(client, config)

success = pipeline.run(
    diagram_external_ids=["pid:unit_a", "pid:unit_b", "pid:unit_c"],
    asset_root_id=12345
)

if success:
    logger.info("✓ All processing completed")
else:
    logger.error("✗ Processing encountered errors")
```

---

## 10. Troubleshooting & Best Practices

### 10.1 Common Issues & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| **Low Detection Accuracy** | Poor diagram quality, wrong asset names | Improve PDF quality, verify asset naming convention, adjust fuzzy score |
| **No Assets Matched** | Assets don't exist in CDF | Create missing assets before parsing, or use broader parent assets |
| **False Positives** | Over-matching similar text | Increase `min_fuzzy_score`, enable `case_sensitive`, reduce `min_tokens` |
| **Missed Tags (False Negatives)** | Too strict matching | Decrease `min_fuzzy_score`, enable `partial_match`, adjust substitutions |
| **Job Timeout** | Large files or network issues | Increase timeout value, reduce file size, check network |
| **Symbol Detection Fails** | Library doesn't contain symbols | Create custom symbol library, add symbol geometries |
| **Wrong Asset Matched** | Multiple assets with similar names | Use unique names, add external_id for matching, use shorter asset names |
| **Connection Errors** | Text boxes too far apart | Adjust `direction_weights` and `direction_delta` parameters |
| **Permission Denied** | Insufficient access | Verify user capabilities in CDF, add required permissions |
| **File Not Found** | Wrong external_id or file deleted | Verify file exists, check external_id spelling, retrieve files list |

### 10.2 Diagnostic Commands

```python
# Diagnose connectivity
try:
    version = client.api_version
    print(f"✓ CDF Connected: {version}")
except Exception as e:
    print(f"✗ Connection failed: {e}")

# Check permissions
try:
    assets = client.assets.list(limit=1)
    print(f"✓ Assets readable")
except Exception as e:
    print(f"✗ Cannot read assets: {e}")

try:
    files = client.files.list(limit=1)
    print(f"✓ Files readable")
except Exception as e:
    print(f"✗ Cannot read files: {e}")

# Verify specific resources
try:
    file = client.files.retrieve(external_id="pid:test")
    print(f"✓ File found: {file.name}")
except Exception as e:
    print(f"✗ File not found: {e}")

# List available capabilities
try:
    capabilities = client.iam.capability_list()
    print(f"✓ Available capabilities: {len(capabilities)}")
    for cap in capabilities:
        print(f"  - {cap}")
except Exception as e:
    print(f"✗ Cannot list capabilities: {e}")
```

### 10.3 Performance Optimization

**Optimize for Speed:**
```python
# Use simple config for speed
fast_config = DiagramDetectConfig(
    case_sensitive=False,
    partial_match=False,  # Faster
    min_fuzzy_score=0.9,
    remove_leading_zeros=False
)
```

**Optimize for Accuracy:**
```python
# Use detailed config for accuracy
accurate_config = DiagramDetectConfig(
    case_sensitive=True,
    partial_match=True,
    min_fuzzy_score=0.7,
    remove_leading_zeros=True,
    substitutions={"0": ["O"], "1": ["l", "I"]}
)
```

**Optimize File Handling:**
```python
# Process files in batches for better resource usage
def batch_files(file_list, batch_size=5):
    for i in range(0, len(file_list), batch_size):
        yield file_list[i:i + batch_size]

for batch in batch_files(file_ids, batch_size=10):
    job = client.diagrams.detect(
        entities=entities,
        file_ids=batch  # Process 10 at a time
    )
    # Process results before next batch
```

### 10.4 Best Practices

**DO:**
- ✅ Use external_id for reliable file identification
- ✅ Test on a small sample first
- ✅ Store ground truth data for accuracy benchmarking
- ✅ Use descriptive labels for diagrams
- ✅ Version your asset hierarchies
- ✅ Monitor job execution times
- ✅ Maintain audit logs of changes
- ✅ Document your detection parameters
- ✅ Use retry logic for network operations
- ✅ Keep credentials in environment variables

**DON'T:**
- ❌ Hardcode API keys in source code
- ❌ Process all files in one giant batch
- ❌ Ignore error messages and logs
- ❌ Change asset names after mapping
- ❌ Assume all detected results are correct
- ❌ Use overly permissive fuzzy matching
- ❌ Parse low-quality or scanned images
- ❌ Skip the evaluation phase
- ❌ Deploy without testing
- ❌ Ignore timeout warnings

---

## 11. References & Learning Resources

### 11.1 Official Documentation

- **Cognite Diagram Parsing:** https://docs.cognite.com/cdf/integration/guides/contextualization/parse_diagrams/
- **API Documentation:** https://api-docs.cognite.com/20230101/tag/Engineering-diagrams/
- **Python SDK Docs:** https://cognite-sdk-python.readthedocs-hosted.com/en/latest/contextualization.html
- **Interactive Diagrams:** https://docs.cognite.com/cdf/integration/guides/contextualization/interactive_diagrams/

### 11.2 Learning Resources

- **Cognite Academy:** https://learn.cognite.com/path/cognite-data-fusion-fundamentals/contextualization-fundamentals/
- **Contextualization Fundamentals:** https://learn.cognite.com/path/cognite-data-fusion-fundamentals/cognite-data-fusion-fundamentals-part-2/

### 11.3 Support Channels

- **Cognite Support:** https://cognite.zendesk.com/hc/en-us
- **Cognite Hub:** https://hub.cognite.com/
- **Internal Support:** Contact your CDF administrator

---

## Appendix A: Parameter Reference

### All DiagramDetectConfig Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `case_sensitive` | bool | True | Case-sensitive matching |
| `partial_match` | bool | False | Allow fuzzy/partial matches |
| `min_fuzzy_score` | float | 1.0 | Fuzzy matching strictness (0-1) |
| `remove_leading_zeros` | bool | False | Ignore leading zeros |
| `read_embedded_text` | bool | False | Use PDF text layer |
| `annotation_extract` | bool | False | Extract embedded SHX text |
| `substitutions` | dict | {} | Character substitution map |
| `direction_delta` | float | 90 | Angle threshold for text connection |
| `direction_weights` | DirectionWeights | - | Connection distance per direction |
| `connection_flags` | ConnectionFlags | - | Connection graph behavior |

### Common Search Fields

| Field | Use Case |
|-------|----------|
| `name` | Match against asset names (most common) |
| `description` | Match against asset descriptions |
| `external_id` | Match against external identifiers |
| `custom_field` | Match against custom metadata fields |

---

## Appendix B: Sample Ground Truth Template

Create a `ground_truth.json` file for evaluation:

```json
{
  "file_id": 12345,
  "file_external_id": "pid:production_unit_a",
  "test_date": "2025-11-04",
  "tested_by": "Abhay Ahirkar",
  "total_tags": 8,
  "expected_detections": [
    {
      "text": "PT-101",
      "asset_id": 1001,
      "asset_name": "Pressure Transmitter 101",
      "type": "instrument"
    },
    {
      "text": "V-203",
      "asset_id": 1002,
      "asset_name": "Valve 203",
      "type": "equipment"
    },
    {
      "text": "P-104",
      "asset_id": 1003,
      "asset_name": "Pump 104",
      "type": "equipment"
    }
  ]
}
```

---

## Appendix C: Deployment Checklist

```
PRE-DEPLOYMENT:
□ Code review completed
□ Unit tests passing
□ Integration tests passing
□ Performance tests completed
□ Security scan passed
□ Credentials are secure
□ Documentation updated

DEPLOYMENT:
□ Backup existing data
□ Deploy to staging first
□ Run smoke tests
□ Verify in staging
□ Get approval for production
□ Deploy to production
□ Monitor logs during deployment
□ Verify functionality in production

POST-DEPLOYMENT:
□ Set up monitoring/alerts
□ Document any issues
□ Train users on new workflow
□ Collect user feedback
□ Schedule retrospective
□ Plan for iteration/improvements
```

---

**Document Version History:**
- v1.0 (2025-11-04): Initial comprehensive guide

**Maintainer:** Data Operations Team  
**Last Updated:** November 4, 2025
