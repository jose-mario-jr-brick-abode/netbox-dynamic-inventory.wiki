# 1. Overview

## 1.1. Introduction

WeWork hired Myriad (and Brick Abode, Myriad’s sub-contractor) to build the tools to improve the usability of the Oxidized deployments and the Ansible tools created in the past at scale and across all regions, generating better-automated post-execution reports

This will not only save time for WeWork, as the whole process will be automated, but also WeWork will benefit from better reports, with clear actions to be taken when necessary.

The project was completed and in this report, you will find details of how the project was executed and delivered.

## 1.2. Executive Summary

With the tool created on this project, WeWork will have improved post-execution traceability for all Ansible-based tools and the Oxidized models created, with new reports showing the user the failing nodes, the reason for the failure, and improve the process of re-running the tool once the user acted on the failure points.

For Ansible, we implemented a callback module that is triggered after each Ansible playbook run, creating both human-readable and machine-readable report files and prompting the user if the playbook should be run again for the failing devices.

For Oxidized, we improved the reports by keeping only the last status of each device logged, thus reducing the amount of information.

You can find more information about each of the reports in the Implementation section of this report.

## 1.3. Requirements

The requirements for this project were:

To improve the post-execution traceability, through automated post-execution reports for all Ansible playbooks and the Oxidized models created, showing the user the failing nodes, the reason for the failure, and improve the process of re-running the tool once the user acted on the failure points. As a configurable parameter, the user will be able to select, when running multiple playbooks, to generate one report with all the results or multiple reports, one per playbook results.

All dependencies were containerized using Docker.

The extend of the work was to identify the failing nodes. Fixing the issues was out of the scope of the tool, and will be upon the users.

We modified the legacy Ansible playbooks and the Oxidized deployment previously created on other projects to generate the post-execution reports.

On this particular project, the vendor or OS models were not relevant, and tests were performed to make sure the tool met the following expectations:

Confirm the post-execution report informs the user of the failing and successful nodes, and, on the former, the reason for the failure.
Confirm that a user can re-execute the tool with a selected set of the original inventory file without extensive technical knowledge.
1.4. Architectural Overview
The project involves delivering a tool to generate a better report after the Ansible playbooks and the Oxidized execution. This project is an extension for other projects, thus the projects receiving the extension are Oxidized, Credentials Change, and Firmware Updates. Any future Ansible project will also use this new report format.

## 1.5. Deployment

This tool is an extension for other projects, thus the deployment is still the same as the Oxidized and Ansible project: the deployment used several machines running Amazon Linux 2, each dedicated to one region related to the Oxidized and Ansible projects. Some of those machines act as Ansible controller machines running the Ansible playbooks, while others run the Oxidized tool. As the codebase was hosted in the Git repository on Brick Abode’s servers, we asked WeWork for the public SSH key for each of the Ansible controller machines to grant read permissions to the codebase repositories.

# 2. Implementation

## 2.1. Introduction

This section details the implementation of the Automated Post-Execution Reports for both Ansible and Oxidized deployments. The Executive Summary in the following subsection summarizes the implementation’s technical details. Then we present the Engineering Overview which contains details about the software validation process and how we used the Docker containers. The General Requirements subsection explains how to prepare the control machines for deployment. The remaining subsections contain implementation details about the Automated Post-Execution Report for Ansible and Oxidized, besides instructions, troubleshooting, considerations and caveats that should be taken into consideration when using the present tools.

## 2.2. Executive Summary

To improve the usability of the automation tools that rely on Ansible (e.g. credentials change and firmware update), we implemented an Ansible callback module that is triggered after each Ansible playbook run, creating both human-readable and machine-readable report files and prompting the user if the playbook should be run again for the failing devices.

This callback module will be present in the ansible-docker git repository, which is used as a git submodule in our Ansible tools. To import it in previous projects, you’ll need to pull the recent changes in the submodule and build the project Docker image.

