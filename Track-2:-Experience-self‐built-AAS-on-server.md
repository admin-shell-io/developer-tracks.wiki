## Table of Contents
* [Motivation](#Motivation)
* [Overview](#Overview)
* [Target Group](#Target-Group)
* [Prerequisites](#Prerequisites)
* [Tutorial](#Tutorial)
* [Links](#Links)

***
## Motivation
AAS is used to describe the assets in standardized and semantically unambigious form. The information about the assets is encapsulated in different submodels. 

Through this workshop, the particpants can realise how different submodel templates can be used to describe their asset in different use cases.

For this workshop, the use case of DPP4.0 (also known as ZVEI PCF Control Cabinet) is being used as a reference.

***
## Overview
This developer-track focuses on below points:
* Use of Submodel templates
* Fill with product Information
* Deploy your Submodels for your Products

The idea of this track is to get acquainted with different submodel-templates published by IDTA. Using these templates, you will model the AASs for your own product and deploy these AASs in the AAS Ecosystem.   


***
## Target Group
AAS Developers, AAS Implementation Experts


***
## Prerequisites
1. Laptop
2. Installed AASX Package Explorer (You can install it from [here](https://github.com/eclipse-aaspe/package-explorer/releases/tag/v2024-06-10.alpha))
3. REST API Client (e.g., [Postman](https://www.postman.com/downloads/), [Insomnia](https://insomnia.rest/download))

***
## Tutorial

### Introduction to the use case
To meet the anticipated requirements for the digital product passport and to demonstrate a viable technical implementation for companies, the Digital Product Passport for Industry 4.0 ([DPP4.0](https://dpp40.eu/)) concept was developed. The ZVEI-Show-Case PCF@Control Cabinet illustrates how DPP4.0 can be utilized to calculate the product carbon footprint (PCF) for an integrated system (in this case a control cabinet) comprising a range of products from different manufacturers.

### Architecture of the demonstrator

The use case includes
* Distributed AAS Repositories: Repositories store data from the AASs, Submodels and concept descriptions
* AAS Registry: Directories in which AAS IDs and Submodel IDs are stored together with the associated endpoints.
* A PCF client as viewer and calculator

![image](https://github.com/user-attachments/assets/3baca173-38a3-4680-a9f7-4d7273791c06)


***
Based on this use case, there are three main tasks in this workshop as below:
1. Model an AAS for your product
2. Deploy the AAS into one of the AAS repositories
3. Add/Remove your component into the Control Cabinet

### Task 1: Model an AAS for your product

***
## Links
* PCF Viewer: https://techday1-pcfviewer.admin-shell-io.com/pcf2
* Scanner App: https://dpp40-2-v2.industrialdigitaltwin.org/app/
* AAS Registry: https://techday1-registry.admin-shell-io.com/
* AAS Repos: 
1. https://techday1-repo1.admin-shell-io.com/
2. https://techday1-repo2.admin-shell-io.com/
3. https://techday1-repo3.admin-shell-io.com/

