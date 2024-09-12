## Table of Contents
* [Motivation](#Motivation)
* [Overview](#Overview)
* [Target Group](#Target-Group)
* [Prerequisites](#Prerequisites)
* [Tutorial](#Tutorial)

***
## Motivation

AAS as a foundation technology enabling:

* Dataspaces (Manufacturing-X, ...): generate value with data, efficiency gain based on interoperable data exchange, ...
* Digital Product Passports (DPP): comply with EU regulations while having an interoperable foundation to create value, ...




***
## Overview
This developer-track focuses on below points:
* Discover and Load AAS
* Provide Data via AAS (create and register)

The idea of this track is to get acquainted with different components of the AAS Infrastructure such as AAS-registry, discovery and repository along with interactions among them through APIs.

***
## Target Group
AAS Developers, AAS Implementation Experts


***
## Prerequisites
1. Laptop
3. REST API Client (recommendation [Insomnia](https://insomnia.rest/download))

***
## Tutorial

### Basics - components of an AAS Infrastructure

As described in [AAS Spec Part 2 (API) (pp. 20)](https://industrialdigitaltwin.org/wp-content/uploads/2023/06/IDTA-01002-3-0_SpecificationAssetAdministrationShell_Part2_API_.pdf), an AAS infrastructure comprises of the following elements:
* **AAS repository** stores the data of AAS, Submodels, and Concept Descriptions
* **AAS registry** are _directories_ that stores AAS IDs, Submodel IDs together with the related endpoints (typically a URL path into a repository or to a single AAS/Submodel)
* Discovery (servers) supports a fast search and only store copies of essential information, i.e. key value pairs to find IDs by other IDs.