We also improved the reports for the Oxidized project by keeping only the last status of each device logged, thus reducing the amount of information.

Before this feature was implemented, the log could have two issues: the first issue was that, if one device, for some reason, kept failing the log file could be flooded with error messages of that device; the second issue was that the log did not make it clear if a device issue was solved or not. We solved the first issue by searching the last log of each device and updating them with the new error message (a new log message is appended if no such log is found). We addressed the second issue by removing any error messages that mention devices that are working correctly.

We tested both tools extensively in our local testing environment and with real instances created by WeWork on live test sessions.

### 2.2.1. Workflow of the tool

This section describes the required steps to use the delivered tools and their expected usage.

#### 2.2.1.1. Ansible callback

First, to use this tool, you need to follow the instructions in Section 2.5.2 to import the callback to the Ansible tool. Once this is done, you can execute the playbooks of that tool normally (make sure to follow the instructions from that tool’s delivery report).

When the playbook finishes, if one or more devices have failed to execute a task, the prompt to run the playbook a second time for those devices will give the user the opportunity to address the issues on them and retry without much preparation.

The user may find more details about the failures, by accessing the folder <project_folder>/playbooks/ansible_reports/ and looking for the most recent folder created in it. That folder will contain some report files (see Section 2.5.4 for more details and examples), and two of those might help an INI file, with only the hosts that have failed, and a JSON file, with the details of each error per device.

If the user wants to check the status of each task per device, they can also look at the MD files (there will be one for each play of the playbook). These will contain formatted tables with the status of each task per device.

#### 2.2.1.2. Oxidized reports

To use this tool, you need to pull the last changes from the Oxidized v2 project repository and restart the container. You can follow the instructions in the Oxidized v2 Delivery Report.

Once this is done, you can check the logs in <oxidized_project_folder>/src/outputs/ox_failed_nodes.log. Section 2.6.5 provides some examples for a better understanding of the log file.

## 2.3. General Requirements

The tools in this project require Docker, Git, and Ansible. Besides that, this project uses WeWork’s GitHub data repository to pull the hosts’ list, the credentials to access the host devices, and the variables’ files that will be used by the Ansible playbooks. This section presents instructions on how to install Docker, Git, and Ansible on an AWS EC2 machine, and how to configure WeWork’s GitHub data repository’s API.

Follow the official instructions to install Docker on an AWS EC2 machine.  
Run the following command to install Git, Python, and Ansible on the machine:

```bash
> sudo yum install -y git \
&& sudo amazon-linux-extras install -y python3.8 \
&& (curl -s https://bootstrap.pypa.io/get-pip.py | python3.8) \
&& pip install ansible
```

## 2.4. Engineering Overview

This section presents the main points regarding our process of engineering, Software Validation, Containerization, Deployment, and Devices Access.

### 2.4.1. Software Validation

During development, the source code was constantly validated on test devices, which were production devices provided by WeWork. Due to the generic nature of the tool, we were not limited to testing against specific devices. For Ansible, we tested using the Firmware Updates playbooks, and for Oxidized we tested using the production environment with devices WeWork has in their inventory.

### 2.4.2. Containerization

Containers are especially suitable for software deployment because.

Software dependencies of one container do not interfere with the dependencies of other containers.
Once a general-purpose container infrastructure is installed, running a specific containerized app is, in general, no more difficult than running the non-containerized counterpart.
In particular, containers are a type of OS-level virtualization:

What is a container? A standardized unit of software.

More explicitly: we can package a tool, or its dependencies only, in a container. This way we can have a tool, or its dependencies, in a container with Python, Ansible, SSH, Ruby & the Puma server (for Oxidized), and anything else it needs to run. When we run such a container, the machine running it (the host) does not know about versions or custom code, for example. They are all isolated in the container. Such virtualization is very convenient to avoid dependencies’ conflict and helps us guarantee that what we developed and tested on one machine will work anywhere that has Docker. Even if WeWork changes from Amazon Linux 2 to another distribution, the container will still work.

