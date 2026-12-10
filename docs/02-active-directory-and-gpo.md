# Active Directory and GPO Configuration

## 1. Overview

To automate the deployment of the Parago asset management agent, I used Microsoft Active Directory and Group Policy Management.

The objective was to configure a Group Policy Object (GPO) that would allow the software to be installed automatically on computers within the designated Active Directory Organisational Unit (OU).

This approach avoided the need to manually install the application on each computer.

## 2. Obtaining the Installation Package

The Parago installation package was downloaded as a Microsoft Installer (MSI) file from the organisation's secure web application platform.

The MSI package was used as the software installation source for the Group Policy deployment.

## 3. Creating the Group Policy Object

Using Group Policy Management on the server, I created a new Group Policy Object.

The GPO was named:

`SOFTWARE - PARAGO`

This provided a dedicated policy for managing the Parago software deployment.

## 4. Configuring Software Installation

The software deployment was configured within the following Group Policy path:

`Computer Configuration → Policies → Software Settings → Software Installation`

The MSI installation package was added to the Software Installation policy.

The deployment method was configured as **Assigned**.

This allowed the software to be automatically installed on computers within the scope of the linked Group Policy.

## 5. Linking the GPO to the Computers OU

After configuring the software installation policy, I linked the `SOFTWARE - PARAGO` GPO to the designated **Computers OU** in Active Directory.

The deployment scope covered all computers within this OU.

Using the OU ensured that the deployment was applied to the intended group of computers rather than requiring individual configuration on each device.

## 6. Deployment Approach

The deployment used Group Policy to automate the installation process.

Once the policy was applied to computers within the designated OU, the software could be installed automatically without requiring manual installation on every individual machine.

This approach helped maintain consistency and reduced the administrative effort involved in deploying the application across the organisation.

## 7. Outcome

The Group Policy configuration provided a centralised method of deploying the Parago asset management agent.

The use of a dedicated GPO and the Computers OU allowed the deployment to be managed through existing Active Directory infrastructure.

The successful installation and communication of the agent were subsequently verified, as documented in the software deployment and verification section.

## 8. Skills Demonstrated

- Microsoft Active Directory administration.
- Group Policy Management.
- Group Policy Object creation and configuration.
- Active Directory Organisational Units.
- MSI software deployment.
- Automated Windows software installation.
- Centralised IT administration.
