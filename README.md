# Dig Data: Excavation in Datasets
### Spatio-Temporal and Civilizational Bias Analysis in Global Digital Archaeological Archives
**Big Data Analytics (BDA) Course Project** | *School of Engineering and Technology, BML Munjal University*

---

## 👥 Authors
* **Mehul Dubey** (Roll No. 230671)
* **Chirag** (Roll No. 23042)
* **Hurshvardhan Rao** (Roll No. 230646)

**Instructor:** Dr. Meenakshi Malik  
**Academic Institution:** BML Munjal University, Gurugram, Haryana, India (122413)

---

## 📖 Project Overview
Digital archaeology increasingly relies on open-access repositories to analyze long-term, global patterns of human material culture. However, digital archives are not neutral repositories; they are shaped by historical, institutional, and geographical research priorities. 

**"Dig Data: Excavation in Datasets"** is a Big Data Analytics project that harmonizes, cleans, and analyzes over **100,000 artifact records** integrated from **Open Context** and **Wikidata**. The project focuses on conducting exploratory data analysis (EDA), geospatial mapping, Kernel Density Estimation (KDE), and regional segmentation. Through this pipeline, we quantitatively expose the profound **spatial, temporal, and categorical biases** inherent in digital archives, reflecting colonial research legacies and Global North-South funding disparities rather than actual archaeological reality.

---

## 🎯 Objectives
* **Harmonize Heterogeneous Data**: Build a reproducible pipeline to integrate disparate archaeological datasets from Open Context and Wikidata while preserving source provenance.
* **Data Quality Engineering**: Implement rigorous deduplication, missingness filtering, coordinate validation, and schema standardization.
* **Temporal Normalization**: Parse and standardize mixed-format archaeological dates (BCE/CE string representations) into a unified numeric timeline.
* **Geospatial & Spatio-Temporal Mapping**: Identify geographical coordinates, validate coordinates against WKT Point standards, and segment records hierarchically by country and continent.
* **Kernel Density Estimation (KDE)**: Construct probability density curves to visualize human occupational indicators and digitization intensity across centuries.
* **Civilizational and Bias Quantification**: Map dominant archaeological periods to historical civilizations (e.g., Roman, Han Dynasty, Hittite) and evaluate geographic representation disparities.

---

## 📊 Dataset Description
The combined dataset merges **13 raw CSV sources** from Open Context with structured queries from Wikidata. After clean-up and deduplication, the dataset contains **118,029 unique artifact records** with valid geospatial coordinates.

### Key Fields & Features
| Field Name | Description | Data Type | Source |
| :--- | :--- | :--- | :--- |
| `item_label` | Identifier name of the artifact (e.g., Bone ID: 1, Sherd Group) | String | Open Context / Wikidata |
| `uri` / `citation_uri` | Web link for unique record provenance tracking | String | Open Context / Wikidata |
| `project` | Name of the archaeological project (e.g., Zooarchaeology of Karain Cave B) | String | Open Context |
| `context` | Continental classification (e.g., Asia, Europe, Americas) | String | Open Context |
| `context_[2]` / `context_[3]` | Country and localized region site coordinates | String | Open Context |
| `latitude_(wgs_84)` | Latitude coordinates in decimal degrees (WGS84) | Float | Open Context / Wikidata |
| `longitude_(wgs_84)` | Longitude coordinates in decimal degrees (WGS84) | Float | Open Context / Wikidata |
| `early_bce/ce` | Start year of the artifact's historical period range | String / Numeric | Open Context |
| `late_bce/ce` | End year of the artifact's historical period range | String / Numeric | Open Context |
| `year` | Cleaned, parsed, and unified numerical year (calculated mid-year) | Integer | Engineered |
| `item_category` | Classification of artifact (e.g., Bone, Sherd, Glass, Coin) | String | Open Context / Wikidata |
| `heritage_status` | Status from Wikidata (e.g., World Heritage Site) | String | Wikidata |

---

## 🗂️ Project Structure
The repository is organized as follows:
```directory
├── Code files/
│   ├── Preprocessing+EDA(1).ipynb    # Data ingestion, normalization, and Wikidata integration
│   ├── KDE(2).ipynb                  # Temporal modeling using Kernel Density Estimation
│   └── Analysis(regions)(3).ipynb     # Geospatial visualizations, civilization mapping, and bias analysis
├── BDA_Final.docx                     # Complete final academic project report
└── README.md                          # Repository documentation (this file)
```

