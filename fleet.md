[← Martin Klamt · NovaDiamond Studio](https://github.com/CaryfukCZ)

![Fleet Intelligence — 100 vehicles and 42,003 orders in a simulation](fleet.svg)

# How much did a transport order actually earn?

A truck completes its delivery. A workshop invoice arrives days later. The transport manager needs to know which costs belong to the job and whether the margin is still reliable.

**NovaDiamond Fleet Intelligence** connects dispatch, vehicle service and cost analysis. It is in development and runs on synthetic data for demonstrations.

| Who | Question | What the demo shows |
|---|---|---|
| Dispatcher | Where does the order stand? | Vehicle and driver assignments, stops and delivery progress |
| Driver | What should I report? | Stop confirmations, receipts and vehicle defects |
| Service team | What needs attention? | Maintenance history and open repair cases |
| Transport manager | Can I trust this margin? | Costs, invoiced amounts and gaps in supporting records |

## One repair, one cost

A driver reports a fault. The workshop records the repair. Accounting receives an invoice. Those three records can refer to a single expense. The aim is to trace the cost back to its source and avoid counting the repair twice.

## What we tested

An accelerated 365-day scenario covered **100 trucks, 130 drivers and 42,003 transport orders** across 12 monthly closes. The exercise used fictional businesses and transactions. These figures describe a test workload, not customer adoption or a year of uptime.

**Next integration step** · Validate read-only invoice imports against an accounting system and reconcile the totals before connecting a customer environment.

[Try the standalone route cost calculator →](https://github.com/CaryfukCZ/fleet-cost-lab)