All the code to generate such the necessary docker image is available in the Dockerfiles in the codebase. The instructions subsections for Oxidized and Ansible detail out where to find information about how to build and use the docker image.

### 2.4.3. Deployment

WeWork has two AWS virtual machines in each region, one is dedicated for the Oxidized deployment and the other to execute the Ansible playbooks.

### 2.4.4. Devices Access

Ansible:

The access to the devices in this project remains the same as the Credentials Change and Firmware Update project. This means that the Ansible playbooks access all the devices in scope through an SSH connection.

Oxidized:

This project uses the same connection as the Oxidized project. Thus, it still remains with the Oxidized models accessing all the devices in scope through an SSH connection only.

## 2.5. Ansible Automated Post-Execution Report

### 2.5.1 Introduction

With this feature, we intend to improve the use of the Ansible-docker Post-Execution Reports, regarding the readability of Ansible output, turning them into a more reliable and easy-to-consume source of information. This feature introduces three improvements:

The result status of each Ansible procedure;
Detailed error information from Ansible modules;
And automatic re-execution of the playbook with only the devices that have failed.
The goal is to improve the overall visibility of executed playbooks, in addition to fine-grained error handling. This will be achieved with formatted Markdown tables, which are more user-friendly, and with more detailed and machine-readable reports such as JSON and CSV files.

In the current state of Ansible-docker related tools, the user needs to read the Ansible terminal output for detecting both succeeded and failed tasks. As that output is not as user-friendly as it could be, nor contains useful info besides the state of each task, this usually reduces the effectiveness of Brick Abode’s assistance.

2.5.2. Implementation
We implemented the post_report.py Ansible callback plugin. This plugin will be added to the brickabode/ansible-docker docker image. To make use of it you must pull the latest version from the repository and build it with the following commands: :

```bash
> cd ~/<project_name>/ansible-docker/

> git pull

> make
```

The plugin hooks into the multiple steps of an ansible playbook execution by implementing callback methods, for instance, end of the play and end of the playbook. Ansible provides as arguments in the callback methods, the information we need in the reports, like the device names, device variables, task names, statuses, and error messages.

Besides the ability to extract this information, it is also possible to have a prompt for the user asking if they want to run the playbook again with only the failed hosts in case any of them have failed to execute a task.

### 2.5.3. Requirements

This feature doesn’t include any requirements beyond the previous versions. Thus you only need to have Docker installed in the host machine.

### 2.5.4. Instructions

As mentioned before, to use this plugin you need to make sure your ansible-docker docker image is updated running the command in Section 2.5.2.

With the updated docker image, you can run the playbook as before. Once the playbook finishes, after the PLAY RECAP section is printed, a list of report files will be shown. All of those files will be present in the directory <project_folder>/playbooks/ansible_reports/<YYYY_MM_DD_HH_mm>/ where YYYY is the year, MM the month, DD the day, HH the hour and mm the minute of the playbook execution.

Inside that directory, you will find one Markdown file for each play named as <playbook_file_name>-<play_name>-status_table.md. These files will contain a table with the task names of the play as the columns, the device names targeted by the play as the rows, and the statuses of each device per task as the values. Below the table, you will find the description of each possible status.

Each Markdown file will have its own CSV counterpart named as <playbook_file_name>-<play_name>-status_table.csv.

In case one of the devices fails to execute a task from the playbook, two other files will be created:

<playbook_file_name>-failed_hosts.ini, an Ansible inventory file with only the hosts that failed in the playbook, including their groups and user-defined variables;
And <playbook_file_name>-failed_tasks.json, with detailed information of each failure, using the following structure:

```json
[

    {

        "metadata": {

            "host": "<failed_host_name>",

            "play": "<failed_play_name>",

            "task": "<failed_task_name>",

            "play_hosts": "<failed_host_group>"

        },

        "ansible_result": {

            # default ansible output for failures including status, args and outputs

        }

    },

    … # other failures

]
```

