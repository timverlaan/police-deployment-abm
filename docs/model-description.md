# Model description (ODD protocol)

This document describes the agent-based model of police deployment and emergency response times
used in Verlaan, Birks & van der Mei (2025). It follows the ODD protocol for describing agent-based
models (Overview, Design concepts, Details; Grimm et al., 2020).

It is compiled from the published description: the preprint
([doi.org/10.21203/rs.3.rs-8031427/v1](https://doi.org/10.21203/rs.3.rs-8031427/v1), sections 2.1–2.4)
and the preregistration ([doi.org/10.17605/OSF.IO/A2QR7](https://doi.org/10.17605/OSF.IO/A2QR7),
copied in [`preregistration.md`](preregistration.md)). Points the publications do not specify are marked
**not specified**. They will be filled in from the model code once it is added to this repository.

![Model overview](figures/model-overview.svg)

---

## 1. Purpose and patterns

The model estimates how the **deployment strategy** of police response units affects **emergency
response times**. It also estimates how three factors moderate that effect: **police capacity**,
**call volume** and **urbanisation**. It is a decision-support model. It replays one real year of
calls for service (District Utrecht-Oost, the Netherlands, 2019) on the real street network. Only the
behaviour of police units that are not responding to a call changes between runs. This produces
counterfactual dispatch records for strategies that were not used in reality.

Three deployment strategies are compared:

| Strategy | Idle behaviour | Name in the preregistration |
| --- | --- | --- |
| Random patrol | Drive to a random node in the Basisteam, wait 15 minutes, repeat | undirected patrol surveillance |
| Stationary deployment | Return to a fixed, optimally spread station and wait there | stationary surveillance |
| Last location deployment | Wait where the last call was handled | static surveillance (also *static deployment* in the preprint) |

## 2. Entities, state variables and scales

**Calls for service (agents).** One agent per historical incident: 30,380 incidents and 38,893 dispatches after pre-processing.

| Variable | Meaning |
| --- | --- |
| `incident_id` | pseudonymised incident identifier |
| `priority_level` | 1 or 2 (original priorities 3–5 are recoded to 2 because they are rare) |
| `start_incident` | time the call was received by the dispatch centre, in seconds since 1 January 2019 |
| `reactive_supply` | number of police units the call needs (the number historically dispatched) |
| `on_scene_times` | list of on-scene durations (arrived → cleared), one per responding unit |
| `xcor`, `ycor` | location on the street network, in NetLogo world coordinates |

**Police response units (agents).** 1–10 units per Basisteam, fixed for the whole run. Each unit
has a call sign, a home Basisteam, a position on the network and a state: idle, travelling or on
scene. It also has a current call and route. Under stationary deployment it has an assigned station.

**Environment.** The drivable street network ("drive" network from OpenStreetMap, via OSMnx) of the
four Basisteams of District Utrecht-Oost. Each road segment has a length (m), an average car speed
(km/h) and a direction (one-way or two-way). Basisteam boundaries come from police shapefiles. A
Basisteam is the lowest Dutch police level with its own station, comparable to a US precinct.

**Scales.** One tick is one second. A run lasts 31,708,801 ticks (2019 plus two days), so that every
call of 2019 can be completed.

## 3. Process overview and scheduling

Each tick:

1. **Activate calls.** Every call whose `start_incident` equals the current tick becomes active in its Basisteam.
2. **Dispatch.** For each active call, the model checks the Basisteam for free units. If at least
   `reactive_supply` units are free, that many are dispatched. Otherwise, all free units are dispatched
   and the remaining demand joins the **dispatch queue**.
3. **Serve the queue.** When units become free, queued demand is served first. Priority 1 goes
   before priority 2. Within a priority, the call that has waited longest goes first.
4. **Pre-emption.** Units can be redirected mid-response to a higher-priority (priority-1) call. The
   interrupted call goes back into the queue and keeps its remaining on-scene time.
5. **Move.** Dispatched units drive the fastest route to the call, based on segment length and speed
   and respecting one-way streets.
6. **Arrive.** When the first unit of a call arrives, its **response time** is recorded.
7. **On scene.** Units stay for their on-scene time and are unavailable during it.
8. **Idle.** A unit that is free and has no queued call follows the deployment strategy (section 7.4).

Every status change (dispatched, arrived, cleared, cancelled) is written to the output log.

**Not specified:** the order in which agents are processed within a tick. Also, which free unit is
chosen when more units are free than a call needs (for example, the nearest).

![Model dynamics](figures/model-dynamics.svg)

## 4. Design concepts

- **Basic principles.** A data-driven, decision-support model. It extends the response model of
  Birks & Townsley (2018) with real calls, jurisdictions and street networks, and with dispatch
  practices observed in ethnographic fieldwork.
- **Emergence.** Response-time distributions emerge from three things together: where idle units
  are, whether they are available, and queueing when demand exceeds capacity.
- **Adaptation, objectives, learning.** None: units follow fixed rules.
- **Prediction.** Implicit only. Last location deployment assumes the next call will be near the last one.
- **Sensing.** The dispatcher knows which units in the Basisteam are free. Units know the network and their route.
- **Interaction.** Indirect: units compete for calls through the shared dispatch queue, and pre-emption moves units between calls.
- **Stochasticity.** Only random patrol is stochastic, through its random choice of node. Stationary
  and last location deployment are fully deterministic. The stochastic influence under random patrol
  is small, so the published experiment ran each scenario once (preprint, section 2.3).
- **Collectives.** Units belong to a Basisteam and serve only calls in that Basisteam.
- **Observation.** A dispatch-level event log with the same structure as the police dispatch data (section 9).

## 5. Initialisation

At tick 0, all units are created in their Basisteam. Their number is set by the police-capacity
parameter.

- Stationary deployment: stations are computed and each unit starts at its station (section 7.4).
- **Not specified:** where units start under random patrol and last location deployment.

## 6. Input data

| Input | Source | Used for |
| --- | --- | --- |
| Calls for service and dispatches, 2019 | Dutch Police GMS (pseudonymised), District Utrecht-Oost | call agents (section 2) |
| Basisteam boundaries | Dutch Police shapefiles | jurisdictions, urbanisation measure |
| Street network | OpenStreetMap via OSMnx (Boeing, 2017), "drive" network | environment, routing |

Pre-processing of the police data (preprint, Table 4):

| Step | Incidents | Dispatches |
| --- | ---: | ---: |
| All records, District Utrecht-Oost 2019 | 72,649 | 113,959 |
| Reactive calls only (police-initiated calls removed) | 56,118 | 90,695 |
| Received a physical dispatch | 38,457 | 67,983 |
| Handled by standard response units | 34,593 | 50,694 |
| Daylight-saving hour removed (2019-10-27 02:00–03:00) | 34,573 | 50,664 |
| "Cleared" timestamp present | 33,664 | 45,426 |
| Dispatched → cleared longer than 5 minutes | 32,882 | 43,687 |
| Dispatched → cleared shorter than 8 hours | 32,880 | 43,682 |
| Dispatched → arrived longer than 1 minute | 32,099 | 41,990 |
| Arrived → cleared longer than 1 minute | **30,380** | **38,893** |

About 10% of the "arrived" timestamps are missing. They are imputed with multiple imputation by
chained equations (MICE), which yields 10 imputed datasets (preregistration).

## 7. Submodels

### 7.1 Call activation
Calls are loaded at set-up and become active at the tick equal to `start_incident`.

### 7.2 Dispatch and queue
- Units are dispatched only within the call's Basisteam, up to `reactive_supply`.
- Unmet demand is queued. Queue order: priority (1 before 2), then waiting time (first in, first out).
- A priority-1 call can pre-empt a unit that is travelling to, or on scene at, a lower-priority call.
  The interrupted call is re-queued with its remaining on-scene time.
- **Not specified:** which unit is chosen when several are free, and which unit is pre-empted when several qualify.

### 7.3 Travel and on-scene time
- Units follow the shortest-time path over the network. Travel time per segment is length ÷ average
  speed, and one-way restrictions apply. The publications do not mention time-varying traffic.
- The response time of a call is the time from activation until the first unit arrives, including
  any time spent in the queue (preprint 2.2.4; preregistration, "Indices").
- On scene, each unit stays for its entry in `on_scene_times`.

### 7.4 Deployment strategies (idle behaviour)
- **Random patrol:** choose a random node in the Basisteam, drive there by the shortest path, idle
  15 minutes, repeat.
- **Stationary deployment:** split the Basisteam's network nodes into k clusters with k-means, where k
  is the number of units. Each unit's station is the node with the highest closeness centrality in
  its cluster. Idle units drive back to their station and wait there.
- **Last location deployment:** idle units stay where they cleared their last call.

### 7.5 Simplifications
- The number of units is constant: there are no shift changes and no day/night staffing differences.
- Units do not return to the police station at the end of a shift.
- Only reactive policing is modelled. Proactive work, investigations and other duties are not.

## 8. Experiments

| Parameter | Values |
| --- | --- |
| Deployment strategy | random patrol · stationary · last location |
| Police capacity (units per Basisteam) | 1, 2, …, 10 |

This gives 3 × 10 = 30 scenarios. Results are reported per Basisteam, which gives
3 × 10 × 4 = 120 combinations. The preregistration planned 100 runs per scenario (10 imputed
datasets × 10 seeds). Because the strategies proved (almost) deterministic, the published analysis
used one run per scenario (preprint, section 2.3).

## 9. Output and analysis

The model writes one record per dispatch status change:

| Column | Meaning |
| --- | --- |
| call sign | police unit |
| incident ID | call |
| dispatch ID | unique dispatch |
| timestamp | tick (seconds since the start of 2019) |
| status | dispatched, arrived, cleared or cancelled |

The analysis covers priority-1 calls and computes, per Basisteam × strategy × capacity:

- mean (and median) response time;
- % fast responses (< 3 minutes);
- % late responses (> 13 minutes).

Moderators:

- urbanisation: Basisteam rank on street metres per km², standardised 0–100;
- call volume: calls per shift, split at the 95th percentile into normal and high;
- police capacity.

Hypotheses 1–4 are tested on normal-volume shifts only.

## References

- Birks, D., & Townsley, M. (2018). Agent-based decision-support systems for crime scientists. In R. Wortley, A. Sidebottom, N. Tilley & G. Laycock (Eds.), *Routledge Handbook of Crime Science*. Routledge. https://doi.org/10.4324/9780203431405-25
- Boeing, G. (2017). OSMnx: New methods for acquiring, constructing, analyzing, and visualizing complex street networks. *Computers, Environment and Urban Systems*, 65, 126–139. https://doi.org/10.1016/j.compenvurbsys.2017.05.004
- Grimm, V., Railsback, S. F., Vincenot, C. E., et al. (2020). The ODD protocol for describing agent-based and other simulation models: A second update to improve clarity, replication, and structural realism. *Journal of Artificial Societies and Social Simulation*, 23(2), 7. https://doi.org/10.18564/jasss.4259
- Verlaan, T., Birks, D., & van der Mei, R. (2025). The effect of police deployment strategy on emergency response times: An agent-based modelling investigation. *Journal of Quantitative Criminology*. https://doi.org/10.1007/s10940-025-09643-5
- Wilensky, U. (1999). NetLogo. Center for Connected Learning and Computer-Based Modeling, Northwestern University. http://ccl.northwestern.edu/netlogo/
