
# Automated IT Asset Management and Software Deployment

## Project Overview

This project documents the implementation of an automated software deployment process using Microsoft Active Directory Group Policy, alongside the use of centralised asset management software.

The objective was to improve the organisation's visibility of its IT estate by deploying the Parago asset management agent across computers within a designated Active Directory Organisational Unit (OU).

Rather than manually installing the software on individual devices, Group Policy was used to automate deployment, reducing manual effort and helping ensure consistent installation across the deployment scope.

## Project Objectives

- Automate software deployment across computers within a designated Active Directory OU.
- Improve visibility and management of organisational IT assets.
- Verify successful software installation and communication with the asset management platform.
- Apply security-conscious decisions when handling server asset information.
- Support IT maintenance, business continuity and disaster recovery planning through improved asset visibility.

## Technologies and Tools

- Microsoft Active Directory
- Group Policy Management
- Group Policy Objects (GPO)
- Windows Server
- Microsoft Installer (MSI) deployment
- Parago Asset Management

## Implementation Summary

### 1. Active Directory and Group Policy Configuration

Created a dedicated Group Policy Object named `SOFTWARE - PARAGO` using Group Policy Management.

Configured the policy under:

`Computer Configuration → Policies → Software Settings → Software Installation`

The MSI installation package was assigned through Group Policy, and the GPO was linked to the Computers OU.

### 2. Automated Software Deployment

Obtained the Parago installation package from the organisation's secure web application platform.

The assigned deployment allowed computers within the designated OU to install the software automatically through Group Policy, avoiding the need for manual installation on each device.

### 3. Installation and Communication Verification

Successful deployment was checked using several methods:

- Confirming the software appeared in Programs and Features.
- Checking that the Parago agent service was running through Services.
- Confirming that devices appeared in the Parago web application after the installed agent successfully transmitted asset information.

The appearance of a device in the Parago platform provided confirmation that the agent had installed and successfully communicated with the service.

### 4. Security and Asset Management

Server assets were added manually rather than included in the automated deployment.

This decision was made to avoid automatically collecting and transmitting potentially sensitive server information. Manual entry allowed the organisation to control which server information was recorded in the asset management platform, in line with its security standards and policies.

The resulting asset visibility also helped identify devices that were missing, misconfigured or no longer in use.

## Supporting Documentation

Detailed documentation is available below:

1. [Project Overview and Requirements](docs/01-project-overview.md)
2. [Active Directory and GPO Configuration](docs/02-active-directory-and-gpo.md)
3. [Software Deployment and Verification](docs/03-software-deployment-and-verification.md)
4. [Security and Asset Management](docs/04-security-and-asset-management.md)


## Evidence

The following evidence supports the implementation and delivery of this project. Screenshots are organised into categories to demonstrate the technical configuration, deployment process, asset management outcomes and project communication.

### 1. Group Policy Configuration

Screenshots demonstrating the creation and configuration of the `SOFTWARE - PARAGO` Group Policy Object, including the software installation settings and deployment scope.

[View Group Policy Evidence](evidence/01-group-policy/)

### 2. Software Deployment and Verification

Screenshots demonstrating the software installation process, including verification through Programs and Features and Windows Services.

[View Software Deployment Evidence](evidence/02-software-deployment/)

### 3. Asset Management

Screenshots demonstrating the Parago asset management platform and the visibility of successfully registered devices.

[View Asset Management Evidence](evidence/03-asset-management/)

### 4. Project Communication

Redacted screenshots demonstrating the original management request, project communication and confirmation of task completion.

[View Project Communication Evidence](evidence/04-project-communication/)


## Skills Demonstrated

- Active Directory administration
- Group Policy configuration
- Automated software deployment
- Windows Server administration
- IT asset management
- Software installation verification
- Security-conscious asset management
- Technical documentation
- Communication and task prioritisation

## Project Outcome

The project established an automated method of deploying the Parago asset management agent to computers within the designated Active Directory OU.

It improved the organisation's visibility of its IT assets while reducing the need for individual manual installations. The approach to server asset management also demonstrated the importance of considering information sensitivity when implementing asset collection processes.

## Professional Development

This project strengthened my practical experience in Windows infrastructure administration, Active Directory and Group Policy. It also developed my understanding of how asset visibility, controlled information collection and effective IT asset management contribute to an organisation's wider security and business continuity objectives.
