# Track 1: Design a Submodel Template

## Table of Contents
* [Motivation](#Motivation)
* [Overview](#Overview)
* [Target Group](#Target-Group)
* [Prerequisites](#Prerequisites)
* [Tutorial](#Tutorial)


***
## Motivation
Asset Administration Shell (AAS) provides a standardized way to describe assets through submodel templates, ensuring clear and interoperable asset management. This track helps participants learn how to design submodel templates using AAS Package Explorer (AASPE) and apply them to real-world use cases. It also explores the use of AI to streamline template design and automate AAS generation, empowering developers to create more efficient and scalable asset models.
***
## Overview
This developer-track focuses on below points:
* Submodel Template Standard Process and Design.
* Modelling of AAS using AASPE.
* Leveraging AI for Submodel Template Design and to Generate AAS.

This track is designed to familiarize you with the process of designing submodel templates and how to standardize them through the IDTA process. Additionally, you'll learn how to model submodel templates using the AAS Package Explorer and explore how to leverage AI for submodel template design and AAS generation.

***
## Target Group
AAS Architects, AAS Developers


***
## Prerequisites
1. Laptop
2. Installed AASX Package Explorer (You can install it from [here](https://github.com/eclipse-aaspe/package-explorer/releases/tag/v2024-06-10.alpha))
***
## Tutorial

### Task:1 Modelling an AAS for a Packaging Machine
Imagine a company that manufactures high-end packaging machines. The company aims to provide product information in a standardized, machine-readable format using the Asset Administration Shell (AAS). This digital representation of the packaging machines ensures consistency, interoperability within the company's digital ecosystem.
The process begins by designing a submodel for these packaging machines, capturing key product information and specifications.
Throughout this track, participants will take on the role of AAS developers within the company, tasked with designing submodels to ensure consistent and effective digital twin for the packaging machines.

#### Step 1: Open AASPE and Load the Template
* Open AAS Package Explorer (AASPE).
* Load the provided AAS template file:[Template.aasx](https://github.com/admin-shell-io/developer-tracks/blob/main/track2/TemplateAAS.aasx)

![image](https://github.com/user-attachments/assets/e88a1022-4602-4d7f-bb23-15d29380905c)

#### Step 2: Fill in the Submodel Information
* Use the information provided in the [Developer_Track_submodel_Values.docx](https://github.com/admin-shell-io/developer-tracks/blob/main/Track1/Developer_Track_submodel_Values.docx)  to fill in the necessary values of the SME for the submodels. Follow the instructions below to model the AAS using AASPE

![image](https://github.com/user-attachments/assets/c343fe83-d52c-4d4d-95a8-cb553ae8b659)

#### Step 3: Save the Submodel Template
* Once you've entered all the required data, save the AAS template for future use and integration.
* File > Save your completed AAS file.

### Task 2: Using the AAS Generator to Map Data and Generate AAS Submodels
This tutorial walks you through the process of using the AAS Generator to map the data from Word documents to generate Asset Administration Shell (AAS) submodels in a JSON format. The generator the submodels comply with AAS specifications and standards.

#### Step 1: Generating the Nameplate Submodel
* Open the AAS Generator [Link](https://chatgpt.com/g/g-BcWz9NSxA-aas-generator).
* Use the [SMT_Namplate.docx](https://github.com/admin-shell-io/developer-tracks/blob/main/Track1/SMT_Namplate.docx)  Word document to map the values to the Nameplate submodel.
* Use the following prompt to map the data from the Word document and generate the Nameplate submodel:
* Prompt:Map the data provided in the Word document SMT_Namplate.docx to the respective submodel within the Asset Administration Shell (AAS). Generate the complete Technical Data submodel in compliance with AAS specifications and standards, ensuring all attributes are properly structured. Provide the output as a downloadable JSON file that includes the entire submodel, following AAS schema.
* Download the JSON file and open it using the AASPE for further validation.

#### Step 2: Generating the Technical Data Submodel
* Open the AAS Generator [Link](https://chatgpt.com/g/g-BcWz9NSxA-aas-generator).
* Use the [SMT_Techincal_Data.docx](https://github.com/admin-shell-io/developer-tracks/blob/main/Track1/SMT_Technical_data.docx)  Word document to map the values to the Technical Data submodel.
* Use the following prompt to map the data from the Word document and generate the Nameplate submodel:
* Prompt:Map the data provided in the Word document SMT_Technical_data.docx to the respective submodel within the Asset Administration Shell (AAS). Generate the complete Technical Data submodel in compliance with AAS specifications and standards, ensuring all attributes are properly structured. Provide the output as a downloadable JSON file that includes the entire submodel, following AAS schema.
* Download the JSON file and open it using the AASPE for further validation.








