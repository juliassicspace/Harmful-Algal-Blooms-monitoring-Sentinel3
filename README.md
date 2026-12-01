# Satellite-Based Chlorophyll-a Validation and Machine Learning for Harmful Algal Bloom Monitoring
A reproducible Earth Observation and ML workflow for HABs monitoring, including an end-to-end framework for the validation of satellite-derived chlorophyll-a concentrations in optically complex coastal waters.

Developed as part of my Master's thesis in Space Engineering at the Universidad Carlos III de Madrid (UC3M), this project integrates Sentinel-3 OLCI Level-2 products with REPHY in-situ measurements across the French Atlantic coast, English Channel and Bay of Biscay between 2016 and 2021.

The project covers automated satellite data retrieval from the EUMETSAT Data Store, spatiotemporal matchup generation, pixel-level QC and screening, statistical validation, detailed analysis of matchup failures and seasonal data gaps, feature engineering and testing of RF and XGBoost models for bias reduction, all with the wider objective of supporting satellite-based harmful algal bloom monitoring.


Master's thesis grade: 9.1/10






## Methodology and Processing Pipeline

```mermaid
flowchart TD
    A["<b>Satellite Data</b><br/>Sentinel-3A/B OLCI L2<br/>EUMETSAT / eumdac"]
    B["<b>In-situ Data</b><br/>REPHY chlorophyll-a<br/>HPLC, Spectrophotometry, Fluorometry"]

    A --> C
    B --> C

    C["<b>Spatiotemporal Matchups</b><br/>Spatial ROI extraction<br/>Temporal matching"]

    C --> D["<b>Quality Control</b><br/>WQSF flags<br/>Pixel filtering and aggregation"]

    D --> E["<b>Satellite Product Validation</b><br/>CHL_NN vs CHL_OC4ME<br/>RMSE, MAE, bias"]

    E --> F["<b>Feature Engineering</b><br/>Spectral bands and band ratios<br/>Seasonality and acquisition geometry"]

    F --> G["<b>Machine Learning</b><br/>Random Forest and XGBoost<br/>Hyperparameter optimisation"]

    G --> H["<b>Evaluation and Scientific Findings</b><br/>Model performance<br/>Implications for HAB monitoring"]

    classDef satellite fill:#dbeafe,stroke:#3278ba,color:#1e3a5f
    classDef insitu fill:#d1fae5,stroke:#169b87,color:#064e3b
    classDef processing fill:#f1f5f9,stroke:#64748b,color:#334155
    classDef quality fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef validation fill:#dbeafe,stroke:#3278ba,color:#1e3a5f
    classDef ml fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    classDef results fill:#d1fae5,stroke:#169b87,color:#064e3b

    class A satellite
    class B insitu
    class C processing
    class D quality
    class E validation
    class F,G ml
    class H results
```
