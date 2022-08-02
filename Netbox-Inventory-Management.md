``Technical docs, what endpoints are being used, extracted from DR``

# Table of Contents 

1. Overview
1.1. Introduction
1.2. Executive Summary
1.3. Requirements
1.4. Architectural Overview
1.5. Deployment
2. Implementation
2.1. Introduction
2.2. Executive Summary
2.2.1. Workflow of the tool
2.2.1.1. Ansible
2.2.1.2. Oxidized
2.3. General Requirements
2.4. Engineering Overview
2.4.1. Software Validation
2.4.2. Containerization
2.4.3. Deployment
2.4.4. Devices Access
2.4.4.2. Oxidized
2.5. Inventory Management
2.5.1 Introduction
2.5.2. Implementation
2.5.3. Requirements
2.5.4. Instructions
2.5.4.1 Ansible
2.5.4.2 Oxidized
2.5.5. Examples
2.5.5.1 Ansible
2.5.5.2 Oxidized
2.5.6. Troubleshooting
2.6. Consideration and Caveats
3. Conclusion
4. References

# 1. Overview 

## 1.1. Introduction 
WeWork hired Myriad (and Brick Abode, Myriad’s subcontractor) to build a tool for the Netbox Inventory Management project that generates an inventory list of devices from the Netbox API. This inventory list will be used by Oxidized and by the Ansible playbooks.
This will not only save time for WeWork, as the whole process will be automated, but also WeWork will benefit from an inventory list both dynamic and always updated.
The project was completed and in this report, you will find details of how the project was executed and delivered.


## 1.2. Executive Summary 
 