Having a failed task will also trigger the prompt for the user asking if they want to run the playbook again only for the failed devices. This will give the opportunity to the user to address small issues in those devices. The prompt will be as the following (note that the default answer is “Y”, meaning that any answer other than “n” will be considered as a confirmation to run the playbook again):

```bash
One or more devices have failed tasks. Do you want to re-run the playbook "<playbook_file_name>" again for only these failed devices?  [Y/n]


Note: You can run it later by executing: `./run_playbook -i ansible_reports/YYYY_MM_DD_HH_mm/<playbook_file_name>-failed_hosts.ini <playbook_file_name>`
```

### 2.5.5. Examples

For the example, we are going to assume the following ansible inventory, playbook and role:

- hosts.ini:

```ini
[ciscos_local_site]
device1 ansible_host=127.0.0.1 ansible_port=5555
device2 ansible_host=127.0.0.2 ansible_port=6666
device3 ansible_host=127.0.0.3 ansible_port=7777

[ciscos:children]
ciscos_local_site
```

- cisco_set_ip_address.yml:

```yaml
---

- name: Get ip address
hosts: ciscos
  connection: local
  serial: 1
  gather_facts: no

  tasks:
  - name: Getting current ip address
    debug:
      msg: "Current ip: 192.156.91.1"

- name: Set ip address
hosts: ciscos
  connection: local
  serial: 1
  gather_facts: no

  tasks:
  - name: Becoming root
    include_role:
      name: become_root

    - name: Set ip address with root permission
    debug:
      msg: Ip address was set successfully
```

- roles/become_root/tasks/main.yml (note that one of the devices will fail to execute the first task of this role):

```yml
---
- name: Eligibility check
shell:
  cmd: /usr/bin/false
    when: "{{ inventory_hostname == 'device2' }}"

- name: Becoming root
debug:
  msg: Now you are root
```

At the end of the playbook execution, you will have an output similar to this:

```bash
        PLAY RECAP **************************************************************************
device1                    : ok=3    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
device2                    : ok=1    changed=0    unreachable=0    failed=1    skipped=0    rescued=0    ignored=0
device3                    : ok=1    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0

Report files:
ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Get ip address-status_table.md
        ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Get ip address-status_table.csv
        ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Set ip address-status_table.md
        ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Set ip address-status_table.csv

ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-failed_hosts.ini      ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-failed_tasks.json

One or more devices have failed tasks. Do you want to re-run the playbook "cisco_set_ip_address.yml" again for only these failed devices?  [Y/n]

Note: You can run it later by executing: `./run_playbook -i ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-failed_hosts.ini cisco_set_ip_address.yml`
```

After the default ansible output, there will be a list of the created report files. In this example, six report files were created. Two of those files, the ini, and the json, are meant to report the details of the failed tasks (these will not be written if no device has failed to execute a task). The other four, the md and the csv, describe the statuses of each play (not to be confused with playbook).

Since we had the failed tasks, we also get a prompt asking if the playbook should run automatically again with only the failed hosts.

#### 2.5.5.1. Report files

With the goal to improve the overall visibility of the executed playbook, the following report files are generated:

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Get ip address-status_table.md which contains the status table in md format.

```markdown
| Device  | Getting current ip address |
| ------- | -------------------------- |
| device2 | ok                         |
| device1 | ok                         |
| device3 | ok                         |

?: Ansible did not get to execute the task
ok: Task succeeded, and the device state hasn't changed
changed: Task succeeded, and the device state has changed
skipped: Task was not executed because a condition was false
failed: Failed to execute the task
unreachable: Failed to execute the task due to issues when connecting to the host
```

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Get ip address-status_table.csv which contains the status table for the play Get ip address in csv format.

```csv
Device,Getting current ip address
device2,ok
device1,ok
device3,ok
```

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Set ip address-status_table.md which contains the status table of the play Set ip address in md format.

