# Flood Route Agent

A personal project to build an agent that finds a low-cost route to a destination while avoiding flooded roads.

## Project details

- **Project:** Flood-Aware Route Planner for Accra
- **Owner:** [Your Name]
- **Start date:** December 1, 2026
- **Target deadline:** December 22, 2026
- **Status:** Planned

## Overview

This project will build and evaluate an agent that replans a trip around flooded roads in Accra. Its performance will be compared with a static shortest-path baseline.

## Problem and beneficiary

Heavy rain can close roads across Greater Accra. On June 29, 2026, floodwater blocked the Weija–Kasoa Road, submerged sections of the N1 Highway, and made Atomic Roundabout impassable, according to the Ghana News Agency (GNA). A route selected before the rain may not account for closures like these.

**Intended beneficiaries:** Commuters, students, and drivers in Accra who need to choose another route when a road closes.

This prototype is a non-authoritative decision aid tested using simulated data.

## Scenario

A driver starts at a campus junction and wants to reach a market junction on a simulated Accra-style road network. During the trip, one road is reported flooded.

- **Input:** Start junction, destination junction, and the current list of flooded roads.
- **Decision:** Find the lowest-cost route that avoids flooded roads and penalizes roads marked as flood-prone.
- **Action:** Return the route and its cost, or report that no safe route exists.

## Agent specification

| Component | Specification |
|---|---|
| Goal | Reach the destination at the lowest cost without using a flooded road |
| Environment | Simulated road graph with 20–40 junctions; flooded roads vary between scenarios |
| Observations | Start junction, destination junction, and list of flooded roads |
| State | Road graph, road costs, current flood status, and trip log |
| Decision policy | Uniform-cost search with flooded roads removed and flood-prone roads penalized |
| Actions | Return a route and its cost, or report “No safe route” |
| Success measures | Mean path cost, number of trips using a flooded road, nodes expanded, and runtime across the same scenarios |
| Unacceptable failures | Returning a route through a flooded road, or returning a route when no safe route exists |

## Research question

Under simulated flood events, does flood-aware replanning reduce the number of trips that use a flooded road? What is the cost in additional path length compared with a static shortest-path approach on the same test maps?

## Approach and baseline

- **Baseline:** Compute a shortest path once, without considering floods.
- **Flood-aware approach:** Replan with flooded roads removed and flood-prone roads penalized.
- **Comparison:** Run both methods on the same frozen scenarios using the same rules.

The agent will use a five-step loop with one replanning cycle. The baseline will keep one static route and skip flood handling in step 3; all other steps will be shared to keep the comparison fair.

## Data, licensing, and ethics

- **Road network:** A hand-built synthetic graph of 20–40 junctions modeled on Accra. If real street data is used later, OpenStreetMap data is licensed under the ODbL and must be credited.
- **Flood scenarios:** Generate scenarios using documented rules and freeze them before final tuning. Results will reflect the assumptions in these simulations and may not generalize to real floods.
- **Ethics:** The project uses no human participants, interviews, or personal data, so ethics approval is not expected. Confirm the topic with Prof. Adu-Manu and discuss any user testing with the lecturer before starting.

## Solo project plan

| Target date | Milestone | Deliverable |
|---|---|---|
| December 8, 2026 | Build the road network and baseline | Synthetic road graph saved as a CSV file; baseline routes for three start-and-destination pairs |
| December 15, 2026 | Implement flood-aware replanning | Agent avoids flooded roads and penalizes flood-prone roads; one traced example where flooding changes the route |
| December 22, 2026 | Evaluate and document the prototype | Frozen test scenarios, comparison results, automated tests, and completed README |

## Completion criteria

The project is complete when:

- The synthetic road graph and flood scenarios are documented.
- The baseline and flood-aware agent run on the same test scenarios.
- The agent never returns a route that uses a flooded road.
- The agent reports when no safe route exists.
- The results include path cost, flooded-road violations, nodes expanded, and runtime.
- The README explains the method, assumptions, limitations, and results.
