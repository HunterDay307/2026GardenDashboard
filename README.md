# 2026GardenDashboard
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
Interactive Power BI dashboard integrating plant inventory, weather data, and gardening APIs

## Technical Implementation

### API Integration
- Constructed REST API requests using API documentation
- Applied geographic, taxonomic, date, and data quality
  parameters to filter regional plant observations
- Selected specific response fields to customize datasets

### Power Query and Data Transformation
- Parsed JSON responses into structured tables
- Converted lists into tables and expanded nested records
- Assigned appropriate data types
- Split geographic coordinates into latitude and longitude
- Renamed and organized columns for analytical reporting

### Data Modeling
- Established relationships between related datasets
- Utilized unique identifiers for record identification
- Implemented drill-through functionality for plant profiles

### Data Visualization
- Developed interactive Power BI reports
- Aggregated plant observation frequencies
- Implemented geographic mapping using ArcGIS
- Designed mobile-friendly report layouts

### Current Limitations
- Regional observations are limited to a single API response
- Observation frequency does not necessarily reflect
  actual plant abundance
- Weather and Growstuff visualizations are under development

### Planned Enhancements
- Automated API pagination using Power Query M
- Seasonal biodiversity and planting trend analysis
- Integration of USDA plant hardiness zone data
- Predictive garden yield analysis
