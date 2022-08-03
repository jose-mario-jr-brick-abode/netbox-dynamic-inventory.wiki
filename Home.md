Welcome to the netbox-dynamic-inventory wiki!

This is a presentation of the new proccess:

guide, basically the plan of action: (work after the structure is completed)

It will show us how to do the proccess of translating the documentation to the new structure and how to build new documentation:

- CTRL + A, CTRL + C in delivery report;
- CTRL + V in confluence DR page for specific project

---

confluence:
user guide
quickstart
instructions

github wiki:
technical background,
code architecture

no rework, just move stuff

take a look on two reports at once and what is duplicated should be in a new page (eg. bt-ansible)

talk about each section, this one is here, this one is there, this one is deleted because it was bt-ansible, and so on

Netbox Inventory Deployment report:

1. Overview
   1.1. Introduction
   1.2. Executive Summary
   1.3. Requirements
   1.4. Architectural Overview
   1.5. Deployment

For this whole chapter, we should filter out most of the text to be used in a new chapter called "Overview" in the general page;
After that we could have project-specific overviews, and it should be included in the github's wiki

2. Implementation: Wiki
   2.1. Introduction: Wiki
   2.2. Executive Summary: Wiki
   2.2.1. Workflow of the tool: confluence
   2.2.1.1. Ansible: confluence
   2.2.1.2. Oxidized: confluence
   2.3. General Requirements: confluence
   2.4. Engineering Overview: Wiki
   2.4.1. Software Validation: Wiki
   2.4.2. Containerization: Wiki
   2.4.3. Deployment: Wiki
   2.4.4. Devices Access: Wiki
   2.4.4.2. Oxidized: Wiki
   2.5. Inventory Management: Wiki
   2.5.1 Introduction: Wiki
   2.5.2. Implementation: Wiki
   2.5.3. Requirements: Wiki
   2.5.4. Instructions: confluence
   2.5.4.1 Ansible: confluence
   2.5.4.2 Oxidized: confluence
   2.5.5. Examples: confluence
   2.5.5.1 Ansible: confluence
   2.5.5.2 Oxidized: confluence
   2.5.6. Troubleshooting: confluence
   2.6. Consideration and Caveats: confluence
3. Conclusion: confluence
4. References: wiki

---

There's no way to have a generic framework for all of the projects, so we need to focus on doing the work one project at a time

We won't rework the whole documentation, but we need to analyze each word we put in there

Each project has it's things, and I'd advise to just write the docs with the DRY concept in mind, and with the focus that a non-technical user may be the one reading the confluence page

For normal projects, we will constantly be pointing to other sections, like bt-ansible and netbox inventory management, because they are building blocks that we use for the other projects (something like shared modules).

### Netbox inventory management

We should have These indexes:

- General Requirements
- Instructions
  - Ansible
  - Oxidized
- Examples
  - Ansible
  - Oxidized
- Troubleshooting
- Consideration and Caveats

They can be copied directly from the delivery report, but some work should be done on top of it to make it more refined for the medium. The idea to express in confluence is: that a non-technical user will set up the tool, we should leave there all the information that they need to make it work.

### W3C MIST

Here we will point to others in the middle of the text. In this project, we need to set up bt-ansible, Netbox Inventory, and other parts of the general documentation.
In the project-specific text, we should have a summary like that:

- MIST \*
- Examples
- Troubleshooting
- Consideration and Caveats

\*For the first item, "MIST", we should explain how to use each playbook, what it does, and so on. The idea is to copy the Delivery Report's text and adapt it to be more pragmatic, and not focused on the implementation.

Some of the Chapters from its delivery report should be higher in the hierarchy because they can be reused for other projects, one of them is inside the following chapter:

- General requirements

Here is where the users set up their configuration for the GitHub Data Repository and the MIST API Configuration.
