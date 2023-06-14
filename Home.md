Welcome to the SecureVPNConfig wiki!

I am a Solutions Architect for a startup Cyber Security organization.  As part of my role, I have an extensive lab setup running multiple instances of Active Directory, several security products, Azure AD Connect, and a CA environment.

I test our products, the configuration, and build sample environments to test product functionality, look at new features, and test configurations similar to customers.

One of the challenges that I have is often solving a problem requires certain timelines.  I must have access to my lab environment 24/7.  While I work from home, I enjoy travelling, and can certainly working remote as long as I can maintain reliable connectivity to my environment.  As of this writing, my lab currently has 25+ servers running 24/7 plus various other servers as needed to complete additional tasks.

My configuration for remote access used to consist of WireGuard with port forwarding configure in my firewall, along with open ports for my self-hosted password manager.  This is certainly not an ideal configuration from a security standpoint.  Several issues exist with this configuration, first, there are open ports on the firewall, second, the distribution of VPN connectivity for Wireguard if there are multiple users is not secure as the configuration file for a user is in plain text.  This is not a criticism of Wireguard, just of the distribution of the config for a given user.

## A Secure solution

To fix this, the following goals had to be met:

- No port forwarding
- User authentication (via Azure AD Tenant)
- Multi-factor authentication
- Low/No cost
- Relatively small footprint

All of this was acheived using Cloudflare Tunnels, TwinGate, AzureAD, and Active Directory, Guacamole (via cloudflare).

Active Directory is certainly not required but necessary in my environment for the tasks I have to complete.

Once setup, a user connects as follows:

- Open a chosen url (myvpn.company.com)
- Authenticate using AzureAD + MFA
- Get to the Twingate webpage
- Login to the VPN and connect.

To set this up in your environment, you will need the following:

- A Cloudflare account (A free option is available and will support this configuration)
- Twingate account
- AzureAD (M365 developer instance is sfree and sufficient for this solution.  Support up to 25 users)
- Something running docker (Synology, RaspberryPi, etc.)

Optional items (used in my setup, I will cover them later i the instructions):

- Active Directory (Optional)
- Azure AD Connect (Optional)

## Steps to setup

1. Enroll and deploy Micrsoft M365 Azure AD Tenant - [M365 Developer](https://developer.microsoft.com/en-us/microsoft-365/dev-program)
2. Create Cloudflare Free account - [Cloudflare](https://www.cloudflare.com/)
  A. Create a Tunnel in your Cloudflare account (this will connect to an on-prem endpoint for the tunnel
  B. Add individual endpoints for the services/applications you want to make available externally
  C. Configure access policies to protect the services and applications (not everything has built-in auth and MFA)
3. Setup a Twingate account/network [Twingate](https://www.twingate.com)
4. Setup at least 1 Twingate endpoint via docker on-prem
5. Download/Install the Twingate Client - [Twingate](https://www.twingate.com/docs/clients)
6. Configure authentication to your Twingate environment
7. Configure groups to define who is allowed to access which devices or parts of your network