With the tool created on this project, WeWork will have a dynamic inventory list with all the needed devices fetched from Netbox API. This tool is used on the Ansible-based tools (Credentials Change and Firmware Update project) and the Oxidized models.
The tool accesses the Netbox API filtering by region, device types, and roles to generate the correct list of devices to be used by Oxidized or the Ansible playbooks. 
For Ansible, we updated the playbook that was fetching and parsing the inventory devices from WeWork GitHub data repository to parse the information from the Netbox API. Once this project is delivered, WeWork’s GitHub data repository will continue to be used only to parse the variables and the device's credentials.
For Oxidized, we updated the inventory list of the devices that were fetching and parsing from the WeWork GitHub data repository to parse the information from the Netbox API. Once this project is delivered, the WeWork GitHub data repository will continue to be used only to parse the device credentials.
You will find detailed information on the [Implementation](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#bookmark=id.sf746tl98l70) section of this report.

## 1.3. Requirements 
This project’s requirement was to create an inventory management solution to improve the usability of the Oxidized deployment and Ansible-based tools, by connecting them dynamically to the source of truth to inventory data for WeWork’s network devices’: Netbox.
In addition to improving the usability of the tools, this also removes data duplication from the user-flow, as the existing inventory was stored in GitHub, statically. 

## 1.4. Architectural Overview 
 
The project involves delivering a tool that generates an inventory list of devices parsed from the Netbox API.  
 
The Ansible Playbooks and the Oxidized tool were using an inventory file parsed from the WeWork GitHub data repository, which needed to be updated manually by the WeWork team.
 
This project is an extension of the other projects. The goal is to improve the generation of the inventory files used for both the Oxidized and the Ansible projects. Thus, the projects receiving the extension are Oxidized, Credentials Change, and Firmware Updates. Any future Ansible project will also use this new feature.

## 1.5. Deployment 
 
This tool is an extension for other projects, thus the deployment is still the same as the Oxidized and Ansible projects: the deployment used several machines running Amazon Linux 2, each dedicated to one region related to the Oxidized and Ansible projects. Some of those machines act as Ansible controller machines running the Ansible playbooks, while others run the Oxidized tool. As the codebase was hosted in the Git repository on Brick Abode’s servers, we asked WeWork for the public SSH key for each of the Ansible controller machines to grant read permissions to the codebase repositories.


# 2. Implementation 

## 2.1. Introduction 
This section details the implementation of the Netbox Inventory Management tool for both Ansible and Oxidized deployments. The [Executive Summary](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#bookmark=kix.hddw2nwxij7x) in the following subsection summarizes the implementation’s technical details. Then we present the [Engineering Overview](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#bookmark=id.nx0cvshocbf6) which contains details about the software validation process and how we used the Docker containers. The [General Requirements](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#bookmark=kix.kg6h2lllobum) subsection explains how to prepare the control machines for deployment and the Netbox tool to be used. The remaining subsections contain implementation details about the inventory generation, besides instructions, troubleshooting, considerations, and caveats that should be taken into consideration when using the present tools. 

## 2.2. Executive Summary
To improve the usability of the automation tools that rely on Ansible (e.g. Credentials Change and Firmware Update), we implemented a new module to create the inventory file with the devices from Netbox. 
The Ansible playbooks use the hosts.ini file as the inventory list of devices to be executed. Ansible has available a Netbox collection that connects to Netbox API and generates the inventory dynamically on each playbook execution. This allows the inventory to be always updated, however, it does not allow the user to analyze the inventory list and check if it is appropriate, and also might cause unnecessary overhead on multiple playbook executions.
Besides that, this collection does not allow the automation to parse all the information that some playbooks need, for instance: local or data center devices. Moreover, the application of the desired filters (i.e: vendors, regions, names) on the official collection is overcomplex.
Thus, we implemented a new custom module that abstracts the grouping filters by device vendors and roles and allows the user to set in a simple way other filters (see [Implementation](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.rpa1kwxjn8wz) section for details). This common module is shared between the Ansible projects and the  Oxidized deployments.
For Ansible projects, we updated the get_inventory_file.yml playbook to generate the hosts.ini file with the devices present on Netbox. The hosts.ini  file is not created during the execution of other playbooks, since the user might not want to execute the playbooks for all the devices. Additionally, for the Firmware Update project, the user needs to set manually the File Server host, since it is absent on Netbox. Thus, the get_inventory_file.yml file needs to be executed before other playbooks using the desired filter to generate the device list of interest. 
This playbook is present in the Credentials Change and Firmware Update project and it uses a common module present in the ansible-docker git repository, which is used as a git submodule in our Ansible tools. To import it in previous projects, you’ll need to pull the recent changes in the submodule and build the project Docker image.
We also improved the Oxidized project by fetching the information from Netbox API. Oxidized executes the backup of the devices on the inventory periodically, considering the interval defined on Oxidized’s configuration. The standard behavior of Oxidized is to be always running. Thus, the inventory created for Oxidized is refreshed every 50 minutes automatically, keeping the inventory file updated.
We tested both tools extensively in our local environment with a Netbox read-only token provided by the WeWork team and with the WeWork team on live test sessions.

### 2.2.1. Workflow of the tool

This section describes the required steps to use the delivered tools and their expected usage.

#### 2.2.1.1. Ansible 

First, to use this tool, you need to follow the commands in the [Instructions](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.c6d3byyqph8c) to update the module used on the Ansible tool. 
Once this is done, you need to set the <project_folder>/playbooks/config_var/vars.yml with the information related to the Netbox API URL, the Netbox token, and the filters to be applied on the requests. Details about each variable are provided in the [Implementation](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.rpa1kwxjn8wz) Section. 
After you set the Netbox information, you can execute the <project_folder>/playbooks/get_inventory_file.yml playbook to generate the <project_folder>/playbooks/hosts.ini file updated with the devices fetched from Netbox.

#### 2.2.1.2. Oxidized 
To use this tool, you need to pull the last changes from the Oxidized v2 project repository and restart the container. You can follow the [Instructions](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.c6d3byyqph8c) to do this.
Once the repo is updated, you need to set the Netbox information on the ~/oxidized/src/vars.yml file. You need to provide the region, the Netbox API URL, and the Netbox token. Details about each variable are provided in the [Implementation](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.rpa1kwxjn8wz) Section. 
After that, you can start Oxidized again, and it should start fetching the device list from the Netbox API.
