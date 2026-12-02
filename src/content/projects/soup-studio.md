---
title: SOUP Studio
category: Web app
year: 2026
order: 1
featured: true
summary: An open-source, extensible platform for object-centric process mining — event data in, an explorable Event Knowledge Graph out.
role: Developer of SOUP Studio v1.0 — plugin architecture, package system & API v3
stack: [Angular, Python, Flask, Memgraph, Neo4j, Docker]
links:
  - { label: Website, href: 'https://soup-ocpm.github.io/' }
  - { label: GitHub, href: 'https://github.com/soup-ocpm/soup' }
  - { label: Docs, href: 'https://github.com/soup-ocpm/soup/wiki' }
  - { label: My fork, href: 'https://github.com/AlessioPiana54/soup' }
  - { label: Fork docs, href: 'https://github.com/AlessioPiana54/soup/wiki' }
cover: ../../assets/img/soup.png
coverAlt: A dark bowl of rainbow noodles whose strands rise and turn into the glowing nodes of a graph.
coverSize: auto 100%
coverPosition: center
---
SOUP Studio is an open-source platform for **object-centric process mining**. Process mining
studies how a business process really runs, starting from the event logs that systems leave behind;
the object-centric flavour follows the many objects a single event can touch (an order, its items, a
customer) instead of forcing everything into one case. SOUP Studio imports that data and turns it into
an **Event Knowledge Graph (EKG)**: every event, every object and every relationship between them,
stored in a graph database (Memgraph or Neo4j) and ready to be explored.

From a shared workspace you can import CSV tables and event logs, OCEL 2.0 and OCED data, explore the
graph interactively, run queries and statistics, filter it into derived analyses, aggregate it into
class graphs and discover process models (OC-DFG). Datasets, analyses and models stay connected
through their provenance, and you can export graphs, tables, reports and SVG. The project is released
under the MIT license, with documentation and a package catalog on its website.

The idea behind the architecture of SOUP Studio comes from ProM: a **small core that only mediates**. It loads
packages and routes requests to them, while importers, operations, visualizers and exporters all live
in packages. Packages can be installed from a zip while the app is running, and their frontends ship
as Web Components built on a small SDK.

## My part

I developed SOUP Studio v1.0, which rebuilt the foundations of the original SOUP. I designed the plugin
architecture, the package system and the new `/api/v3`, along with the host pages (import, workspace,
object page, packages) and the packages for EKG, OCEL 2.0, analyses, views and the aggregated graph.
Analyses are non-destructive: a filter creates a new derived object and the original stays untouched.
I also took the backend off direct Docker access and added the test suites and continuous
integration.

## Contributors

| Contributor | Role | Contribution |
| --- | --- | --- |
| Alessio Giacché | Student, University of Camerino | Development (SOUP v1.0) |
| Alessio Pianaroli | Student, University of Camerino | Development (SOUP Studio v1.0) |
| Sara Pettinari | Researcher, University of Camerino | Development; Maintenance; Research |
| Lorenzo Rossi | Professor, University of Camerino | Development; Maintenance; Research |
| Dirk Fahland | Professor, University of Eindhoven | Research |
| Barbara Re | Professor, University of Camerino | Research |
| Francesco Tiezzi | Professor, University of Florence | Research |
| Flavio Corradini | Professor, University of Camerino | Research Support |
