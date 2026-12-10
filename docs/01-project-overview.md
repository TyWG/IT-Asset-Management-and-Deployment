# Project Overview and Requirements

## 1. Project Background

This project involved implementing an automated software deployment process to support the organisation's IT asset management requirements.

A senior manager requested an updated asset register within a short timeframe. To support this requirement, I investigated how the organisation could use its existing Active Directory infrastructure to deploy the Parago asset management agent across its computers.

The aim was to improve visibility of the organisation's IT estate while reducing the time and manual effort involved in installing software on individual devices.

## 2. Project Objectives

The main objectives were:

- Improve the accuracy and visibility of the organisation's IT asset register.
- Deploy the Parago asset management agent automatically using Group Policy.
- Reduce the need for manual software installation on individual computers.
- Verify successful installation and communication with the asset management platform.
- Consider information security when deciding which devices should be included in automated deployment.
- Support ongoing IT maintenance and business continuity through improved asset information.

## 3. Requirements

The implementation needed to meet the following requirements:

- Obtain the Parago installation package from the organisation's secure web application platform.
- Configure a Group Policy Object (GPO) to deploy the software.
- Apply the deployment to the appropriate Active Directory Organisational Unit (OU).
- Ensure computers within the deployment scope could install the software automatically.
- Verify that the software was installed and that the agent successfully communicated with the Parago platform.
- Handle server asset information separately to avoid automatically collecting potentially sensitive server information.

## 4. Deployment Scope

The automated deployment was configured for all computers within the designated **Computers OU** in Active Directory.

The deployment used an Assigned software installation policy through Group Policy.

Servers were excluded from the automated asset collection approach and were added to the Parago platform manually. This allowed the organisation to maintain control over which server information was recorded.

## 5. Stakeholders and Communication

The project was requested by a senior manager who required an updated asset register within a short timeframe.

I communicated with the manager to discuss the implementation approach and ensure it followed organisational policies.

After completing the work, I emailed the manager to confirm the task had been completed and provided the requested documentation.

## 6. Expected Outcomes

The expected outcomes included:

- A more comprehensive view of the organisation's computer assets.
- Automated deployment of the Parago agent to computers within the designated OU.
- Reduced manual installation effort.
- Confirmation that deployed agents were successfully communicating with the asset management platform.
- Improved ability to identify missing, misconfigured or unused devices.
- Better information to support maintenance, business continuity and disaster recovery planning.

## 7. Skills and Experience Developed

This project provided practical experience in:

- Active Directory administration.
- Group Policy Management.
- Automated software deployment.
- Windows infrastructure administration.
- IT asset management.
- Software deployment verification.
- Security-conscious information management.
- Technical documentation and stakeholder communication.

## 8. Reflection

This project helped develop my understanding of how Active Directory and Group Policy can be used to automate routine IT administration tasks.

It also highlighted the importance of considering information security when implementing asset management solutions. Although automated asset collection improves visibility, sensitive information must be handled carefully and in accordance with organisational policies.

The project demonstrated how automation can improve efficiency while supporting more effective IT asset management.
