# 1. Introduction

WeWork hired Myriad (and Brick Abode, Myriad’s subcontractor) to build a tool for the Netbox Inventory Management project that generates an inventory list of devices from the Netbox API. This list will be used by Oxidized and by the Ansible playbooks.

This will not only save time for WeWork, as the whole process will be automated, but also WeWork will benefit from an inventory list both dynamic and always updated.

This tool is used on the **Ansible-based tools** (Credentials Change and Firmware Update project) and the **Oxidized** models. It accesses the Netbox API filtering by region, device types, and roles to generate the correct list of devices to be used by Oxidized or the Ansible playbooks.

In addition to improving the usability of the tools, this also removes data duplication from the user-flow, as the existing inventory was stored in GitHub, statically.

## 2 Deployment

This tool is an extension for other projects, thus the deployment is still the same as the Oxidized and Ansible projects: the deployment used several machines running Amazon Linux 2, each dedicated to one region related to the Oxidized and Ansible projects. Some of those machines act as Ansible controller machines running the Ansible playbooks, while others run the Oxidized tool. As the codebase was hosted in the Git repository on Brick Abode’s servers, we asked WeWork for the public SSH key for each of the Ansible controller machines to grant read permissions to the codebase repositories.

# 3. Implementation

## 3.1. Introduction

This section details the implementation of the Netbox Inventory Management tool for both Ansible and Oxidized deployments. The **Executive Summary** in the following subsection summarizes the implementation’s technical details.

Then we present the **Engineering Overview** which contains details about the software validation process and how we used the Docker containers.

The **General Requirements** subsection explains how to prepare the control machines for deployment and the Netbox tool to be used. The remaining subsections contain implementation details about the inventory generation, besides instructions, troubleshooting, considerations, and caveats that should be taken into consideration when using the present tools.

## 3.2. Executive Summary

Ansible has available a Netbox collection that connects to Netbox API and generates the inventory dynamically on each playbook execution. This allows the inventory to be always updated, however, it does not allow the user to analyze the inventory list and check if it is appropriate, and also might cause unnecessary overhead on multiple playbook executions.

Besides that, this collection does not allow the automation to parse all the information that some playbooks need, for instance: local or data center devices. Moreover, the application of the desired filters (i.e: vendors, regions, names) on the official collection is overcomplex.

Thus, we implemented a new custom module that abstracts the grouping filters by device vendors and roles and allows the user to set in a simple way other filters (see **Implementation** section for details). This common module is shared between the Ansible projects and the Oxidized deployments.

### 3.2.1. Workflow of the tool

This section describes the required steps to use the delivered tools and their expected usage.

#### 2.2.1.1. Ansible

First, to use this tool, you need to follow the commands in the **Instructions** to update the module used on the Ansible tool.

Once this is done, you need to set the `<project_folder>/playbooks/config_var/vars.yml` with the information related to the Netbox API URL, the Netbox token, and the filters to be applied on the requests. Details about each variable are provided in the **Implementation** Section.

After you set the Netbox information, you can execute the `<project_folder>/playbooks/get_inventory_file.yml` playbook to generate the `<project_folder>/playbooks/hosts.ini` file updated with the devices fetched from Netbox.

#### 2.2.1.2. Oxidized

To use this tool, you need to pull the last changes from the Oxidized v2 project repository and restart the container. You can follow the **Instructions** to do this.

Once the repo is updated, you need to set the Netbox information on the `~/oxidized/src/vars.yml` file. You need to provide the region, the Netbox API URL, and the Netbox token. Details about each variable are provided in the **Implementation** Section.

After that, you can start Oxidized again, and it should start fetching the device list from the Netbox API.

## 3.3. Engineering Overview

This section presents the main points regarding our process of engineering, **Software Validation**, **Deployment**, and **Devices Access**.

### 3.3.1. Software Validation

During development, the source code was validated with a Netbox token provided by WeWork, this token was generated from the WeWork’s Netbox instance used in the production environment.

For Ansible, we tested using the Firmware Updates repository. For both Ansible and Oxidized projects, we fetched the devices from the regions AMER and LATAM.

### 3.3.2. Deployment

WeWork has two AWS virtual machines in each region, one is dedicated for the Oxidized deployment and the other for executing the Ansible playbooks.

### 3.3.3. Devices Access

#### 3.3.3.1. Ansible

The access to the devices in this project remains the same as the Credentials Change and Firmware Update project. This means that the Ansible playbooks access all the devices in scope through an SSH connection.

#### 3.3.3.2. Oxidized

This project uses the same connection as the Oxidized project. Thus, it still remains with the Oxidized models accessing all the devices in scope through an SSH connection only.

## 3.4. Inventory Management

### 3.4.2. Implementation

This tool was implemented considering Netbox as the source of information.

As this feature will be shared among Ansible projects and Oxidized projects, we created a new repository to be used as a submodule on the projects. This new repo, named `ansible-netbox-inventory`, contains the main functionalities to make requests to the Netbox API in order to fetch devices applying the user-defined filters.

