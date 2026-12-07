# OakNest Furniture - Site Migration Practice

This repository holds two linked copies of **OakNest Furniture** (a fictional furniture store) created to test and audit SEO site migration redirects.

## Live Site Links
- **Main Index Page:** https://86usmannazar-seo.github.io/oaknest-furniture/
- **Original Clean Site (40 Pages):** https://86usmannazar-seo.github.io/oaknest-furniture/clean/
- **Migrated Site Copy (With Redirects):** https://86usmannazar-seo.github.io/oaknest-furniture/migrated/

## Site Structure (40 Pages)
- **Homepage:** 1 page (`/`)
- **Categories:** 5 pages (`/sofas/`, `/beds/`, `/dining-tables/`, `/office-chairs/`, `/wardrobes/`)
- **Products:** 28 product pages across the 5 furniture categories
- **Blog Posts:** 6 furniture care and buying guide articles

## URL Pattern Comparison
- **Old Clean URLs:** `/sofas/linen-fabric-3-seater-sofa/`
- **New Migrated URLs:** `/products/p-101-linen-sofa/`

## Simulated Migration Redirects Included
1. **3 Redirect Chains:**
   - Chain 1: `/migrated/old-sofa-sale/` -> `/migrated/sofas-promo/` -> `/migrated/shop/living-room/sofas-v2/`
   - Chain 2: `/migrated/beds-clearance/` -> `/migrated/bedroom-deals/` -> `/migrated/shop/bedroom/beds-collection/`
   - Chain 3: `/migrated/desk-chairs/` -> `/migrated/office-seating/` -> `/migrated/shop/workspace/chairs/`
2. **1 Redirect Loop:**
   - Loop: `/migrated/custom-orders/` <-> `/migrated/bespoke-furniture/`
3. **2 Homepage Redirects:**
   - Redirect 1: `/migrated/old-catalog-2024/` -> `/migrated/`
   - Redirect 2: `/migrated/seasonal-offers/` -> `/migrated/`
