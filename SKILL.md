---
name: K8s Cost Splitter
description: Splits the unattributed cost of a shared Kubernetes cluster across namespaces. Reads OpenCost allocation API data aggregated by namespace, identifies the shared pool from configured shared namespaces, and distributes it across attributed namespaces using one of four methods: proportional (default), equal, weighted, or none.
category: finops
tags: kubernetes, k8s, cost-allocation, opencost, finops, split
license: MIT
language: go
price: 19

## Overview

Ocost Splitter derives the shared pool, split targets, and shared cost sources from one window of allocation rows. The shared pool is the total cost of configured shared namespaces; targets are remaining namespaces that ran work in the window. Proportional weight is each namespace's own total cost.

## Requirements

- Go 1.22+
- Access to an OpenCost allocation API endpoint (or provide stub data for testing)

## How to Run

This plugin reads allocation data from the OpenCost allocation API, aggregated by namespace, identifies the shared pool from configured shared namespaces, and splits it across attributed namespace targets using one of four methods.

Run the CLI:

```bash
go run . --api-address http://your-opencost-api:9003 --window start,end --aggregate namespace --accumulate true
```

Or:

```bash
go run . --api-address http://your-opencost-api:9003 --method proportional --aggregate namespace --accumulate true
```

## Output Example

```json
{
  "pool": 200.0,
  "targets": [
    {"namespace": "team-alpha", "weight": 300.0},
    {"namespace": "team-beta", "weight": 200.0},
    {"namespace": "team-gamma", "weight": 100.0}
  ],
  "allocs": {
    "team-alpha": 100.0,
    "team-beta": 66.67,
    "team-gamma": 33.33
  }
}
```

## What This Skill Does

1. Reads allocation data from the OpenCost allocation API, aggregated by namespace
2. Identifies shared namespaces and computes the shared pool (total cost of shared namespaces)
3. Identifies targets: remaining namespaces with TotalCost > 0
4. For proportional method: weight = each namespace's own TotalCost
5. For equal method: each target gets equal weight
6. For weighted method: weight replaced by configured weight from CSV file
7. For none method: pool stays unsplit, emitted as one row named "shared"
8. Distributes the pool across targets using the selected method
9. Returns namespace -> allocated cost map where sum equals pool (within float rounding)

## Use Cases

- **Cost attribution**: Distribute shared pool costs across attributed namespaces
- **Chargeback**: Show teams their share of shared infrastructure costs
- **Proportional split**: Allocate shared costs by each namespace's own total cost
- **Equal split**: Divide pool evenly across attributed namespaces
- **Weighted split**: Split pool by configured weights (revenue, headcount, etc.)

## Example Output

```json
{
  "pool": 200.0,
  "targets": [
    {"namespace": "team-alpha", "weight": 300.0},
    {"namespace": "team-beta", "weight": 200.0},
    {"namespace": "team-gamma", "weight": 100.0}
  ],
  "allocs": {
    "team-alpha": 100.0,
    "team-beta": 66.67,
    "team-gamma": 33.33
  }
}
```

## License

MIT License - see [LICENSE](LICENSE)

## Author

Rahman Khan | Products and Solutions at Pico Public Cloud
[LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn/ocost-splitter)