---

## 🛠️ Data Preprocessing Pipeline
The preprocessing notebook ([Preprocessing+EDA(1).ipynb](file:///c:/D-drive Data/College_Projects/BDA_mehul_chirag_hursh/Code files/Preprocessing+EDA(1).ipynb)) executes a multi-step cleaning protocol to prepare the raw data for statistical modeling:

1. **Ingestion & Concatenation**: Ingests 13 separate CSV sources from Open Context and tracks file origins via `source_file` columns.
2. **Schema Standardization**: Converts column headers to lowercase, strips trailing whitespaces, and replaces spaces with underscores.
3. **Sparse Columns Filtration**: Calculates the missingness ratio for all features; columns containing more than **99% null values** are removed.
4. **Deduplication**: Removes exact duplicates based on unique `uri` identifiers, shrinking the active records from ~177K to 118,029.
5. **Coordinate Validation**: Extracts spatial coordinates from Wikidata WKT strings (`Point(long lat)`) and aligns them with Open Context coordinate features.
6. **Temporal Normalization**:
   - Parses the object/string field `early_bce/ce`.
   - Handles range representations (e.g., splits hyphens, handles negative numbers for BCE, and maps floats).
   - Drop rows without valid temporal markers, producing a clean, numeric `year` column.

---

## 🔍 Exploratory Data Analysis (EDA)
The initial analysis focuses on understanding material representation and cataloging practices:
* **Material Culture Bias**: A word count and category frequency analysis reveals that **inorganic/durable materials** dominate the record. The terms `"Bone"` (e.g., "Bone ID: 1", "Bone ID: 2") and `"Sherd"` (pottery fragments) are the most frequent labels. Organics (wood, leather, textiles) are almost completely absent due to natural preservation biases.
* **Excavation Terminology**: Frequent labels like "Locus", "Finds Bag", and "Sherd Group" reflect bulk cataloging habits rather than individual digitization, indicating that database density does not map directly to distinct objects.
* **Geospatial Outlier Scans**: Initial scatter plotting of coordinate features verifies that data points exist globally but cluster tightly in specific cultural corridors.

---

## 📈 KDE Analysis (Kernel Density Estimation)
The KDE notebook ([KDE(2).ipynb](file:///c:/D-drive Data/College_Projects/BDA_mehul_chirag_hursh/Code files/KDE(2).ipynb)) examines the temporal distribution of archaeological data. Because outliers span up to 698,000 years, the data was clipped to the range **-1000 BCE to 2000 CE** for standard density representation.

### Temporal Density Curves
* **Smoothing Density**: A rolling-average smoothing (5-century window) and KDE curve reveal two massive peaks in documentation:
  1. **Classical Antiquity Peak (-2000 to 0 BCE/CE)**: Corresponds with the height of Mediterranean and East Asian Classical empires.
  2. **Modern Peak (1500 to 2000 CE)**: Corresponds to European colonization and the industrial age.
* **Historical Event Alignment**:
  * Density rises during the **Rise of the Maurya Empire** (~322–185 BCE) and the **Spread of the Roman Empire** (~27 BCE – 476 CE).
  * Stable densities are noted during the **Rise of Islam** and the **Mongol Empire** (1200–1300 CE).
  * The modern peak is heavily driven by the onset of systematic archaeological science and excavation cataloging by Western institutions, meaning the spike represents **documentation intensity** rather than a denser historical reality.

---

## 🗺️ Regional Analysis
The regional notebook ([Analysis(regions)(3).ipynb](file:///c:/D-drive Data/College_Projects/BDA_mehul_chirag_hursh/Code files/Analysis(regions)(3).ipynb)) links the spatial coordinates to geographical borders and historical contexts:

### Spatio-Temporal Geographical Disparities
Geospatial maps generated using `geopandas` and `naturalearth` boundary vector data reveal a stark **spatial bias**:
* **Asia** represents **75.9% (89,671 artifacts)** of the database.
* **The Americas** represents **14% (16,530 artifacts)**, dominated by the United States.
* **Europe** represents **8.1% (9,579 artifacts)**.
* **Africa** represents **2% (2,334 artifacts)**, despite hosting the cradle of humanity and monumental Pharaonic/Nubian histories.
* **Oceania** represents **0.2% (247 artifacts)**.

### Dominant Archaeological Periods & Civilizations by Country
To contextualize this, countries were mapped to their dominant periods and contemporaneous empires:

| Country | Dominant Period | Artifact Count | Major Associated Civilizations / Empires |
| :--- | :--- | :--- | :--- |
| **Turkey** | Prehistoric | 28,687 | Anatolian hunter-gatherers, Hittite, Byzantine, Ottoman |
| **China** | Classical | 15,002 | Han Dynasty, Tang Dynasty, Ming Dynasty, Qing Dynasty |
| **United States** | Modern | 11,363 | Indigenous cultures, Colonial America, Industrial Era |
| **Israel** | Classical | 9,711 | Ancient Israelite, Roman Province, Byzantine |
| **Cyprus** | Classical | 4,896 | Hellenistic, Roman, Byzantine Empire |
| **Sudan** | Bronze Age | 1,896 | Kingdom of Kush, Nubian kingdoms |
| **Jordan** | Classical | 1,026 | Nabataeans, Roman Arabia, Byzantine |
| **Italy** | Classical | 542 | Roman Republic, Roman Empire, Etruscan |
| **Ecuador** | Bronze Age | 403 | Valdivia culture, Moche, Inca Empire |

---

## 💡 Key Insights
1. **Institutional Representation Bias**: Just three countries—**Turkey, China, and the United States**—account for **61% of all artifacts** in the global database. This is a reflection of where research funding, digitization infrastructure, and administrative priorities are concentrated.
2. **Invisible Civilizations**: Global empires of significant historical scale, such as the **Inca Empire** (underrepresented in South American records) and the **African Kingdoms** (Nubia, Kush, Aksum, Great Zimbabwe), are nearly invisible in digital archives.
3. **Colonial & Linguistic Legacies**: Underrepresentation in the Global South is exacerbated by **English-centric database models** that exclude Spanish- or local-language archaeological literature, as well as colonial-era excavation habits where findings were exported without domestic digital cataloging.
4. **FAIR Principles Gaps**: While open repositories make big data accessible, they inherit systemic historical skew. Computational models trained on these datasets risk perpetuating the bias, making underrepresented histories even more invisible.

---

## 💻 Technologies Used
* **Language**: Python 3.10+
* **Data Manipulation**: `pandas`, `numpy`
* **Geospatial Processing**: `geopandas`, `shapely`
* **Static Visualizations**: `matplotlib`, `seaborn`
* **Interactive Visualizations**: `plotly`
* **Runtime Environment**: `Jupyter Notebook`

---

## 🚀 How to Run the Notebooks

### 1. Prerequisites
Ensure you have Python installed. Install all the required analytical and geospatial packages:
```bash
pip install pandas numpy geopandas matplotlib seaborn plotly notebook shapely
```
*Note for Windows users: If you encounter issues installing `geopandas` or `shapely`, we recommend installing them via conda:*
```bash
conda install -c conda-forge geopandas
```

### 2. Execution Order
To reproduce the cleaning pipeline and results, run the notebooks in the following order:
1. **`Code files/Preprocessing+EDA(1).ipynb`**: Ingests raw CSVs, cleans headers, standardizes temporal data, merges with Wikidata, and outputs `output_data/processed_dataset.csv`.
2. **`Code files/KDE(2).ipynb`**: Loads the processed CSV and runs the Kernel Density Estimation temporal histograms.
3. **`Code files/Analysis(regions)(3).ipynb`**: Runs the geospatial projections, civilization mapping, and regional statistics.

---

## 🔮 Future Improvements
* **Semantic Web Ontologies**: Map the merged dataset schema directly to the **CIDOC-CRM** (Conceptual Reference Model) for advanced heritage interoperability.
* **Multilingual Metadata Expansion**: Integrate translation models to scrape and ingest non-English archaeological databases (e.g., Spanish and Chinese excavation records).
* **Predictive Spatial Modeling**: Apply Machine Learning clustering to predict undiscovered/undocumented archaeological hotspots based on existing spatial-temporal attributes.

---

## 👨‍💻 Authors & Course Information
This project was completed as part of the **Big Data Analytics (B.Tech Computer Science Engineering)** course curriculum at **BML Munjal University**.

* **Course**: Big Data Analytics (BDA)
* **Under the Guidance of**: Dr. Meenakshi Malik
* **Authors**: Mehul Dubey, Chirag, Hurshvardhan Rao
* **Term**: B.Tech CSE (2026)