```markdown
| Device  | Becoming root | become_root : Eligibility check | become_root : Becoming root | Set ip address with root permission |
| ------- | ------------- | ------------------------------- | --------------------------- | ----------------------------------- |
| device2 | ok            | failed                          | ?                           | ?                                   |
| device1 | ok            | skipped                         | ok                          | ok                                  |
| device3 | ?             | ?                               | ?                           | ?                                   |

?: Ansible did not get to execute the task
ok: Task succeeded, and the device state hasn't changed
changed: Task succeeded, and the device state has changed
skipped: Task was not executed because a condition was false
failed: Failed to execute the task
unreachable: Failed to execute the task due to issues when connecting to the host
```

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-Set ip address-status_table.csv which contains the status table of the play Set ip address in csv format.

```csv
Device,Becoming root,become_root : Eligibility check,become_root : Becoming root,Set ip address with root permission
device2,ok,failed,?,?
device1,ok,skipped,ok,ok
device3,?,?,?,?
```

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-failed_hosts.ini which contains the inventory with only the failed hosts in ini format for the playbook cisco_set_ip_address.yml.

```ini
[ciscos]
device2 ansible_host=127.0.0.2 ansible_port=6666
```

- ansible_reports/2022_02_11_18_50/cisco_set_ip_address.yml-failed_tasks.json which contains detailed information about the error on each host in json format for the playbook cisco_set_ip_address.yml.

```json
[
  {
    "metadata": {
      "host": "device2",
      "play": "Set ip address",
      "task": "become_root : Eligibility check",
      "play_hosts": "ciscos"
    },
    "ansible_result": {
      "changed": true,
      "stdout": "",
      "stderr": "",
      "rc": 1,
      "cmd": "/usr/bin/false",
      "start": "2022-02-11 18:51:00.581138",
      "end": "2022-02-11 18:51:00.591309",
      "delta": "0:00:00.010171",
      "msg": "non-zero return code",
      "invocation": {
        "module_args": {
          "_raw_params": "/usr/bin/false",
          "_uses_shell": true,
          "warn": false,
          "stdin_add_newline": true,
          "strip_empty_ends": true,
          "argv": null,
          "chdir": null,
          "executable": null,
          "creates": null,
          "removes": null,
          "stdin": null
        }
      },
      "stdout_lines": [],
      "stderr_lines": [],
      "_ansible_no_log": false
    }
  }
]
```

#### 2.5.5.2. Callback error log example

- ansible_reports/2022_02_11_18_50/callback_error.log which contains detailed information about errors on the callback plugin.

```log
2022-02-11 19:47:04.242 | ERROR | ansible.executor.task_queue_manager:send_callback:450 - An error has been caught in function 'send_callback', process 'MainProcess' (32860), thread 'MainThread' (140645240792896):
Traceback (most recent call last):
File "/home/user/.local/bin/ansible-playbook", line 128, in <module>
    exit_code = cli.run()
                │   └ <function PlaybookCLI.run at 0x7fea8365fee0>
                └ <ansible.cli.playbook.PlaybookCLI object at 0x7fea855f1220>
File "/home/user/.local/lib/python3.9/site-packages/ansible/cli/playbook.py", line 137, in run
    results = pbex.run()
              │    └ <function PlaybookExecutor.run at 0x7fea8365fb80>
              └ <ansible.executor.playbook_executor.PlaybookExecutor object at 0x7fea8414c940>
File "/home/user/.local/lib/python3.9/site-packages/ansible/executor/playbook_executor.py", line 120, in run
    self._tqm.send_callback('v2_playbook_on_start', pb)
    │    │    │                                     └ <ansible.playbook.Playbook object at 0x7fea832e9af0>
    │    │    └ <function TaskQueueManager.send_callback at 0x7fea8365fca0>
    │    └ <ansible.executor.task_queue_manager.TaskQueueManager object at 0x7fea8319ba60>
    └ <ansible.executor.playbook_executor.PlaybookExecutor object at 0x7fea8414c940>
File "/home/user/.local/lib/python3.9/site-packages/ansible/utils/lock.py", line 41, in inner
    return func(*args, **kwargs)
           │     │       └ {}
           │     └ (<ansible.executor.task_queue_manager.TaskQueueManager object at 0x7fea8319ba60>, 'v2_playbook_on_start', <ansible.playbook.P...
           └ <function TaskQueueManager.send_callback at 0x7fea8365fc10>
> File "/home/user/.local/lib/python3.9/site-packages/ansible/executor/task_queue_manager.py", line 450, in send_callback
    method(*new_args, **kwargs)
    │       │           └ {}
    │       └ [<ansible.playbook.Playbook object at 0x7fea832e9af0>]
    └ <bound method CallbackModule.v2_on_any of <ansible.plugins.callback.human_log.CallbackModule object at 0x7fea82c49280>>
File "/home/user/Documents/WeWork/post-execution-traceability-labs/callbacks/human_log.py", line 471, in v2_on_any
    args[999]
    └ (<ansible.playbook.Playbook object at 0x7fea832e9af0>,)
IndexError: tuple index out of range
```

