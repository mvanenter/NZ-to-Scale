# NZ to Scale

How many times would Aotearoa New Zealand fit into Australia by area? **About 28.44 times.** Drag New Zealand across the world to see how the answer changes in 193 other countries.

[![Full-screen view of the Equal Earth map with New Zealand in coral over Australia, showing the 28.44× area comparison](images/nz-world-map.png)](images/nz-world-map.png)

[View the full-resolution screenshot](images/nz-world-map.png)

## Try the map

Download the project, extract the ZIP and open [index.html](index.html) in a browser. The map runs offline. All boundaries, area figures and scripts are embedded in the HTML.

1. Select a country on the world map or drag the coral outline over it. Try moving from Australia to South Africa.
2. Choose **Zoom to country** to inspect the coastline. Drag the ocean to pan and use **Whole world** to return.
3. Choose **Compare outlines** to rotate one shape over the other at a shared scale. **Swap direction** reverses the ratio.
4. In **Explore the world**, sort by **Closest in size** to find countries with nearly the same area as New Zealand.

## What the comparison measures

The figures use reported total areas. For Australia, 7,692,024 km² divided by New Zealand’s 270,467 km² gives 28.44. That tells you how much area the countries cover. How many intact outlines could fit without overlapping is a separate geometric question.

The world view uses the Equal Earth projection. As you drag, the map rotates New Zealand’s coordinates on a sphere and projects them again at the new location. This preserves area while allowing the displayed shape to change with latitude.

The detail view uses a locally centred Lambert azimuthal equal-area projection for each country. It scales the generalised outlines to the reported areas. Some distant islands are omitted, and very small or scattered islands are approximate. Published totals can differ depending on how sources treat water and territories.

## Data and credits

- [Natural Earth](https://www.naturalearthdata.com/) boundaries at 1:50 million via [world-atlas](https://github.com/topojson/world-atlas).
- [world-countries](https://github.com/mledoze/countries) provides country names, areas and the Tuvalu boundary. The adapted comparison database is available under [ODbL 1.0](ODbL.txt). Select **How it works → Download comparison data** to save it as JSON.
- [D3 Geo](https://github.com/d3/d3-geo) handles projection and spherical rotation. [TopoJSON Client](https://github.com/topojson/topojson-client) decodes the world boundaries. Software licence notices are included in **How it works**.

## Hosting

The site can be served directly from the repository root with GitHub Pages. No build command, API key or tile service is required.

**Melanie van Enter** · GIS and cartography · Aotearoa New Zealand
