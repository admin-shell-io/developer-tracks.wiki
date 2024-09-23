## Table of Contents
* [Motivation](#Motivation)
* [Overview](#Overview)
* [Target Group](#Target-Group)
* [Prerequisites](#Prerequisites)
* [Tutorial](#Tutorial)
* [Links](#Links)
* [Communication](#Communication)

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
AAS Developers, AAS Implementation Experts, Product Managers


***
## Prerequisites
1. Laptop
2. Installed AASX Package Explorer (You can install it from [here](https://github.com/eclipse-aaspe/package-explorer/releases/tag/v2024-06-10.alpha))

<img width="634" alt="image" src="https://github.com/user-attachments/assets/e3e7d3df-9e61-4c01-b424-03cd0eb3992c">


3. REST API Client (e.g., [Postman](https://www.postman.com/downloads/), [Insomnia](https://insomnia.rest/download), [Bruno](https://www.usebruno.com/downloads))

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
* Choose a product (an asset) for which you would like to model an AAS.
* Download the [Template_AASX_File](https://github.com/admin-shell-io/developer-tracks/blob/main/track2/TemplateAAS.aasx) and open it with the package explorer.
* Use save as to save the file with different name. (Go to File -> Save as...)
* Enable the Edit mode. (Go to Workspace -> Edit)

![image](https://github.com/user-attachments/assets/c30cd0e3-7d84-4e33-ba29-e67120411a6c)

*  Define your own identifiers for following entities (mandatory):
1. AAS Id
2. AAS IdShort
3. AssetInformation/GlobalAssetId
4. Submodel Identifiers of all the submodels (Use the button "Rename" to change the identifier.)

![image](https://github.com/user-attachments/assets/bf985bcb-583d-4f0d-8296-45731d27e74e)

* Now fill out the information about your asset in the submodels.
* Please make sure to change below properties:
        * Manufacturer Logo
        * Product Image
        * Product Name
        * PCF Value

* To add a thumbnail to the AAS
1. Click on "Supplemental files"
2. On the right panel, select the file to be added, select "Embed as thumbnail" as shown in the screenshot below:

Please note "Target filename" gets automatically filled out.
![image](https://github.com/user-attachments/assets/e8a9544c-c35c-4216-9b10-6f4407016b41)

3. Click on "Add file to package". The file gets listed under "Supplemental files".
4. Save the AASx file (File -> Save or Ctrl + S)
5. Disable the edit mode (Workspace -> Edit) to see the added thumbnail.

* To add a file to any AAS-file element
1. Please make sure that you are in the edit mode.
2. Select the file element to which you want to add a file.
3. On the right panel, in the end, "File -> Supplemental file assistance -> Action", click on "Select source file".

![image](https://github.com/user-attachments/assets/76b1c331-ed55-40f3-b2ca-b6eccf044c87)

4. Once the file is selected, click on "Add or update to AASX"

![image](https://github.com/user-attachments/assets/661dcf20-f5dc-4e70-a17e-fedd4b2d4c37)

5. Save the AASx file (File -> Save or Ctrl + S)
6. Double click on the file element to see the attached file.

### Task 2: Deploy the AAS into one of the AAS repositories
Once the AAS is modelled completely, upload the file at 
https://industrialdigitaltwin.sharepoint.com/:f:/r/sites/TechDays2024-DeveloperTracks/Freigegebene%20Dokumente/AASX%20Files?csf=1&web=1&e=SZM6GF or send it juilee.tikekar@idtwin.org, and contact one of the co-ordinators to deploy it in the repository.

### Task 3: Add/Remove your component into the Control Cabinet
* Create a QR code of the "GlobalAssetId" of your shell.
* Open the [scanner app](https://dpp40-2-v2.industrialdigitaltwin.org/app/), preferably on mobile and click on Add component.
* Scan the generated QR code of your product.
* The AAS of your product will automatically be added to the Control cabinet. Please check the PCF Viewer for the same.
* Similarly the your product can also be removed from the cabinet.

**Note**: Please make sure not to remove other products.

* To view the calculated PCF value, please turn the upper right switch of the PCF Viewer as shown in the screenshot below:
<img width="945" alt="image" src="https://github.com/user-attachments/assets/5408636f-da5c-4beb-9c59-39d766b66303"> 
     
***
## Links
* PCF Viewer: https://techday1-pcfviewer.admin-shell-io.com/pcf2
* Scanner App: https://dpp40-2-v2.industrialdigitaltwin.org/app/
* AAS Registry: https://techday1-registry.admin-shell-io.com/
* AAS Repos: 
1. https://techday1-repo1.admin-shell-io.com/
2. https://techday1-repo2.admin-shell-io.com/
3. https://techday1-repo3.admin-shell-io.com/
* QR Code Generator: https://www.qrcode-generator.de/

***
## Communication
An MS Teams channel has been created under "IDTA MS Teams" to communicate among the participants with regards to this developer-track as below:

<img width="204" alt="image" src="https://github.com/user-attachments/assets/850c207f-fa4d-4d89-9abf-94be0803dabe">