### 2.5.6. Troubleshooting

If the plugin fails, the callback_error.log file (see an example in Section 2.5.5.2) will be present in the same folder as the other reports and will contain a detailed traceback of the error. If this file is present, and you want to address the error please get in contact with the Brick Abode network automation team.

## 2.6. Oxidized Automated Post-Execution Report

### 2.6.1 Introduction

With this feature we intend to improve the use of the Oxidized Post-Execution Reports, regarding the readability of the log, turning them into a more reliable and easy-consumable source of information.

Before this feature implementation, when a device fails, a log was appended to the file ox_failed_nodes.log, but if the same device fails again, another log was appended at the end of the file. It was causing a device that for some reason keeps failing for some reason, to flood the logs file, making it really hard to read. Besides that, a failing device that starts to connect successfully later was not removed from the log file, causing mismatching on the information.

This feature solves those problems by making sure that only the last device log will appear in the log file, and in case of the device passing from a failing state to a success state, it will remove the fail log. Thus, after every Oxidized session, the user will have a file log with only one failing log for each device that failed on it.

### 2.6.2. Implementation

We implemented two new scripts and one utility file:

add_fail_log.py: Adds a device to the log file, assuring that the device appears only once in the file. In case the device already has a log in it, the script updates the same line with the new connection error date and time for the device and how much time Oxidized has been trying to connect to it. It runs when the device connection fails.
remove_fail_log.py: When a device that was failing starts working, this script removes it from the log file. It runs when the device connection succeeds.
fail_log_utils.py: Includes common functions and variables, for example, the log file path, to be used in both scripts.
Both add_fail_log.py and remove_fail_log.py use a similar strategy, they look in the file for a line that contains the device hostname and IP in the following format: “hostname(IP)”.

If found, add_fail_log.py will update the line, otherwise, it will append a new log for the device at the end of the file.

On the other side, remove_fail_log.py will remove any line that matches the pattern.

### 2.6.3. Requirements

This feature doesn’t include any requirements beyond the previous versions. Thus you only need to have Docker installed and the brickabode/oxidized image in the host machine.

### 2.6.4. Instructions

Oxidized should be running to check the failing logs. If you don’t know how to install and use the Oxidized project, follow the instructions in the Oxidized v2 Delivery Report.
After the project is installed and running, you can check your devices’ fail log on the following path: oxidized/src/outputs/ox_failed_nodes.log

### 2.6.5. Examples

For the sake of exemplifying we will consider that the user has the following hosts/usc/junipers.csv file on the GitHub data repository:

```csv
device_1,1.129.234.213,47003,junos,junipers,data-center
device_2,2.129.234.213,47003,junos,junipers,data-center
device_3,3.129.234.213,47003,junos,junipers,data-center
```

