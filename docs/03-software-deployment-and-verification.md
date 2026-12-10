# Software Deployment and Verification

## 1. Overview

Following the configuration of the Group Policy Object, the next stage was to deploy the Parago asset management agent to computers within the designated Active Directory Organisational Unit (OU).

The deployment used the Assigned software installation method through Group Policy, allowing the installation process to be automated rather than requiring manual installation on individual computers.

## 2. Software Deployment

The Parago installation package was obtained as an MSI file from the organisation's secure web application platform.

The package was added to the `SOFTWARE - PARAGO` Group Policy Object and deployed to computers within the linked Computers OU.

This approach allowed the software to be installed automatically through the existing Active Directory and Group Policy infrastructure.

## 3. Installation Verification

After deployment, I used several methods to confirm that the software had installed successfully.

### Programs and Features

I checked Programs and Features on computers within the deployment scope to confirm that the Parago software appeared in the installed applications list.

### Windows Services

I also checked `services.msc` to confirm that the Parago agent service was present and running.

This provided an additional indication that the installed agent was operating as expected.

## 4. Asset Management Platform Verification

The final verification stage involved checking the Parago web application.

Once the installed agent successfully communicated with the platform and transmitted its asset information, the device appeared in the Parago web application.

The appearance of a device in the platform therefore provided confirmation that the agent had installed successfully and had communicated with the asset management service.

I also checked the recorded device information, including its building and room details, to help confirm that the asset information was being displayed correctly.

## 5. Deployment Results

The deployment provided a centralised and automated method of installing the Parago asset management agent across computers within the designated OU.

The verification process confirmed successful installation through the Windows application list, the running agent service and the appearance of devices within the Parago platform following successful communication.

## 6. Benefits of the Approach

Using Group Policy for software deployment provided several benefits:

- Reduced the need for manual installation on individual computers.
- Provided a consistent deployment method across the designated OU.
- Allowed the deployment to be managed centrally through Active Directory.
- Supported improved visibility of organisational IT assets.
- Provided multiple methods of checking successful installation and agent communication.

## 7. Skills Demonstrated

- Automated software deployment.
- Group Policy software installation.
- Windows application verification.
- Windows Services administration.
- Asset management platform verification.
- Troubleshooting and deployment validation.
