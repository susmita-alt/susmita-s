# Assignment 8 and Assignment 9: Project Plan

## Patterns and Associations in Adult Obesity: A County-Level Analysis of Texas

Course: EPPS6356 – Data Visualization

### 1. Question

How does adult obesity prevalence vary across Texas counties, and what associations exist between obesity, other chronic health conditions, and demographic and socioeconomic characteristics?

The dashboard is intended for public health researchers, policymakers, and community planners interested in understanding county-level health disparities and population patterns.

### 2. Data

The project uses county-level data from CDC PLACES and the U.S. Census Bureau's American Community Survey (ACS).

- **CDC PLACES:** Adult obesity, diabetes, high blood pressure, and high cholesterol prevalence. Source: https://www.cdc.gov/places/
- **ACS 5-year estimates:** County population for 2022–2024 and selected socioeconomic characteristics from the 2024 ACS. Source: https://api.census.gov/data.html

The unit of observation is a Texas county for a given year. The population dataset covers 254 counties from 2022 through 2024. Key variables include county GEOID, county name, year, total population, adult obesity prevalence, and selected health and socioeconomic indicators.

### 3. Charts

1. **Line chart — Abela #1 (Comparison):** Shows population change in a selected Texas county from 2022 to 2024.
2. **Horizontal bar chart — Abela #1 (Comparison):** Compares the 10 most populous Texas counties in 2024.
3. **Scatterplot — Abela #2 (Relationship):** Examines the association between county populations in 2022 and 2024, with each point representing one county.

### 4. Interaction

Users can select a county from a dropdown to examine its population trend and compare county populations using the bar chart and scatterplot. Interactive tooltips provide county names and values, while Plotly controls allow zooming and exploration.

5. Deployment

The project website will be rendered using Quarto through RStudio and published on GitHub Pages. The website will include the project dashboard, static mapping exercises, project plan, and links to the source files. The static pages will be generated as HTML files using Quarto.
---

# Assignment 9: Mapping Your Data

### 6. Geographic Units, Boundaries, and Join Key

The mapping analysis uses Texas counties as the geographic units. The population dataset contains estimates for 254 Texas counties from 2022 through 2024.

County boundary geometries will be obtained from the U.S. Census Bureau's TIGER 2024 County Boundary files. The population dataset (`county_population_history.csv`) will be joined to the county boundaries using the five-digit county GEOID. GEOID will be stored as a character variable to preserve its formatting and ensure accurate matching.

The join will be checked using anti-joins to identify any counties without matching population records or population records without corresponding county boundaries.

### 7. Variables and Measurement

Two population variables will be used for the mapping exercises:

- **Population percentage change (2022–2024):** Calculated as the percentage difference between the 2022 and 2024 county population estimates. This is a relative measure expressed as a percentage. It will be used for the choropleth and classification comparison maps.
- **Total population (2024):** The estimated number of people living in each county in 2024. This is a count variable and will be represented using proportional symbols, with circle area corresponding to population size.

The percentage-change variable will allow comparisons of relative population growth across counties, while the 2024 population count will show differences in the total population represented by each county.

### 8. Coordinate Reference System and Map Format

The projection comparison will use three coordinate reference systems:

- **EPSG:4326:** Geographic coordinates using latitude and longitude.
- **EPSG:3857:** Web Mercator, commonly used for web mapping.
- **EPSG:5070:** NAD83 / Conus Albers Equal Area.

EPSG:5070 will be preferred for the static thematic maps because it preserves area relationships and is appropriate for comparing geographic units. The interactive Leaflet map will use EPSG:4326 because Leaflet displays geographic data in longitude and latitude coordinates.

Static maps will be produced using `sf` and `ggplot2`, while the interactive map will use `sf` and `leaflet`.

### 9. Mapping Exercises and Classification

The static mapping exercises will include:

1. Joining the Texas county population data with Census county boundaries using GEOID and checking unmatched records.
2. Comparing the appearance of maps in EPSG:4326, EPSG:3857, and EPSG:5070.
3. Creating a choropleth map of population percentage change between 2022 and 2024.
4. Comparing Equal Interval, Quantile, and Jenks Natural Breaks classifications using the same population percentage-change variable.
5. Creating a proportional symbol map of total county population in 2024, with symbols positioned within county boundaries using `st_point_on_surface()`.

The classification comparison will demonstrate how different classification methods affect the distribution of counties across map classes and the resulting visual interpretation.

### 10. Planned Interactions

The interactive Texas county map will allow users to:

- Select a population year (2022, 2023, or 2024).
- Change the map classification between Quantile and Continuous.
- View county names and population values through map labels and popups.
- Examine the number of counties represented and the median county population through updating value boxes.
- View a companion bar chart showing the ten most populous counties for the selected year.

The map, value boxes, and companion chart will update when the population year changes. These interactions will help users explore differences in population distribution across Texas counties and over time.

### 11. Deployment and Project Structure

The existing Assignment 8 Quarto dashboard will be extended to include the interactive Texas county map. The static mapping exercises will be presented separately in maps.qmd as part of the project website.
The project will contain:

- `Texas_County_Dashboard.qmd` — Existing population dashboard extended with the interactive county map.
- `maps.qmd` — Static mapping exercises for Assignment 9.
- `PLAN.md` — Project plan and mapping methodology.
- `county_population_history.csv` — County population data.
- Supporting source files and reproducible data preparation code.
The website will be rendered using Quarto through RStudio and published on GitHub Pages. The static mapping pages will be available through the website. The interactive Shiny dashboard will be deployed separately using Posit Connect Cloud, and an embedded version and direct link will be provided on the website.