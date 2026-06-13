\# Azure Point-to-Site (P2S) VPN Deployment Lab



\## 📌 Project Overview

This project demonstrates the implementation of a secure, cloud-only infrastructure on Microsoft Azure, focusing on hybrid networking and secure remote access. The primary objective of this lab was to establish a secure \*\*Point-to-Site (P2S) VPN connection\*\* using \*\*Certificate-Based Authentication\*\* to allow safe, private administrative access to internal Azure resources (IIS Web Server) without exposing them to the public internet.



\---



\## 🏗️ Architectural Components \& Topology



The deployed infrastructure consists of the following technical components:

\*   \*\*Resource Group:\*\* Centralized management context for all lab resources (`RG-VPNLab`).

\*   \*\*Virtual Network (VNet):\*\* Configured with a `10.0.0.0/16` address space, segmented into:

&#x20;   \*   `default` subnet (`10.0.0.0/24`) for workload hosting.

&#x20;   \*   `GatewaySubnet` (`10.0.1.0/24`) dedicated to the Azure Virtual Network Gateway.

\*   \*\*Network Security Group (NSG):\*\* Configured with strict inbound security rules (restricting and filtering RDP and HTTP traffic) applied directly to the default subnet for centralized access control.

\*   \*\*Virtual Network Gateway:\*\* Deployed utilizing the `VpnGw1AZ` Generation 1 SKU to manage VPN tunneling.

\*   \*\*Compute:\*\* A Windows Server Virtual Machine (`p2s-vm894`) running an Internet Information Services (IIS) web server, completely stripped of any Public IP address.



\---



\## 🛠️ Step-by-Step Implementation Detail



\### Phase 1: Core Network \& Compute Setup

1\. \*\*Virtual Network Provisioning:\*\* Created `VNet-VPN` and established proper subnet segmentation to isolate the gateway infrastructure from production workloads.

2\. \*\*NSG Configuration:\*\* Established a baseline security profile. Inbound rules were defined to allow RDP (Port 3389) and HTTP (Port 80) only through authorized private paths.

3\. \*\*Private VM Deployment:\*\* Provisioned a Windows Server instance. The Public IP was explicitly disabled during creation, assigning it a strictly private IP address (`10.0.0.4`) within the VNet.

4\. \*\*Web Server Initialization:\*\* Installed and validated the IIS feature on the virtual machine.



\### Phase 2: PKI \& Certificate Lifecycle Management

To enforce Certificate-Based Authentication for the VPN client connection, a local Public Key Infrastructure (PKI) simulation was handled via PowerShell:



\*   \*\*Self-Signed Root Certificate Generation:\*\*

```powershell

&#x20;   $rootCert = New-SelfSignedCertificate -Type Custom -KeySpec Signature `

&#x20;   -Subject "CN=AzureP2SRootCert" -KeyExportPolicy Exportable `

&#x20;   -HashAlgorithm sha256 -KeyLength 2048 `

&#x20;   -CertStoreLocation "Cert:\\CurrentUser\\My" -KeyUsage PropertySign, CertSign

&#x20;   ```

\*   \*\*Client Certificate Generation (Signed by the Root):\*\*

```powershell

&#x20;   New-SelfSignedCertificate -Type Custom -DnsName "AzureP2SClientCert" `

&#x20;   -KeySpec Signature -Subject "CN=AzureP2SClientCert" `

&#x20;   -KeyExportPolicy Exportable -HashAlgorithm sha256 -KeyLength 2048 `

&#x20;   -CertStoreLocation "Cert:\\CurrentUser\\My" `

&#x20;   -Signer $rootCert -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.2")

&#x20;   ```

\*   \*\*Export Process:\*\* Exported the Root Certificate public key (`.cer` in Base-64 encoded format) to upload to the Azure portal, and securely exported the Client Certificate (`.pfx`) containing the private key to install on the local system client store.



\### Phase 3: VPN Gateway Configuration

1\. Deployed the Route-based \*\*Virtual Network Gateway\*\* (`VPNLab-VNetGW`) tied to a dedicated Public IP address (`gw-pip`) for incoming client requests.

2\. Configured \*\*Point-to-Site Configuration\*\* utilizing:

&#x20;   \*   \*\*Address Pool:\*\* `172.16.0.0/24` (The VPN clients are dynamically assigned IPs from this pool).

&#x20;   \*   \*\*Tunnel Type:\*\* `IKEv2 and OpenVPN (SSL)`.

&#x20;   \*   \*\*Authentication Type:\*\* `Azure Certificate`.

3\. Extracted the public key data from the generated Root Certificate and defined it within the portal under allowed Root Certificates.



\### Phase 4: Client Deployment \& Verification

1\. Downloaded the native \*\*Azure VPN Client\*\* profile package from the Virtual Network Gateway portal settings.

2\. Installed the Client Certificate into the local user personal store to pass the cryptographic handshake.

3\. Launched the VPN interface, imported the profile, and successfully established an encrypted tunnel (`Connected` status over `VNet-VPN`).



\---



\## 📈 Verification \& Practical Validation

The validation phase directly proved the success of the hybrid network architecture through two critical steps:

1\. \*\*Network Authentication Request:\*\* Initiating an RDP connection targeted specifically at the isolated private IP address (`10.0.0.4`). The security handshake triggered the system identity prompt over the secure VPN interface.

2\. \*\*Active Private Session Establishment:\*\* Successfully bypassed the network boundary, authenticating into the isolated environment to manage the target server (`P2S-VM`) internally through the Azure Virtual Network Gateway tunnel.



\---



\## 📸 Lab Screenshots \& Artifacts



> 💡 \*Note: Below are the captured reference steps from the Azure Portal deployment and client verification process.\*



| Task Description | Visual Reference |

| :--- | :--- |

| \*\*VNet Architecture \& Address Space Layout\*\* | See: `1.jpeg` |

| \*\*Private IP Configuration (No Public IP Assigned)\*\* | See: `2.jpeg` |

| \*\*Virtual Network Gateway Deployment Status\*\* | See: `3.jpeg` |

| \*\*Exporting Root Certificate Public Key (.cer)\*\* | See: `4.jpeg` |

| \*\*Exporting Client Personal Information Exchange (.pfx)\*\* | See: `5.jpeg` |

| \*\*Successful Client Certificate Installation\*\* | See: `6.jpeg` |

| \*\*Gateway Provisioned \& Public IP Bound (`gw-pip`)\*\* | See: `7.jpeg` |

| \*\*P2S Core Gateway Profile \& Trusted Root Configuration\*\* | See: `8.jpeg` |

| \*\*Initializing Local Connection via Azure VPN Interface\*\* | See: `9.jpeg` |

| \*\*Successful Private Cross-Network Connected Status\*\* | See: `10.jpeg` |

| \*\*Secure Cryptographic Identity Validation via Private RDP Handshake\*\* | See: `11.jpeg` |

| \*\*Successful Infrastructure Validation \& Full Private Server Session Access\*\* | See: `12.jpeg` |



\---



\## 💡 Key Skills Validated

\*   \*\*Cloud Networking:\*\* Azure Virtual Networks (VNet), Subnetting, Route-based Gateways.

\*   \*\*Hybrid Connectivity:\*\* Point-to-Site (P2S) Architecture, VPN Tunneling (IKEv2/OpenVPN).

\*   \*\*Cloud Security \& Cryptography:\*\* Public Key Infrastructure (PKI), Self-Signed X.509 Certificates, Network Security Groups (NSG) stateful firewalling.

\*   \*\*Automation \& Administration:\*\* PowerShell Scripting, IIS Server Deployment, Remote Desktop Protocol management.

