# Tanium Client Linux Deployment Bundle

This bundle contains everything needed to deploy Tanium Client version 7.8.1.3126 to Linux servers in a phased approach.

## Contents

- **install.sh** - Tanium Client installation script (supports multiple Linux distributions)
- **tanium-init.dat** - Tanium Client initialization/configuration file
- **TaniumClient-7.8.1.3126-1.rhe7.x86_64.rpm** - RPM package for RHEL 7 / CentOS 7
- **TaniumClient-7.8.1.3126-1.rhe9.x86_64.rpm** - RPM package for RHEL 9 / CentOS 9 / AlmaLinux 9 / Rocky Linux 9
- **pre-deployment-check.sh** - Pre-deployment validation script
- **deploy-tanium.sh** - Main deployment script
- **post-deployment-verify.sh** - Post-deployment verification script
- **DEPLOYMENT_PLAN.md** - Detailed deployment plan and documentation
- **inventory-templates/** - Inventory file templates for different environments

## System Requirements

- **Minimum CPU Cores:** 2 CPU cores
- **Disk Space:** 
  - Initial: ~2 GB for content/tools download
  - During indexing: Additional significant disk space
  - **Recommendation:** Ensure minimum 5-10 GB free disk space
- **Operating System:** Linux (RHEL, CentOS, AlmaLinux, Rocky Linux, Ubuntu, Debian, etc.)
- **Permissions:** Root access required for installation

## Quick Start

### 1. Pre-Deployment Validation

Run the pre-deployment check script to validate system requirements:

```bash
sudo bash pre-deployment-check.sh
```

### 2. Deploy to Localhost

Deploy Tanium Client to the local machine:

```bash
sudo bash deploy-tanium.sh
```

### 3. Deploy to Remote Host

Deploy to a single remote host:

```bash
sudo bash deploy-tanium.sh -h server.example.com
```

### 4. Deploy from Inventory File

Deploy to multiple hosts from an inventory file:

```bash
sudo bash deploy-tanium.sh -i inventory-templates/test-inventory.txt
```

### 5. Post-Deployment Verification

Verify the installation:

```bash
sudo bash post-deployment-verify.sh
```

For remote hosts:

```bash
sudo bash post-deployment-verify.sh server.example.com
```

## Deployment Phases

### Phase 1: Analytics Server Group (Test Inventory)
Deploy to analytics servers in test environment.

```bash
# 1. Edit inventory file with your servers
vi inventory-templates/test-inventory.txt

# 2. Run pre-deployment checks (optional but recommended)
sudo bash deploy-tanium.sh -i inventory-templates/test-inventory.txt

# 3. Deploy
sudo bash deploy-tanium.sh -i inventory-templates/test-inventory.txt

# 4. Verify
sudo bash post-deployment-verify.sh
```

### Phase 2: Non-Production Environments
Deploy to test, demo, mock, pentest, and UAT environments.

```bash
# Deploy to each environment
sudo bash deploy-tanium.sh -i inventory-templates/test-inventory.txt
sudo bash deploy-tanium.sh -i inventory-templates/demo-inventory.txt
sudo bash deploy-tanium.sh -i inventory-templates/mock-inventory.txt
sudo bash deploy-tanium.sh -i inventory-templates/pentest-inventory.txt
sudo bash deploy-tanium.sh -i inventory-templates/uat-inventory.txt
```

### Phase 3: Production Environment
**WARNING:** Only deploy to production after Phases 1 and 2 are completed and stable.

```bash
# 1. Verify prerequisites are met
# 2. Edit production inventory file
vi inventory-templates/prod-inventory.txt

# 3. Deploy to production
sudo bash deploy-tanium.sh -i inventory-templates/prod-inventory.txt

# 4. Verify
sudo bash post-deployment-verify.sh
```

## Scripts Overview

### pre-deployment-check.sh
Validates system requirements before deployment:
- CPU cores (minimum 2)
- Disk space (minimum 5 GB, recommended 10 GB)
- Memory
- Network connectivity
- Existing installations
- Installation files

### deploy-tanium.sh
Main deployment script that:
- Runs pre-deployment checks
- Copies installation files to target servers
- Installs Tanium Client
- Verifies installation
- Generates deployment logs

**Options:**
- `-i, --inventory FILE` - Deploy to hosts in inventory file
- `-h, --host HOST` - Deploy to a single host
- `-s, --skip-checks` - Skip pre-deployment checks
- `-d, --remote-dir DIR` - Remote directory for installation files (default: /tmp/tanium-install)

### post-deployment-verify.sh
Verifies Tanium Client installation:
- Installation directory
- Configuration files
- Service status
- Process status
- Log files
- System resources
- Network connectivity

## Inventory File Format

Inventory files are simple text files with one host per line:
- Hostnames or IP addresses
- Comments start with `#`
- Empty lines are ignored

Example:
```
# Analytics servers
analytics-server-01.example.com
analytics-server-02.example.com
192.168.1.100
```

## Logging

All deployment activities are logged to the `logs/` directory:
- Log files are named: `deploy-YYYYMMDD-HHMMSS.log`
- Contains deployment status, errors, and verification results

## Troubleshooting

### Installation Fails
1. Check pre-deployment validation results
2. Verify system meets requirements (CPU, disk space)
3. Check logs in `logs/` directory
4. Verify network connectivity
5. Ensure installation files are present

### Service Not Running
1. Check service status: `systemctl status taniumclient`
2. Check logs: `/opt/Tanium/TaniumClient/log/`
3. Verify configuration: `/opt/Tanium/TaniumClient/tanium-init.dat`
4. Check system resources (CPU, memory, disk)

### Verification Fails
1. Review post-deployment verification output
2. Check service status
3. Verify process is running: `pgrep -f TaniumClient`
4. Check log files for errors
5. Verify configuration file exists and is readable

## Security Considerations

- Ensure SSH keys are properly configured for remote deployments
- Use secure methods to transfer installation files
- Protect inventory files containing server information
- Review and validate all servers before production deployment
- Follow your organization's security policies

## Support

For issues or questions:
1. Review the deployment logs
2. Check the DEPLOYMENT_PLAN.md for detailed information
3. Contact your Tanium administrator
4. Refer to Tanium documentation

## Notes

- All deployments should be performed during scheduled maintenance windows
- Pause between phases to ensure stability
- Monitor systems closely during initial deployment and indexing
- Production deployment should only proceed after extended non-production testing
- Keep deployment logs for audit and troubleshooting purposes
