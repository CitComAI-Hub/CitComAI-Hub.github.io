---
title: EU LDT Toolbox
description: "The European Commission's toolbox for local digital twins, and how to use its models in the data space."
---

# EU LDT Toolbox

[:simple-gitlab: Source code](https://code.europa.eu/ldt-toolbox){ .md-button .md-button--primary } [Catalogue page](https://interoperable-europe.ec.europa.eu/collection/ldttoolbox){ .md-button }

The **EU LDT Toolbox** is a set of open-source tools for building **local digital twins** (LDTs) of cities. The European Commission (DG CNECT) commissioned it so that cities could adopt digital twins more easily, on European standards: NGSI-LD, Smart Data Models and data spaces. Its code is public under the EUPL-1.2 licence. When the contract ends, it is to be handed over to the European digital infrastructure consortium for local digital twins (the LDT CitiVerse EDIC).

!!! note "Not the LDT Toolkit"

    The [LDT Toolkit](ldt_toolkit.md) in this toolbox is a different thing: a demonstrator built by the Luxembourg TEF site for its electromobility twin.

## What is in it

Most tools wrap existing open-source software with their own interface and a shared login.

| Group | Tools |
|---|---|
| **Data** | Data Platform (NGSI-LD broker, Trino, object storage), Data Modeller, Data Space Ready (manages a data space connector) |
| **Intelligence** | AI Notebook (Kubeflow, KServe), Use Cases & Scenarios (Airflow), Federated Learning (Flower), and seven **AI models**: urban mobility (SUMO), pollution propagation, building energy footprint, energy demand forecasting, renovation strategies, police routing and urban vulnerability |
| **Decision** | Play & Visualise (3D), City Innovation Planner (KPIs), Participate (Decidim), Marketplace |
| **Common** | Identity Management (Keycloak), Integrated Environment (portal) |

The tools are modular. Each one needs the login service and the shared databases it uses, not the whole toolbox, and the login service can be one the city already has. The installation is validated on Ubuntu 24.04 with a Kubernetes *kind* cluster. Installing every tool takes a large server: the installation guide asks for 32 vCPU and 150 GiB of RAM even for a test environment.

## How it relates to the data space

The toolbox is a starter kit for a city that has **no platform yet**. In a data space, such a city is a **participant**: it uses Data Space Ready to manage its own connector, and publishes or buys data through it. The toolbox is not infrastructure of the data space itself.

A city that already runs a platform and a connector, like [Valencia](../valencia/index.md) in the CitCom.ai Data Space, has most of what the toolbox provides:

| The toolbox brings | The CitCom.ai Data Space already has |
|---|---|
| Data Platform | The city's platform, served as NGSI-LD (VLCi through [Lepus](lepus.md)), and the broker of each connector |
| Identity Management | The Keycloak of each participant, and [wallets](wallets.md) for people |
| Data Space Ready | The FIWARE connector of each participant |
| Marketplace | The [marketplace](../marketplace/index.md) of the data space |

What such a city does not have is the **models**. So in CitCom the toolbox is used model by model: a model runs on its own as a service, reads its input data through the data space, and is offered in the marketplace like any other service. Deploying the rest of the toolbox next to it would duplicate what the data space already provides.

## Example: the urban mobility model

The **Urban Mobility** model simulates the traffic of a city with [Eclipse SUMO](https://eclipse.dev/sumo/). It takes the traffic counts at the measuring points, finds the routes that reproduce them, and simulates the traffic and its emissions on every street.

VRAIN runs it as the **Urban Mobility Digital Twin**, a service of the data space for a zone of Valencia: it reads the counts that the City Council publishes in the data space and lets you simulate street closures. The [worked example](../urban_mobility/index.md) shows how it was built.

Along the way, VRAIN fixed several bugs of the model and added options to run it on its own, without the platform services of the toolbox. These changes have been proposed to the toolbox as merge requests:

- **Bug fixes.** The synchronous mode, the flow interval and the end of the simulation, detectors far from any road, the cleanup of finished simulations, the reporting of failed simulations, and the emissions of mesoscopic simulations.
- **Standalone use.** Local network and detectors, no object storage, precomputed routes, emissions added up per street, and SUMO from its official package.
- **Placement of detectors by direction of travel**, so that a count on a two-way street is not given to the opposite direction.
- **Output as Smart Data Models.** `TrafficFlowObserved` and `CarbonFootprint`, instead of reporting emissions as `AirQualityObserved`, a model for measured concentrations.

## Use it in your city

1. Pick the model that answers your question, and check that its input data exists in your city. Each model's repository describes its input and hardware needs.
2. Publish that input data in the data space, if it is not there yet. See [Publish a dataset](../guides/publish_dataset.md).
3. Run the model as a service that reads the data with [ds-consumer-auth](ds_consumer_auth.md), and offer it. See [Publish a web service](../guides/publish_service.md).

To use the whole toolbox instead, follow its installation guide in the [source code](https://code.europa.eu/ldt-toolbox).
