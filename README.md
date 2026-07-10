# Urban-Heat-Island (UHI)
## This repository explains the concept of Urban Heat Islands (UHI) and provides a Google Colab notebook utilizing Google Earth Engine (GEE) to visualize UHI patterns over Riyadh, Saudi Arabia. It features interactive mapping using Landsat 8 and MODIS datasets, alongside statistical analysis of the thermal data.

## Problem Statement:
### What does 'Urban Heat Island' mean ?
It is a climate phenomenon where urban areas experience significantly higher temperatures than their surrounding rural or natural environments.
### Types of UHI:
- Surface Urban Heat Island (SUHI): Identified through land surface temperature measurements, often using thermal infrared remote sensing.
- Atmospheric Urban Heat Island (AUHI): Refer to warmer air temperatures in urban areas compared to surrounding rural regions. They are measured at or near the surface.
### Causes:
- Albedo and infarstructre.
- Reduced vegetation.
- Anthropoganic Heat.
- Urban Geomtry.
- Weather.
- Geography.
### Why is it a problem ? 
- health Issues, specifically heat stroke and respiratory difficulties.
- Increased demand for cooling, placing pressure on enery resources and thus higher air pollutants.
- Water Quality Degregation.
- And many more!!
### How to mesure ? 
While measuring via in-situ sensors is ideal, limitations in spatial and temporal scalability necessitate the use of satellite thermal infrared sensors. 

### Case Study: UHI in Riyadh, KSA.
The city had a daytime surface urban cool island (SUCI) and a SUHI at night. 
![2025 UHI Index Intensity Day](Images/map_layers/2025%20UHI%20Index%20Intensity%20Day.jpg)
but human thermal comfort at the street level can still be low due to high solar radiation trapped within unshaded asphalt streets, which creates an incredibly high radiant temperature, forcing extreme heat stress on pedestrians despite what the cooler satellite pixel says.

At night, the thermal relationship between the city and the desert completely reverses, revealing the true Urban Heat Island footprint.
![LST by Surface Type (Daytime vs. Nighttime)](Images/Plots/LST%20by%20Surface%20Type%20(Daytime%20vs.%20Nighttime).jpg)
The surrounding desert soils cool rapidly due to low thermal inertia. Meanwhile, Riyadh’s dense urban core retains a massive thermal load.

