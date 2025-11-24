# Kernseife BTP App Installation Guide

## Prerequisits

### Required BTP Resources
- BTP Sub-Account with Cloud Foundry enabled
- min. 2 GB of Application Runtime
- A *HANA Cloud* instance which can be used for a HDI Container

### Required Subscriptions
- SAP Build Work Zone, standard edition  Plan: Standard (Application)

### Required Services
| Service Name | Technical Name | Plan | Note |
|--------------|----------------|------|------|
| SAP HANA Schemas & HDI Containers | `hana` | hdi-shared | - |
| Authorization and Trust Management Service | `xsuaa` | application | Always Free |
| HTML5 Application Repository Service | `html5-apps-repo` | app-host | Always Free |
| Destination Service | `destination` | lite | Always Free |
| Application Autoscaler | `autoscaler` | standard | Always Free |
| Cloud Logging | `cloud-logging` | dev | Use "standard" plan for Production |

> 💡 While the legacy Application Logging Service is supported, we recommend using Cloud Logging as it's the strategic successor. Learn more in this [SAP Community Blog Post](https://community.sap.com/t5/technology-blog-posts-by-sap/from-application-logging-to-cloud-logging-service-innovation-guide/ba-p/13938380).


## Build & Deploy

1. Login to your CF CLI
2. Setup CAP (Optional, in case you already did CAP Typescript)
   You can find the official guides [here](https://cap.cloud.sap/docs/get-started/#setup) and [here]      (https://cap.cloud.sap/docs/node.js/typescript#enable-typescript-support).

   Basically you have to run:
   ```bash
   npm add -g @sap/cds-dk
   npm i -g typescript ts-node tsx
   ```
3. Install dependencies and build:
   ```bash
   npm install
   npm run mbt
   ```
4. Choose your deployment target:

   For development:
     ```bash
     npm run deploy-dev
     ```
   For production:
     ```bash
     npm run deploy-production
     ```

> [!NOTE]
> These differentiate between the mta parameters usind a different db service name (to easily spot production tenants, which.. helps not deleting
> those by accident).
> Also production tenants use different service plans (e.g. standard in  cloud-logging).
> Feel free to check and adjust that in your .mtaext files.


### GitHub Actions Deployment
We provide a GitHub Actions workflow for automated builds and deployments following [CAP's continuous deployment guidelines](https://cap.cloud.sap/docs/releases/aug25#continuous-deployments).

Required GitHub Environment Setup:
<img width="1191" height="871" alt="image" src="https://github.com/user-attachments/assets/602b5de0-a4e3-4dbf-a035-4cf82c5eb85c" />

Successful Deployment Example:
<img width="1444" height="91" alt="image" src="https://github.com/user-attachments/assets/629bc8a8-ca23-48f0-9077-0e9614f672be" />

### Post-Deployment Setup
Assign your user to the role `kernseife-admin-${space}` (space name dependent)

## SAP Build Work Zone Configuration
As we don't use a standalone approuter we use the integrated one inside workzone.
Technically you can also use a standalone approuter and a launchpad, but we suggest using workzone as it makes all the role, tile, etc. management way easier.
If your BTP Subaccount doesn't have a Workzone Subscription already, you need to add it.
Make sure your Subbaccount as the Plan "standard (Application)" and not "standard" assigned.
Step 1 of this Guide explains it nicely:
https://developers.sap.com/tutorials/spa-configure-workzone..html

> [!NOTE]
> If you don't have a custom IdP Tenant, I suggest getting one, otherwise the Workzone Subscription might fail.
> As a customer/partner I don't think you can even have a BTP Account without one anyway. Feel free to correct me on this.

### Setup Steps
1. Create new Site in Work Zone
2. Update HTML5 App Repository in Channel Manager
3. Import Kernseife Apps from Content Explorer
4. Configure Roles (recommended over "Everyone" role)
   - Create custom role 
   - Assign apps to role
   - Link role to site via Site Studio => Role Assignments

Don't forget to assign your user to that role. Otherwise you will wonder for hours why you can't see any apps. True story.

Feel free to now define Groups and assign Apps to them.


Congratulations, you should now be able to use your Kernseife BTP Tenant!

## Initial Kernseife Setup
1. Open the "Settings" App
2. Click on the "Initial Setup" Button
3. Press Ok
4. Click on "Edit"
5. Change the Customer details
6. Add a System

> [!IMPORTANT]
>Keep in mind, if you deviate from the Ratings provided by us, some features will not be available anymore (e.g. Default Classification Logic).

## Import Initial Default Classification
If you want to use the default Classification as a start point, please open the "Jobs Import/Export" App and import this [zip file](https://github.com/SAP/project-kernseife/raw/refs/heads/main/externalClassification_External.zip) using the "Import" action.

<img width="534" height="212" alt="image" src="https://github.com/user-attachments/assets/fc989295-7cc8-4381-a05e-3b1dc8b6b24c" />
