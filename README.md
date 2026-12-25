# Azure Linux VM Deployment with Bicep

## Project Overview
This project defines an Azure Linux Virtual Machine and its networking resources using Bicep, Microsoft's Infrastructure as Code language for Azure.

I created this project as part of my AZ-900 and cloud computing portfolio at PLP Academy to demonstrate how Azure resources can be deployed in a repeatable, automated way instead of clicking manually in the Azure Portal.

## Architecture
The Bicep template creates:

- **Resource Group** - container for all project resources
- **Virtual Network (VNet)** - 10.0.0.0/16
- **Subnet** - 10.0.1.0/24 for the web server
- **Network Security Group (NSG)** - allows SSH on port 22 and HTTP on port 80
- **Public IP Address** - static Standard SKU IP for the VM
- **Network Interface (NIC)** - connects the VM to the subnet and public IP
- **Ubuntu 22.04 Linux VM** - Standard_B1s size, chosen to keep costs low

## Technologies Used
- Microsoft Azure
- Bicep
- Azure CLI
- Ubuntu Linux
- Git and GitHub

## How to Deploy

1. Sign in to Azure CLI
```bash
az login
