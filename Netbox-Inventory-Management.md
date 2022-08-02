`Technical docs, what endpoints are being used, extracted from DR`
` This first stage is just transferring the text from dr to here`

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
Thus, we implemented a new custom module that abstracts the grouping filters by device vendors and roles and allows the user to set in a simple way other filters (see [Implementation](https://docs.google.com/document/d/1miIm21V1MWFXN2bUsrTKgR2AHwGrGsDrU7Qzhl3lABs/edit#heading=h.rpa1kwxjn8wz) section for details). This common module is shared between the Ansible projects and the Oxidized deployments.
For Ansible projects, we updated the get_inventory_file.yml playbook to generate the hosts.ini file with the devices present on Netbox. The hosts.ini file is not created during the execution of other playbooks, since the user might not want to execute the playbooks for all the devices. Additionally, for the Firmware Update project, the user needs to set manually the File Server host, since it is absent on Netbox. Thus, the get_inventory_file.yml file needs to be executed before other playbooks using the desired filter to generate the device list of interest.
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

## 2.3. General Requirements

The tools in this project are extensions of the Firmware Update, Credentials Change, and Oxidized projects. All the requirements for the Ansible and Oxidized projects remain the same. Thus, the only requirement is to have them updated.

You can refer to the [Instructions](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#id.w30ghjhucw4y) section to update these tools. However, if you want to execute a fresh installation, you can follow the instructions on the Oxidized v2 Delivery Report and Ansible Credentials Change Delivery Report.

Apart from that, these tools use Netbox API as a source of information. Thus, the user needs to provide access for the Netbox API setting a token. Follow the steps to set this:

1. Open the Netbox tool on the Web Browser and inform the credentials

2. On the top-right corner, click on the user name > Profile > API Tokens

![API Tokens Print](https://user-images.githubusercontent.com/110418301/182353389-249df163-d885-40de-a3f8-ebb8d06188da.png)

3. Click on the Add a Token button.

4. Leave the Key field empty to generate a new token automatically, unselect the Write enabled option, and add the Description: “Ansible and Oxidized inventory generation”. Then, click on the Create button.

![create key print](https://user-images.githubusercontent.com/110418301/182353284-a31c5d21-1581-4266-8e66-1e7e996dca55.png)

5. On the next screen, you will have the generated token key to be used on the configuration of the tools.

![image](https://user-images.githubusercontent.com/110418301/182353484-9065e2dc-965e-47ae-a04c-25a184d6a16c.png)

All these images are taken from the demo.netbox.dev tool.

## 2.4. Engineering Overview

This section presents the main points regarding our process of engineering, [Software Validation](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#id.jyj9fvkgdcvf), [Containerization](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#id.gpak679adt18), [Deployment](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#kix.tjcpgpq17ud0), and [Devices Access](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#kix.ez6l6n7fkeio).

### 2.4.1. Software Validation

During development, the source code was validated with a Netbox token provided by WeWork, this token was generated from the WeWork’s Netbox instance used in the production environment.

For Ansible, we tested using the Firmware Updates repository. For both Ansible and Oxidized projects, we fetched the devices from the regions AMER and LATAM.

### 2.4.2. Containerization

Containers are especially suitable for software deployment because.

Software dependencies of one container do not interfere with the dependencies of other containers.
Once a general-purpose container infrastructure is installed, running a specific containerized app is, in general, no more difficult than running the non-containerized counterpart.
In particular, containers are a type of OS-level virtualization:

What is a container? A standardized unit of software.

More explicitly: we can package a tool, or its dependencies only, in a container. This way we can have a tool, or its dependencies, in a container with Python, Ansible, SSH, Ruby & the Puma server (for Oxidized), and anything else it needs to run. When we run such a container, the machine running it (the host) does not know about versions or custom code, for example. They are all isolated in the container. Such virtualization is very convenient to avoid dependencies’ conflict and helps us guarantee that what we developed and tested on one machine will work anywhere that has Docker. Even if WeWork changes from Amazon Linux 2 to another distribution, the container will still work.

The instructions on how to build the images are provided on the Oxidized v2 and Firmware Update / Credentials Change Delivery Reports.

### 2.4.3. Deployment

WeWork has two AWS virtual machines in each region, one is dedicated for the Oxidized deployment and the other for executing the Ansible playbooks.

### 2.4.4. Devices Access

#### 2.4.4.1. Ansible

The access to the devices in this project remains the same as the Credentials Change and Firmware Update project. This means that the Ansible playbooks access all the devices in scope through an SSH connection.

#### 2.4.4.2. Oxidized

This project uses the same connection as the Oxidized project. Thus, it still remains with the Oxidized models accessing all the devices in scope through an SSH connection only.

## 2.5. Inventory Management

### 2.5.1 Introduction

With this feature, we intend to improve the use of the Ansible and Oxidized inventory list using the Netbox API as a source of information. This feature introduces two improvements:

The Ansible projects that are using the common module can generate an updated list of inventory from the Netbox;
The Oxidized project will automatically update the devices list from the Netbox API.
The goal is to improve the inventory list of devices generation, which was previously updated manually by the WeWork team on the GitHub data repository.

### 2.5.2. Implementation

This tool was implemented considering Netbox as the source of information.

As this feature will be shared among Ansible projects and Oxidized projects, we created a new repository to be used as a submodule on the projects. This new repo, named ansible-netbox-inventory, contains the main functionalities to make requests to the Netbox API in order to fetch devices applying the user-defined filters.

As Netbox contains a huge list of devices that is not in scope for the Ansible or Oxidized project, some pre-defined filters were defined with the WeWork team:

Active: only devices with an IP address and with an “Active” status in Netbox can be matched;
Roles: access-blade, access-chassis, access-switch, backbone-router, border-router, console-server, core-switch, distribution-switch, fwaas, firewall, isp-switch, management-switch, router, and wireless-controller;
Regions: AMER, APAC, EMEA, and LATAM. This is a dynamic filter, and the user can select one or more regions on the configurations files that are described with more details on the [Instructions](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#h.c6d3byyqph8c);
Vendors: Brocade, Cisco, Juniper, Fortinet, Opengear, Palo-Alto, and Ruckus SmartZone. For Ansible, the user can select one or more vendors on the configuration file. Oxidized will use all these vendors. More details are in the [Instructions](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#h.c6d3byyqph8c) section.

#### 2.5.2.1. Ansible

The Credentials Change and Firmware Update projects are using the ansible-docker repo as a submodule and it was updated with the ansible-netbox-inventory repo which contains the core functionality of the Netbox connection, and the main filters as described above.

The <project_folder>/playbooks/get_inventory_file.yml playbook uses the <project_folder>/ansible-docker/roles/netbox_data/tasks/get_hosts.yml role that calls the ansible-netbox-inventory common module. To execute this playbook and generate the inventory file, the <project_folder>/playbooks/config_var/vars.yml needs to be updated considering the following template:

```yaml
#Netbox

- api_url: https://netbox.weworkers.io/

- netbox_token: xxxxxxxxx

# if regions is left empty, all regions suitable for automation

#   will be fetched: amer, latam, emea and apac

- regions: []

# if vendors is left empty, all vendors suitable for automation

# will be fetched: ciscos (it will create the groups "ciscos" and "cisco_wlcs'), junipers, palos, brocades, opengears and fortinets

- vendors: []

- name_equals_to: ''

- name_not_equals_to: ''

- name_contains: ''

- name_not_contains: ''

- name_starts_with: '' # "lax7"

- name_not_starts_with: ''

- name_ends_with: ''

- name_not_ends_with: ''
```

The api_url must contain the main URL WeWork’s Netbox instance. The netbox_token must contain the read-only token generated as described in the [General Requirements](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#h.4t9xbvih4m77) section.

The regions can be set with one or more regions described in the filters above. It should be set in a list format (e.g. [amer, latam]). If it is left empty (i.e. [ ]), all regions will be considered.

Similar to the regions field, the vendors' field can be a set of vendors (e.g. [ciscos, junipers]) or an empty list (i.e. [ ]) which would match all vendors suitable for the automation tools.

All the following fields that start with “name\_” are filters that use the name of the device in Netbox; they will only be used if set to a non-empty string. It’s important to note that:

These filters also consider the trailing indices in the devices’ name (e.g. the “-1” in “slc03-distro-1”);
All filters are case-insensitive.
The name_equals_to field will only match a device to which the name is equal to this value.

The name_not_equals_to field will, as the name suggests, match any device to which the name is not equal to this value.

The name_contains field will match devices that contain this value. This field is especially useful to select some devices whose names match the device role like distro, isp, core, and console.

The name_not_contains field is the negative filter of the name_contains field.

The name_starts_with field will match devices to which the name starts with this value. This filter can be used to fetch only the devices of the specified city or site (e.g. nyc or nyc144).

The name_not_starts_with field is the negative filter of the name_starts_with field.

The name_ends_with field will match devices to which the name ends with this value. It can be used to select devices with no indices at the end (e.g. console).

The name_not_ends_with field is the negative filter of name_ends_with.

After you set the Netbox configuration, you can execute the <project_folder>/playbooks/get_inventory_file.yml playbook to generate the <project_folder>/playbooks/hosts.ini file. Follow the [Instructions](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#h.c6d3byyqph8c) for more details.

#### 2.5.2.2. Oxidized

The Oxidized project was updated to use the ansible-netbox-inventory repo that contains the core functionality of the Netbox connection, and the main filters as described above. The netbox_inventory.py is a Python script that uses the ansible-net-inventory common module to fetch the information from Netbox and parses the inventory list with the Oxidized expected format.

In the ~/oxidized/src/vars.yml file the user needs to set the Netbox URL (netbox_url) and the read-only Netbox token (netbox_token) as the following example:

```yaml
- netbox_url: https://netbox.weworkers.io/

- netbox_token: xxxxxxxx

- region: [amer, latam]
```

Also, the user can set the region with one or more regions in a list format (i.e: [amer, latam]).

Oxidized runs on a container that has a cron job that is executed every 50 minutes. Thus, the inventory file will be refreshed in this period of time.

### 2.5.3. Requirements

This tool only requires the Netbox configuration on the projects. The [General Requirements](https://github.com/jose-mario-jr-brick-abode/netbox-dynamic-inventory/wiki/Netbox-Inventory-Management/_edit#h.4t9xbvih4m77) explain how to generate the Netbox read-only token to be used on the projects.

Apart from that, all the requirements remain the same that the previous versions. Thus, you only need to have [Docker](https://www.google.com/url?q=https://www.docker.com/resources/what-container&sa=D&source=editors&ust=1659439473793373&usg=AOvVaw3bmYhVBIv2NHEZJAa2RayH) installed in the host machine and the repo projects updated and configured.

### 2.5.4. Instructions

These instructions assume that the projects are already set up on the machines, and updated. If you are aiming for a new deployment, please, first, refer to the Oxidized v2 Delivery Report and/or Credentials Change, Firmware Update Delivery Report.

#### 2.5.4.1 Ansible

In order to update the Ansible projects, the user needs to change to the directory of the project and execute the following steps:

1. Update the repository in the home directory. Replace the <project_name> with credentials-change or firmware-update accordingly:

```bash
> cd ~/<project_name>
> git stash 
> git pull
> git submodule update --init --recursive
> git stash apply
> make
```

| <img src="https://user-images.githubusercontent.com/110418301/182354690-c33fb430-44e4-418e-a86a-5149506a2385.png" alt="drawing" width="60"/> | These commands might cause some conflict, due to local changes on the configuration for instance, that needs to be solved manually. |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |

2. Set the Netbox configuration and any desired filter on the <project_folder>/playbooks/config_var/vars.yml:

```yaml
> vim ~/<project_name>/playbooks/config_vars/vars.yml

- api_url: https://netbox.weworkers.io/

- netbox_token: xxxxxxxxx

- regions: [amer,latam]

- vendors: []

- name_equals_to: ""

- name_not_equals_to: ""

- name_contains: ""

- name_not_contains: ""

- name_starts_with: ""

- name_not_starts_with: ""

- name_ends_with: ""

- name_not_ends_with: ""
```

3. Run the <project_folder>/playbooks/get_inventory_file.yml:

```bash
> cd ~/<project_name>/playbooks/
> ./run_playbook get_inventory_file.yml
```

4. Check the generated <project_folder>/playbooks/hosts.ini:

```bash
> cd ~/<project_name
>/playbooks/> vim hosts.ini
```

#### 2.5.4.2 Oxidized

In order to update the Oxidized project, the user needs to change to the project directory and execute the following steps:

1. Stop any running Oxidized instance:

```bash
> cd ~/oxidized
> ./stop_oxidized.sh
```

2. Update the Oxidized repository:

```bash
> cd ~/oxidized
> git stash 
> git pull
> git submodule update --init
> git stash apply
```

| <img src="https://user-images.githubusercontent.com/110418301/182354690-c33fb430-44e4-418e-a86a-5149506a2385.png" alt="drawing" width="60"/> | These commands might cause some conflict, due to local changes on the configuration for instance, that needs to be solved manually. |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |

3. Set the Netbox configuration on the ~/oxidized/src/vars.yml file:

```yaml
> vim ~/oxidized/src/vars.yml
- netbox_url: https://netbox.weworkers.io/
- netbox_token: xxxxxxxx
- region: [amer, latam]
```

4. Start the Oxidized instance:

```bash
> cd ~/oxidized
> ./start_oxidized.sh
```

5. Check Oxidized logs and the devices that were retrieved:

```bash
> docker logs oxidized_1 -f
```

### 2.5.5. Examples

This section provides some quick examples on how to apply the Netbox filters for Ansible projects, and the expected results of the playbooks and Oxidized execution.

#### 2.5.5.1 Ansible

In summary, the user needs to update the project repository folder, set the Netbox information, generate the inventory file using the playbook, then execute any desired playbook. Here is an example of the necessary commands considering the Firmware Update project:

1. Synchronize the local and remote GitHub data repositories

```bash
> cd ~/firmware-update
> git stash 
> git pull
> git submodule update --init --recursive
> git stash apply
> make
```

2. Setting the Netbox information on playbooks/config_vars/vars.yml file. Assuming that we want to get all the Juniper devices on the AMER region, which starts with the name LAX7, we would need to set the regions, vendors and name_starts_with fields like this:

```yaml
> vim ~/firmare-update/playbooks/config_vars/vars.yml

- api_url: https://netbox.weworkers.io/

- netbox_token: ef40lodksm39snd93md9m3md93m

- regions: [amer]

- vendors: [junipers]

- name_equals_to: ""

- name_not_equals_to: ""

- name_contains: ""

- name_not_contains: ""

- name_starts_with: "LAX7"

- name_not_starts_with: ""

- name_ends_with: ""

- name_not_ends_with: ""
```

3. Now, you can generate the inventory file from Netbox executing the following playbook:

```bash
> cd ~/firmware-update/playbooks/

> ./run_playbook get_inventory_file.yml
PLAY [Create inventory file from Netbox] ****************************************************************************

TASK [Generate inventory file] ****************************************************************************

TASK [netbox_data : Getting inventory from netbox] ****************************************************************************ok: [localhost -> localhost]


PLAY RECAP ****************************************************************************

localhost                  : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

The playbook will pull the Juniper hosts from the AMER region that starts with LAX7, and save them in the hosts.ini in the following format:

```ini
[ciscos_local_site]

[ciscos_data_center]

[cisco_wlcs_local_site]

[cisco_wlcs_data_center]

[opengears_local_site]

[opengears_data_center]

[junipers_local_site]
lax7-34a-0_10.60.250.95_   ansible_host=10.60.250.95  ansible_port=22
lax7-34b-0_10.60.250.96_   ansible_host=10.60.250.96  ansible_port=22
lax7-35a-0_10.60.250.97_   ansible_host=10.60.250.97  ansible_port=22
lax7-35b-0_10.60.250.98_   ansible_host=10.60.250.98  ansible_port=22
lax7-36a-0_10.60.250.115_  ansible_host=10.60.250.115 ansible_port=22
lax7-36b-0_10.60.250.116_  ansible_host=10.60.250.116 ansible_port=22
lax7-core-0_10.60.21.255_  ansible_host=10.60.21.255  ansible_port=22
lax7-distro-0_10.60.250.1_ ansible_host=10.60.250.1   ansible_port=22
lax7-isp01-0_10.60.250.3_  ansible_host=10.60.250.3   ansible_port=22
lax7-isp02-0_10.60.250.4_  ansible_host=10.60.250.4   ansible_port=22
lax7-mgmt01-0_10.60.250.5_ ansible_host=10.60.250.5   ansible_port=22

[junipers_data_center]

[brocades_local_site]

[brocades_data_center]

[palos_local_site]

[palos_data_center]

[fortinets_local_site]

[fortinets_data_center]

[zonedirectors_local_site]

[zonedirectors_data_center]

[ciscos:children]
ciscos_local_site
ciscos_data_center

[cisco_wlcs:children]
cisco_wlcs_local_site
cisco_wlcs_data_center

[opengears:children]
opengears_local_site
opengears_data_center

[junipers:children]
junipers_local_site
junipers_data_center

[brocades:children]
brocades_local_site
brocades_data_center

[palos:children]
palos_local_site
palos_data_center

[fortinets:children]
fortinets_local_site
fortinets_data_center

[zonedirectors:children]
zonedirectors_local_site
zonedirectors_data_center
```

The hosts.ini file is used to separate devices by groups and subgroups, and it is consumed by all playbooks. For instance, the juniper_set_firmware_update.yml playbook expects to find a group named [junipers] inside the hosts.ini file, and in this case, it has the local_site and data_center child group.

#### 2.5.5.2 Oxidized

After setting the Netbox configuration, the user can check the Docker logs to see the devices and processes that Oxidized is running.

This is a sample output:

Check Oxidized logs and the devices that were retrieved:

```log
> docker logs oxidized_1 -f
Identity added:  '/root/.ssh/bt-ansible-rsa' (/root/.ssh/bt-ansible-rsa)
Identity added:  '/root/.ssh/id_rsa' (/root/.ssh/id_rsa)
Identity added: /root/.ssh/vagrant_insecure_rsa (/root/.ssh/vagrant_insecure_rsa)
# github.com:22 SSH-2.0-babeld-4f04c79d
Matched key - github added as known_hosts!
# github.com:22 SSH-2.0-babeld-4f04c79d
* Started cron
I, [2022-03-15T20:24:06.128371 #1]  INFO -- : Oxidized starting, running as pid 1
I, [2022-03-15T20:24:06.139426 #1]  INFO -- : lib/oxidized/nodes.rb: Loading nodes
I, [2022-03-15T20:24:06.140295 #1]  INFO -- : lib/oxidized/nodes.rb: Loaded 3702 nodes
```

### 2.5.6. Troubleshooting

#### 2.5.6.1. Ansible

For Ansible, in case any of the playbooks fail execution, you can find the execution logs under the path: ~/<project_name>/playbooks/logs. This should give enough input to troubleshoot the failing playbooks and/or devices.

Ansible-based tools (e.g. Credentials Change and Firmware Updates) have a logging plugin that keeps track of each playbook execution with detailed information about the playbook, devices, and variables. For more detailed information, you can refer to the Improve Post-execution Traceability Deployment Report.

If further assistance is needed, you should compress the logs directory and share them with Brick Abode either via email or Slack. You could save the logs in a zip file, indicating region, vendor, type of credential change, and date using the following command:

```bash
> cd ~/<project_name>/playbooks/
> zip -r <region>_<vendor>_<type>_<date>.zip logs/
```

#### 2.5.6.2. Oxidized

For Oxidized, you can check if it is running using:

```bash
> docker ps
```

The results will be similar to the following one:

```bash
CONTAINER ID   IMAGE           COMMAND                  CREATED         STATUS         PORTS          NAMES
b26991077817   oxidized_1   "/bin/bash /etc/serv..."   5 seconds ago   Up 4 seconds   0.0.0.0:8889->8888/tcp, :::8889->8888/tcp   oxidized_1
```

If you need, you can save the logs and send them to BrickAbode team using the container’s name from the NAMES column above, on the command:

```bash
> docker logs oxidized_1 >& oxidized.stdout.log 2>& oxidized.stderr.log
```

You can see Oxidized logs using the command:

```bash
> docker logs -f oxidized_1
```

To check the devices that are failing, check the report using:

```bash
> cat ~/oxidized/src/outputs/ox_failed_nodes.log
```

## 2.6. Consideration and Caveats

You can find below a brief overview of some considerations.

Make sure the access to the systems is restricted only to authorized users.
Always make sure that the names of the regions match the ones on Netbox and the ~/BT-Ansible/variables/region/ GitHub data repository.
Make sure that the Netbox token is read-only and has no expiration date. Otherwise, it will need an update on the tools with a new token.

# 3. Conclusion

From the initial project discussion, we were able to finalize all milestones listed in the Requirements section and achieve the desired goal of connecting the Oxidized deployment and the Ansible-based tools dynamically to Netbox.

Different meetings were hosted with WeWork to ensure the tools met their expectations. Security concerns were also taken into consideration keeping the best interest of WeWork in mind.

All documentation and codebase were shared with WeWork.

# 4. References

▪ [1] Docker, What is a container, [link](https://www.google.com/url?q=https://www.docker.com/resources/what-container&sa=D&source=editors&ust=1659439473827457&usg=AOvVaw2ucvQTXBGhqwWNc_pg-fR7)
