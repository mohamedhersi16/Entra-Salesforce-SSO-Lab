# Entra ID SSO and user provisioning with Salesforce

In this home lab I connected Microsoft Entra ID to Salesforce for a fictional healthcare company, Kestrelwood Health. Employees sign in to Salesforce with their Microsoft account, and Entra ID creates and deactivates Salesforce accounts for them.

It builds on my [Kestrelwood Hybrid Identity Lab](https://github.com/mohamedhersi16/kestrelwood-hybrid-identity-lab), where I synced an on-premises Active Directory domain to Entra ID.

## Environment

| Item | Details |
|---|---|
| Identity provider | Microsoft Entra ID, free plan |
| Application | Salesforce Developer Edition |
| Directory | Active Directory on DC01 (Windows Server 2022), synced with Entra Connect |
| Sign-in test user | Jordan Reyes, IT |
| Provisioning test user | Maya Collins, HR |

## How it works

Single sign-on and provisioning do different jobs. Single sign-on proves who someone is. Provisioning makes sure they have an account to land in, and shuts it off when they no longer need it.

I used two enterprise applications in Entra ID:

| Application | Job | Method |
|---|---|---|
| Salesforce | Signs users in | SAML 2.0 |
| Salesforce Provisioning | Creates, updates and deactivates accounts | Entra's built-in Salesforce connector |

When Jordan opens Salesforce and picks Entra ID, Salesforce sends him to Microsoft. He enters his password and approves an MFA prompt. Microsoft then sends Salesforce a signed message saying who he is, and Salesforce matches it to his account. Salesforce never sees his Microsoft password.

## Part 1: Single sign-on with SAML

### 1. Tell Entra ID where Salesforce is

I created a non-gallery application in Entra ID, chose SAML, and entered my Salesforce My Domain address in two fields:

- Identifier: names the application the sign-in message is meant for.
- Reply URL: the address Entra ID sends that message to.

![SAML configuration in Entra ID](screenshots/01-entra-saml-config.png)

### 2. Tell Salesforce to trust Entra ID

I downloaded the Federation Metadata XML from Entra ID and uploaded it to Salesforce under Single Sign-On Settings. The file holds Entra ID's sign-in address and the certificate Salesforce uses to check that each message is genuine.

I set two values by hand:

- Entity ID: the same address as the Identifier in Entra ID. The two must match.
- SAML Identity Type: Federation ID, so Salesforce finds users by that field.

![SSO settings in Salesforce](screenshots/02-salesforce-sso-settings.png)

### 3. Add Entra ID to the login page

In My Domain, I turned on Entra ID as a sign-in option. I left the standard login form on so an admin can still get in if single sign-on breaks.

![Login page with the Entra ID option](screenshots/03-login-page-entra-button.png)

### 4. Give Jordan access

I assigned Jordan to the application in Entra ID, then created his Salesforce account by hand so I could test sign-in before setting up provisioning. His Federation ID is his Entra ID sign-in name, which is how Salesforce links the two accounts.

![Jordan assigned in Entra ID](screenshots/04-jordan-assigned.png)
![Jordan's Federation ID in Salesforce](screenshots/05-jordan-federation-id.png)

### 5. Test the sign-in

In a private browser window, Jordan signed in through Entra ID, approved the MFA prompt, and reached the Salesforce home page, which greets him by name.

![Jordan signed in to Salesforce](screenshots/06-jordan-signed-in.png)

## Part 2: Account provisioning

### 1. Connect Entra ID to Salesforce

I added the Salesforce app from the Entra gallery and named it Salesforce Provisioning. It connects with a Salesforce admin username, password and security token. The first connection test failed (see Problems and fixes). After the fix, it passed.

![Connection test passed](screenshots/07-connection-test-success.png)

### 2. Joiner: create Maya's account

I assigned Maya to the application with the Standard Platform User role, which sets her Salesforce profile. I then ran Provision on demand, which processes one user right away. All four steps passed. Entra ID created her Salesforce account, filled in her details, and Salesforce lists her as active.

![Maya assigned with a role](screenshots/08-maya-assigned.png)
![Provisioning steps passed](screenshots/09-maya-provision-success.png)
![Attributes sent to Salesforce](screenshots/10-maya-attributes.png)
![Maya's account in Salesforce](screenshots/11-maya-in-salesforce.png)

### 3. Leaver: deactivate Maya's account

I removed Maya's assignment and ran Provision on demand again. The scope check shows a warning because she is no longer assigned, which is expected here. Entra ID then changed her `IsActive` value from true to false. Salesforce kept her record but unchecked Active, so she can no longer log in.

![IsActive changed to false](screenshots/12-maya-isactive-false.png)
![Maya inactive in Salesforce](screenshots/13-maya-inactive.png)

## Problems and fixes

| Problem | Cause | Fix |
|---|---|---|
| The gallery Salesforce app had no SAML option | Entra ID set it up with OpenID Connect | Created a non-gallery application for SAML |
| Jordan's password was unknown | It was not recorded after the earlier lab | Reset it in Active Directory, then ran `Start-ADSyncSyncCycle -PolicyType Delta` to sync |
| Salesforce emailed Jordan a verification code he could not receive | His lab address has no inbox. Adding my IP address as a trusted range did not stop the prompt | Changed the email on his Salesforce account to an inbox I control and left his Federation ID alone |
| Entra ID's connection test failed with `InvalidCredentials` | Salesforce was blocking the login method the connector uses | Turned on SOAP API login in Salesforce |

The trusted range I tried for Jordan's verification code:

![Trusted IP range in Salesforce](screenshots/14-network-access.png)

The connection test took the most troubleshooting. The error blamed the credentials, but I had just confirmed the password by signing in with it.

![InvalidCredentials error in Entra ID](screenshots/15-connection-test-failed.png)

I created a permission set with Use Any API Auth and assigned it to the admin account, but the test still failed. Salesforce's Login History then showed the reason: "Failed: SOAP Login Disabled."

![Login History showing the cause](screenshots/16-login-history-soap-disabled.png)

I enabled SOAP API login under User Interface settings, and the next test passed.

## What I'd do differently in production

- Replace the SOAP login. Salesforce plans to retire it in the Summer '27 release, so a long-term setup needs an OAuth connection.
- Connect with a dedicated integration account that has only the permissions it needs. I used my own admin account here.
- Assign access by group. The free Entra ID plan only allowed me to assign users one at a time.
- Turn on scheduled provisioning. I ran each change on demand to see the result right away.
- Assign each employee to both applications, so the same person gets an account and can sign in to it. I tested the two parts with different users.