As Netbox contains a huge list of devices that is not in scope for the Ansible or Oxidized project, some pre-defined filters were defined with the WeWork team:

- Active: only devices with an IP address and with an “Active” status in Netbox can be matched;
- Roles: access-blade, access-chassis, access-switch, backbone-router, border-router, console-server, core-switch, distribution-switch, fwaas, firewall, isp-switch, management-switch, router, and wireless-controller;
- Regions: AMER, APAC, EMEA, and LATAM. This is a dynamic filter, and the user can select one or more regions on the configurations files that are described with more details on the **Instructions**;
- Vendors: Brocade, Cisco, Juniper, Fortinet, Opengear, Palo-Alto, and Ruckus SmartZone. For Ansible, the user can select one or more vendors on the configuration file. Oxidized will use all these vendors. More details are in the **Instructions** section.

#### 3.4.2.1. Ansible

The **Credentials Change** and **Firmware Update** projects are using the `ansible-docker` repo as a submodule and it was updated with the `ansible-netbox-inventory` repo which contains the core functionality of the Netbox connection, and the main filters as described above.

The `<project_folder>/playbooks/get_inventory_file.yml` playbook uses the`<project_folder>/ansible-docker/roles/netbox_data/tasks/get_hosts.yml` role that calls the ansible-netbox-inventory common module. To execute this playbook and generate the inventory file, the`<project_folder>/playbooks/config_var/vars.yml` needs to be updated considering the following template:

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

The `api_url` must contain the main URL WeWork’s Netbox instance. The `netbox_token` must contain the **read-only** token generated as described in the **General Requirements** section.

The `regions` can be set with one or more regions described in the filters above. It should be set in a list format (e.g. **[amer, latam]**). If it is left empty (i.e. **[ ]**), all regions will be considered.

Similar to the regions field, the `vendors`' field can be a set of vendors (e.g. **[ciscos, junipers]**) or an empty list (i.e. **[ ]**) which would match all vendors suitable for the automation tools.

All the following fields that start with “name\_” are filters that use the name of the device in Netbox; they will only be used if set to a non-empty string. It’s important to note that:

- These filters also consider the trailing indices in the devices’ name (e.g. the “-1” in “slc03-distro-1”);
- All filters are case-insensitive.

The `name_equals_to` field will only match a device to which the name is equal to this value.

The `name_not_equals_to` field will, as the name suggests, match any device to which the name is **not** equal to this value.

The `name_contains` field will match devices that contain this value. This field is especially useful to select some devices whose names match the device role like **distro**, **isp**, **core**, and **console**.

The `name_not_contains` field is the negative filter of the `name_contains` field.

The `name_starts_with` field will match devices to which the name starts with this value. This filter can be used to fetch only the devices of the specified city or site (e.g. **nyc** or **nyc144**).

The `name_not_starts_with` field is the negative filter of the `name_starts_with` field.

The `name_ends_with` field will match devices to which the name ends with this value. It can be used to select devices with no indices at the end (e.g. **console**).

The `name_not_ends_with` field is the negative filter of `name_ends_with`.

After you set the Netbox configuration, you can execute the `<project_folder>/playbooks/get_inventory_file.yml` playbook to generate the `<project_folder>/playbooks/hosts.ini` file. Follow the **Instructions** for more details.

#### 3.4.2.2. Oxidized

The Oxidized project was updated to use the `ansible-netbox-inventory` repo that contains the core functionality of the Netbox connection, and the main filters as described above. The `netbox_inventory.py` is a Python script that uses the `ansible-net-inventory` common module to fetch the information from Netbox and parses the inventory list with the Oxidized expected format.

In the `~/oxidized/src/vars.yml` file the user needs to set the Netbox URL (`netbox_url`) and the read-only Netbox token (`netbox_token`) as the following example:

```yaml
- netbox_url: https://netbox.weworkers.io/

- netbox_token: xxxxxxxx

- region: [amer, latam]
```

Also, the user can set the region with one or more regions in a list format (i.e: **[amer, latam]**).

Oxidized runs on a container that has a cron job that is executed every 50 minutes. Thus, the inventory file will be refreshed in this period of time.

### 3.4.3. Requirements

This tool only requires the Netbox configuration on the projects. The **General Requirements** explain how to generate the Netbox read-only token to be used on the projects.

Apart from that, all the requirements remain the same that the previous versions. Thus, you only need to have **Docker** installed in the host machine and the repo projects updated and configured.

# 4. Conclusion

From the initial project discussion, we were able to finalize all milestones listed in the Requirements section and achieve the desired goal of connecting the Oxidized deployment and the Ansible-based tools dynamically to Netbox.

Different meetings were hosted with WeWork to ensure the tools met their expectations. Security concerns were also taken into consideration keeping the best interest of WeWork in mind.

All documentation and codebase were shared with WeWork.
