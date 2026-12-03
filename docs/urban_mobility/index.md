---
title: "Urban Mobility Digital Twin: a model of the EU LDT Toolbox as a service"
description: "A traffic digital twin of a zone of Valencia, built on the EU LDT Toolbox and fed through the data space."
next_step:
  url: guides/publish_service/
  title: "Publish a web service"
  description: "Offer your own service in the marketplace, with login by wallet."
---

# Urban Mobility Digital Twin

The **Urban Mobility Digital Twin** is a traffic digital twin of the zone Camins al Grau – Poblats Marítims of Valencia, run by VRAIN (Universitat Politècnica de València). It shows how to take one model of the [EU LDT Toolbox](../toolbox/eu_ldt_toolbox.md), feed it with city data **through the data space**, and offer it as a service that other organisations open with their wallet.

Where [MIAIS](../miais/index.md) is about the interoperability of a service and [Valencia](../valencia/index.md) about the side of a data provider, this example combines both: a service built on a European model, using another participant's data.

[:simple-github: Repository](https://github.com/CitComAI-Hub/urban-mobility){ .md-button .md-button--primary } [Find it in the marketplace](https://marketplace.citcom-vrain-dataspace.eu){ .md-button }

<figure markdown>
  ![The twin: traffic on every street of the zone, the share of measuring points it reproduces, and the what-if panel](img/twin.jpg){ loading=lazy }
</figure>

## What it does

- **Now.** Every 15 minutes it reads the latest traffic counts of the zone and recalibrates the simulation with them. The map shows the traffic and the CO₂ of every street, and how many measuring points the twin reproduces.
- **What if.** Close one or more streets on the map, or change the traffic demand from 50 % to 150 %, and simulate. Vehicles re-route by the current travel times. The twin compares trips, trip time, delay, vehicle-km and CO₂ with the current state, and maps the streets that gain or lose traffic.

## How it is built

```mermaid
flowchart LR
    subgraph TV["Ajuntament de València · townhall-vlc"]
        COUNTS[("Traffic counts<br/>TrafficFlowObserved")]
        GW1["APISIX<br/>offer traffic-flow"]
    end
    subgraph VR["VRAIN · vrain"]
        TWIN["Urban Mobility<br/>Digital Twin"]
        TB["EU LDT Toolbox<br/>Urban Mobility model (SUMO)"]
        GW2["APISIX<br/>offer urban-mobility"]
    end
    USERS["People of other<br/>organisations"]

    COUNTS --> GW1
    GW1 -- "MachineCredential<br/>every 15 min" --> TWIN
    TWIN --> TB
    USERS -- "wallet login" --> GW2 --> TWIN
```

1. **The input data is an offer of the data space.** The Ajuntament publishes the counts of its traffic measuring points as `TrafficFlowObserved`, with their location and direction of travel ([Valencia](../valencia/index.md)). VRAIN buys that offer and the twin reads it with a `MachineCredential`, as in [Use data from your code](../guides/consume_data.md). The twin never reads the city platform directly.
2. **The model is the toolbox's.** The calibration uses the controller of the toolbox's Urban Mobility model. It places each measuring point on a street of an OpenStreetMap network, chooses routes that reproduce the counts (SUMO's routeSampler) and simulates the zone. Nothing of the toolbox's platform is deployed: no data platform, message broker or object storage.
3. **The result is a service of the data space.** The twin is a web app behind VRAIN's connector. Buying the offer *urban-mobility* gives an organisation access, and its people log in with a `ServiceCredential` in their wallet, as in [Publish a web service](../guides/publish_service.md).

It runs on 1 CPU and about 220 MiB of memory at rest. A calibration or a scenario takes 10–30 seconds.

## Changes to the toolbox's model

Using the model this way required some fixes and some new options. They are in the [repository](https://github.com/CitComAI-Hub/urban-mobility), and they have been proposed to the toolbox as merge requests. The [toolbox page](../toolbox/eu_ldt_toolbox.md#example-the-urban-mobility-model) lists them. The most relevant for other cities:

- **Run without the platform.** The model can take a local network, the measuring points and the counts directly, so it runs next to any city platform.
- **Direction of travel.** A measuring point can carry its direction, and the model places it on a lane that runs that way. Without it, a count on a two-way street can end up on the opposite lane.
- **Speed.** The candidate routes are computed once per network, and the emissions are added up per street by SUMO. Limiting the threads to the CPU the service has brought a calibration of the zone from 5 minutes to 38 seconds.

## How reliable it is

The zone was chosen because almost all the traffic that enters it is counted. Where the entries of a zone are not measured, the simulation has no way to know how much traffic comes in.

- **On the measuring points:** with the counts of 18–19 November 2026, the twin reproduces 91 % of them at night, 78 % at the morning peak and 83–85 % at mid-morning and midday. The test is GEH < 5, the usual acceptance test of traffic models.
- **On streets without a measuring point:** in a hold-out test, where some measuring points were hidden from the calibration, the twin estimated them no better than the average of their type of street.

So the current state is a calibrated replay of the counts, and the scenarios are indicative. The service says so on the page and in its offer.

## Do the same in your city

1. **Publish the counts.** Publish the traffic counts of your city in the data space as `TrafficFlowObserved`, with the location and direction of each measuring point. See [Publish a dataset](../guides/publish_dataset.md).
2. **Choose a zone.** Pick one whose entries are counted. The repository has the tools to find such zones, and to build the network from OpenStreetMap and your traffic signals.
3. **Run the twin.** Run it with your network and your offer's address, and publish it as a service. See [Publish a web service](../guides/publish_service.md).
