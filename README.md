# Renewable Energy 2019 Dashboard (Excel)
![Dashboard](R_Energy.png)

## Introduction
This dashboard shows the breakdown and performance of renewable energy consumption and investments.

**Tools used:** Microsoft Excel (charts, map chart, slicers, hyperlinks, VBA macros)

**_Disclaimer:_** I worked on the visualization only. The data had already been analysed with pivot tables.
The workbook and data come from the *Excel Skills for Business* course by Macquarie University.

## Data Visualization
- The top-left chart shows how renewable energy has grown over the years.
- The map chart on the top right shows where renewable energy was used by region in 2019:
  1. Slicers make the dashboard interactive, so users can select part of the data.
  2. Users can select a continent on the map to zoom in and explore it.
  3. The map has a hyperlink to a **Drilldown** page with more detail.
  4. The drilldown page shows the top five countries by capacity, and renewable vs non-renewable generation from 2000 to 2017.
  5. It also compares solar, geothermal and wind energy from 2007 to 2017.
- The doughnut charts show electricity capacity (MW) in 2000, 2014 and 2019.
- The bottom-left chart shows total global energy consumption (in thousands) from 1965 to 2017, broken down into wind, solar, hydropower, traditional biofuels and other energy.
- The bottom-middle chart shows the top five countries that invested in renewable energy, and how much (in millions), for the years chosen in the slicer (2013 to 2017).
- The bottom-right chart shows the number of renewable energy jobs from 2013 to 2018.

## Insights
1. The use of renewable energy has grown a lot over the years.
2. Asia was the largest consumer of renewable energy in 2019, with 5,876,348 MW of capacity.
3. Africa was the smallest consumer in 2019, with 70,187 MW of capacity.
4. Solar energy became the most used from the end of 2009 and has kept growing since.
5. Brazil was in the top five investing countries every year from 2013 to 2017.
6. Nigeria invested the most in 2017 ($4,961.00 million), beating Argentina's 2014 investment ($4,402.00 million).
7. Solar energy provided the most renewable energy jobs from 2013 to 2018, and wind energy the fewest.

## How to open it
Download the `.xlsm` file and open it in Microsoft Excel. It contains macros, so Excel will show a security bar:
click **Enable Content** to use the refresh button. The refresh button updates the dashboard when more data is added.
