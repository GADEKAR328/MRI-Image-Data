```mermaid
flowchart TD

A[🧠 MRI Brain Scan Images<br>36,000+ Images] --> B[🐍 Python Processing in Spyder]

B --> C[📊 Feature Extraction]
C --> C1[Mean Pixel Intensity]
C --> C2[Standard Deviation]
C --> C3[Entropy Analysis]
C --> C4[Edge Density Detection]

C --> D[📄 Export to CSV Dataset]

E[🖼️ MRI Sample Images] --> F[☁️ Upload to GitHub]
F --> G[🔗 Generate Raw Image URLs]

D --> H[📋 Merge Features + Image URLs]

G --> H

H --> I[📈 Import Data into Power BI]

I --> J[🖼️ MRI Image Visualization Table]
I --> K[📊 KPI Cards]
I --> L[📉 Analytical Charts]
I --> M[🎛️ Dynamic Filters & Slicers]

J --> N[🧠 Alzheimer's Disease Dashboard]
K --> N
L --> N
M --> N

N --> O[✅ Interactive Healthcare Insights]
```
