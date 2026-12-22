---
name: K8s Cost Splitter & Chargeback Report Generator
description: Reads OpenCost allocation data, splits shared infrastructure costs across namespaces, and hands back a finance-ready chargeback report with per-team cost breakdown, corrected Kubernetes annotations, and a before-and-after comparison. Supports proportional, equal, weighted, and none methods.
category: finops
tags: kubernetes, k8s, cost-allocation, opencost, finops, chargeback, showback, split
license: MIT
language: go
price: 29

## Overview

Your Kubernetes cluster has shared infrastructure (control plane, monitoring, ingress) that no single team owns. The cloud bill arrives. Finance asks: "Which team pays for the monitoring namespace?" Nobody has an answer.

This tool reads OpenCost allocation data, identifies the shared pool, splits it across attributed namespaces, and hands back:

1. A finance-ready chargeback report with per-team cost breakdown
2. Corrected Kubernetes annotations for cost allocation, ready to apply
3. A before-and-after comparison showing attributable share improvement
4. A showback report formatted for internal cost visibility
5. A comparison of split methods so you can choose the fairest approach

## Requirements

- Go 1.22+
- Access to an OpenCost allocation API endpoint (or provide stub data)
- kubectl access (optional, for applying corrected annotations)

## How to Run

```bash
# Basic proportional split
go run . --api-address http://your-opencost-api:9003 --window start,end --aggregate namespace --accumulate true

# Equal split
go run . --api-address http://your-opencost-api:9003 --method equal --aggregate namespace --accumulate true

# Weighted split with weights file
go run . --api-address http://your-opencost-api:9003 --method weighted --weights-file weights.csv --aggregate namespace --accumulate true

# No split (baseline)
go run . --api-address http://your-opencost-api:9003 --method none --aggregate namespace --accumulate true
```

## What You Get Back

1. **Chargeback report**: per-team cost breakdown formatted for finance
2. **Corrected annotations**: Kubernetes namespace annotations with cost allocation metadata
3. **Before-and-after comparison**: attributable share before and after split
4. **Showback report**: internal cost visibility formatted for team leads
5. **Method comparison**: side-by-side of proportional, equal, and weighted results

## Output Example

```json
{
  "pool": 200.0,
  "method": "proportional",
  "shared_namespaces": ["kube-system", "monitoring", "ingress-nginx"],
  "targets": [
    {"namespace": "team-alpha", "weight": 300.0, "allocated": 100.0},
    {"namespace": "team-beta", "weight": 200.0, "allocated": 66.67},
    {"namespace": "team-gamma", "weight": 100.0, "allocated": 33.33}
  ],
  "total_attributed": 600.0,
  "total_shared": 200.0,
  "chargeback_ready": true
}
```

## Use Cases

- **Chargeback**: Generate per-team cost reports that finance can bill directly
- **Showback**: Give team leads visibility into their share of shared infrastructure
- **Cost attribution**: Distribute shared pool costs fairly across attributed namespaces
- **Method comparison**: Compare proportional vs equal vs weighted to find the fairest split
- **Budget planning**: Understand true cost per team including shared infrastructure

## License

MIT License - see [LICENSE](LICENSE)

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn/ocost-splitter)