On the first connection session, device_1 and device_2 failed to connect, device_3 connected successfully, after the first session the ox_failed_nodes.log file contains the following lines:

```log
2022-01-18 16:00:00 (GMT): device_1( 1.129.234.213) | JunOS | junipers | failed after trying to connect for 10.02 seconds
2022-01-18 16:00:00 (GMT): device_2( 2.129.234.213) | JunOS | junipers | failed after trying to connect for 10.01 seconds
```

On the second session, device_1 and device_2 keep failing to connect and their logs are updated, regarding the data and the time Oxidized tried to connect to it, and for how long, but this time device_3 failed as well, so a new log is appended at the end of the file, after the second session ox_failed_nodes.log contains the following lines:

```log
2022-01-18 16:05:00 (GMT): device_1( 1.129.234.213) | JunOS | junipers | failed after trying to connect for 6.04 seconds
2022-01-18 16:05:00 (GMT): device_2( 2.129.234.213) | JunOS | junipers | failed after trying to connect for 8.03 seconds
2022-01-18 16:05:00 (GMT): device_3( 3.129.234.213) | JunOS | junipers | failed after trying to connect for 9.01 seconds
```

On the third session, device_1 and device_3 keeps failing to connect, so their logs are updated,, but this time device_2 connected successfully, so its fail log is removed from the file, after the third session ox_failed_nodes.log contains the following lines:

```log
2022-01-18 16:10:00 (GMT): device_1( 1.129.234.213) | JunOS | junipers | failed after trying to connect for 4.03 seconds
2022-01-18 16:10:00 (GMT): device_3( 3.129.234.213) | JunOS | junipers | failed after trying to connect for 7.07 seconds
```

### 2.6.6. Troubleshooting

Due to some previous or manually inserted content in the ox_failed_nodes.log file, the new logs can have their format and readability harmed. Thus, we strongly recommend that you do not manually edit this file, but in case of problems with it, you should delete all its content and then run the Oxidized again.

## 2.6. Consideration and Caveats

You can find below a brief overview of some considerations regarding security measures and best practices when executing the playbooks.

- Make sure the access to the system where the playbooks are being executed is restricted only to authorized users.
- Always check the hosts.ini file and the host’s list on WeWork’s GitHub data repository and make sure that you are not making changes on undesired hosts.
- Always check the correctness of variables’ values in the group variables’ files on WeWork’s GitHub data repository.
- Always check the correctness of the credentials’ files contents, both read and read & write credentials, on WeWork’s GitHub data repository.
- If you changed a file and want to discard the changes, use git restore <file path>. This will restore the file to the last committed state.
- You should never push the files containing your secrets, like the credentials’ and variables’ files, to WeWork’s GitHub data repository before encrypting them using ansible-vault.
- Make sure to add the file server machines on the firewall rules to allow the connection from the Ansible control machines and the devices to the File Server ones.
- For Oxidized, make sure to back up old logs from <oxidized_project_folder>/src/outputs/ox_failed_nodes.log. Just remember to ensure the file still exists in that location when executing Oxidized.
- For Ansible, when you are prompted to re-run the playbook, you will need another SSH connection to the controller machine in order to perform any changes.
- For Ansible, the rotation to delete stale reports is only triggered when you execute the playbooks.

# 3. Conclusion

From the initial project discussion, we were able to finalize all milestones listed in the Requirements section and achieve the desired goal of generating a better-automated post-execution output statement, providing easy-to-read reports, informing the user of the failing nodes and the reason for failing.

Different meetings were hosted with WeWork to ensure the tools met their expectations. Security concerns were also taken into consideration as keeping the best interest of WeWork in mind.

All documentation and codebase were shared with WeWork.

# 4. References

▪ [1] AWS. Docker basics for Amazon ECS, link

▪ [2] Docker, What is a container, link

| Myriad360 | Page of | 03-07-2022 |
| --------- | ------- | ---------- |
