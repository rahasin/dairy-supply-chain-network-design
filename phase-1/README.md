# Phase 1 – Domestic Dairy Distribution Network Design

## 1. Project Overview

The first phase focuses on designing and evaluating a domestic distribution network for a dairy company aiming to supply three processed dairy products to 30 major cities across Iran over a 45-day planning horizon.

The network design considers alternative distribution center configurations and evaluates their economic performance and demand coverage.

## 2. Problem Description

The project considers three products:
- Milk
- Breakfast cheese
- Low-fat yogurt

Two distribution network strategies are evaluated:

1. Establishing eight distribution centers across the country.
2. Establishing distribution centers such that every demand location is within a 200 km radius of at least one distribution center.

## Network Visualization

### Strategy 1 – Eight Distribution Centers

![Strategy 1 Network](images/strategy-1-network.png)

### Strategy 2 – 200 km Demand Coverage

![Strategy 2 Network](images/strategy-2-network.png)

## 3. Methodology

The supply chain network was configured and analyzed using AnyLogistix.

The analysis involved:
- Entering demand locations and product demand parameters.
- Configuring the distribution network and facility locations.
- Modeling the two alternative distribution strategies.
- Executing the corresponding scenarios and extracting their outputs.
- Evaluating transportation and facility establishment costs.
- Analyzing demand coverage at different distances from distribution centers.

## 4. Analysis and Deliverables

The phase includes:
- Economic comparison of the two distribution strategies.
- Demand coverage analysis at different distance thresholds.
- Distribution center location analysis.
- Product flow analysis between distribution centers and demand locations.
- Investigation of advanced distribution center locations.

Detailed analytical calculations and software outputs are provided in the `results/` and `models/` directories.

## 5. Individual Contributions

My contributions to this phase included:
- Entering network data, demand parameters, and supply chain relationships into AnyLogistix.
- Configuring and executing the alternative distribution strategy scenarios.
- Extracting the corresponding software outputs.
- Conducting the economic comparison of the two strategies.
- Analyzing demand coverage at different distances from distribution centers.

## 6. Key Findings

The economic evaluation of the two distribution strategies resulted in the following findings:

| Metric | Strategy 1 | Strategy 2 |
|---|---:|---:|
| Transportation Cost | 45,461,039.89 | 21,179,483.14 |
| Distribution Center Establishment Cost | 16,000,000 | 20,000,000 |
| Total Cost | 61,461,039.89 | 41,179,483.14 |
| Demand Coverage within 200 km | 77.91% | 100% |

The second strategy achieved approximately 32.9% lower total cost compared to the first strategy, while providing full demand coverage within a 200 km distance threshold.

Although the second strategy required higher distribution center establishment costs, its lower transportation costs resulted in a lower overall network cost.

These findings highlight the importance of jointly evaluating facility establishment costs, transportation costs, and demand coverage when designing distribution networks.

*Note: Cost values are reported in the original model units.*

## 7. Tools

- AnyLogistix
- Microsoft Excel
