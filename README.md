# Fishwife Tinned Seafood Product Analysis

## Overview

A visual product analysis of Fishwife Tinned Seafood Co., one of the 
fastest-growing brands in the premium tinned fish market. This project 
explores Fishwife's product strategy, pricing, nutritional value, 
sourcing geography, and catalog growth through an interactive Tableau dashboard.

**Tools:** Tableau Desktop, Google Sheets | 
**Data collected:** June 2026 directly from fishwife.us

---

## About Fishwife

Fishwife is a Los Angeles-based tinned seafood brand founded in 2020, 
known for its colorful branding, chef collaborations, and commitment to 
sustainably sourced fish. The brand has grown rapidly from a single salmon 
product to a diverse catalog spanning 7 seafood categories.

---

## Dataset

Data was manually collected from fishwife.us in June 2026 across 16 active 
and sold-out products. Fields collected:

| Field | Description |
|-------|-------------|
| Product | Full product name |
| Category | Seafood type (Salmon, Tuna, Trout, etc.) |
| Protein_g | Grams of protein per serving |
| Price_USD | Price per tin in USD |
| Launch_Year | Year the product was added to the catalog |
| Flavor_Type | Flavor profile (Original, Spicy, Citrus, etc.) |
| Country_Source | Country where the fish is sourced |
| Collaboration | Whether the product is a brand collaboration (Yes/No) |
| Sold_Out | Current availability status (Yes/No) |
| Customer_Rating | Average rating out of 5.0 from the Fishwife website |

---

## Dashboard

![Fishwife Product Analysis Dashboard](fishwife_dashboard.png)

The dashboard consists of four panels:

**Product Launch Timeline** — Shows how Fishwife's catalog has grown 
year over year, from a single product in 2021 to 16 SKUs by 2026. 
Growth accelerated in 2023–2024 with the introduction of Tuna and 
Sardine lines.

**Products by Category** — Tuna is Fishwife's largest category with 
4 SKUs, followed by Salmon and Trout with 3 each. Anchovies and Mackerel 
are single-SKU categories — notably, both are currently sold out, 
suggesting unmet demand.

**Price vs Protein** — Scatter plot mapping each product's protein 
content against its price. Albacore Tuna products offer the best 
nutritional value per dollar at 17–19g protein for $10.66. Salmon 
products deliver the highest protein (19g) but span the widest price 
range ($11–$13.33), reflecting premium positioning through specialty 
sourcing and collaborations.

**Source Country Map** — Fishwife sources from 6 countries across 
4 continents: Denmark and Norway (Salmon/Trout), Spain (Tuna/Sardines/
Anchovies), South Africa (Tuna), Chile (Mussels), and USA (collaboration 
products). The USA dot is the largest, representing the highest-priced 
product in the line — the Fly By Jing collaboration salmon at $13.33.

---

## Key Findings

**Product Strategy**
- Fishwife's catalog is anchored in Tuna (4 SKUs) and Salmon (3 SKUs), 
  which together represent 44% of the product line
- Anchovies and Mackerel are single-SKU category tests — both currently 
  sold out, indicating strong demand that hasn't been met with expanded 
  offerings
- The brand launched its first product in 2021 and has averaged 
  3–4 new products per year since

**Pricing & Value**
- Price range is tight: $9.00–$13.33, keeping the brand accessible 
  while maintaining a premium feel
- Collaboration products command the highest prices — the Fly By Jing 
  salmon at $13.33 is the most expensive SKU in the line
- Albacore Tuna offers the best protein-per-dollar value across the 
  entire catalog

**Quality & Availability**
- Customer ratings are uniformly high: 4.8–5.0 across all 16 products, 
  suggesting extremely strong brand loyalty and product satisfaction
- 4 of 16 products (25%) are currently sold out, indicating demand 
  consistently outpaces supply in certain categories

**Sourcing**
- Fishwife sources from 6 countries across 4 continents, reflecting 
  a commitment to category-appropriate sourcing (Spanish sardines, 
  Norwegian salmon, Chilean mussels)
- Collaboration products are exclusively USA-sourced

---

## Limitations

- **Small dataset** — 16 products is a complete catalog snapshot but 
  limits statistical analysis
- **Single point in time** — data reflects June 2026 only; prices, 
  ratings, and availability change frequently
- **Self-reported ratings** — customer ratings are pulled from the 
  brand's own website, which may not reflect independent review platforms
- **No sales volume data** — sold out status is used as a proxy for 
  demand but doesn't capture actual units sold

---

## Next Steps

- Track product launches and sold-out status over time to build a 
  longitudinal dataset
- Compare Fishwife's pricing and positioning against competitors 
  (Patagonia Provisions, Scout, Ortiz)
- Incorporate nutritional data beyond protein (sodium, omega-3s, 
  calories) for a fuller health value analysis

---

*Data collected June 2026 from fishwife.us*
*Part of a retail and brand analytics portfolio.*
*See also: [Madewell Denim Inventory Management](https://github.com/sadiegberg/madewell-inventory-analysis) | 
[Lime Scooter Demand Analysis](https://github.com/sadiegberg/Lime-Scooter-Analysis)*
