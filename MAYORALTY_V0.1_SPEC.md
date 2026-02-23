# MAYORALTY
## v0.1 Design & Technical Specification

---

# Core Philosophy

Mayoralty is a political-economic city simulation game in which the player assumes control of a struggling mid-sized American city 
(modeled after Allentown, Pennsylvania) beginning in 2005 and guides it into the mid-21st century. It operates as a city builder like 
Cities: Skylines but with the depth, political intrigue, and system balancing of a game like Crusader Kings 3. 

Unlike traditional city builders that start from empty land, Mayoralty begins with an existing US city facing many of the 
challenges that modern US cities face:
- Suburban sprawl
- Underutilized downtown parcels
- Disinvested neighborhoods
- Parking-heavy commercial corridors
- Politically divided constituencies
- Highways dividing communities
- Abandoned industrial uses

The player revitalizes the city through zoning reform, transit-oriented development, fiscal management, and political 
coalition building while navigating factional opposition and election cycles. The game is an earnest simulator with an optimistic reform 
fantasy grounded in systemic tradeoffs. It adherres to the principles of organizations like Strong Towns, the Abundance movement, and YIMBY-ism
while not allowing a "one path to victory" ideology by tempering the excesses of those movements with real pentalties for the effects of 
neighborhood change, displacement, and gentrification.

This is a briefing for the v0.1 alpha of the game, a working prototype. The game should start with a 20x20 grid of "blocks", which each have their own
stats and configuration to allow for a base simulation of the city. The user will affect changes on these blocks to begin the core gameplay loop.

---

# Player Fantasy
The player fantasy is: 
> “I am a reform-oriented mayor who understands how cities actually work, and I will fix this one.”

The player feels:
- Intellectually challenged
- Politically constrained
- Gradually empowered
- Responsible for tradeoffs
- Rewarded for long-term thinking

This is not about traffic optimization, this is about:
- Incentives
- Political survival
- Institutional reform
- Long-run urban productivity

---

# Core v0.1 Rules

- Development is automatic.
- Rezoning is instant.
- Rezoning applies temporary approval shock.
- No political capital.
- No neighborhood memory/inertia.
- Density jumps to zone max upon redevelopment.
- Downzoning creates nonconforming freeze (12 months).

---

# Block Schema

```js
{
  id: number,

  policy: {
    zoneType: string,
    affordabilityMandate: number
  },

  state: {
    developedDensity: number,
    rezoningShock: number,
    nonconformingFreeze: number,
    population: number,
    avgIncome: number,
    renterShare: number
  },

  metrics: {
    propertyValue: number,
    rentPerUnit: number,
    jobs: number,
    blockApproval: number
  }
}
```

---

# Monthly Tick Algorithm

1. Update cityDemand
2. For each block:
   - Decay rezoningShock
   - Apply nonconforming rules
   - Compute developmentChance
   - Roll redevelopment
   - Update metrics
   - Update approval
3. Update city approval
4. Update budget

---

# City Demand

```
cityDemand =
  0.5
  + (cityApproval / 200)
  + jobGrowthRate
  - (taxRate * 0.5)
```

Clamp between 0 and 2.

---

# Development System

## Base Chance

```
res_low: 0.01
res_med: 0.03
res_high: 0.06
mixed_high: 0.08
```

## Development Formula

```
densityGap =
  maxDensityAllowed - developedDensity

developmentChance =
  baseChance
  × cityDemand
  × efficiencyScore
  × (densityGap / maxDensityAllowed)
  × (1 - rezoningShock)
```

Cap at 0.25.

---

# Development Event

```
if (random() < developmentChance) {
  developedDensity = maxDensityAllowed
}
```

---

# Rezoning

## Upzoning
- rezoningShock = 1.0

## Downzoning
- rezoningShock = 0.6
- If density > allowed:
  - nonconformingFreeze = 12 months
  - developmentChance = 0

## Shock Decay

```
rezoningShock *= 0.85
```

---

# Property Value

```
propertyValue =
  baseLandValue
  × developedDensity
  × (avgIncome / 50000)
  × cityDemand
```

Affordability reduces by ~15%.

---

# Rent

```
rentPerUnit = propertyValue * 0.005
```

---

# Approval

```
rentBurden = rentPerUnit / (avgIncome / 12)

approvalChange =
  - (rentBurden * 10)
  + (propertyValueGrowth * 5)
  - (rezoningShock * 8)
```

Clamp 0–100.

---

# v0.2+ Roadmap Seeds

- Political capital
- Council approval delays
- Neighborhood inertia
- Faction system
- Developer confidence index
- Election cycles
- Infrastructure capacity limits
- Permitting throughput
- Displacement mechanics
- Vacancy speculation
