# DevOps Jenkins Automation as Code

Automate Jenkins setup and pipelines using Terraform with Jenkins Configuration as Code (JCasC). This project demonstrates Infrastructure as Code (IaC) best practices for managing Jenkins configuration across multiple environments with complete automation - no manual setup required.

## Architecture

```
├── environments/          # Environment-specific configurations
│   ├── dev/
│   ├── staging/
│   └── prod/
├── modules/               # Reusable Terraform modules
│   ├── vpc/              # VPC, subnets, routing
│   ├── ec2/              # EC2 instances, security groups
│   ├── iam/              # IAM roles for Session Manager
│   └── ssm/              # SSM parameters for secure storage
└── docs/                 # Documentation
```

## Features

- **Fully Automated Jenkins Setup** - No manual unlock or setup wizard steps
- **Jenkins Configuration as Code (JCasC)** - Complete configuration via YAML
- **Role-Based Access Control** - Admin, DevOps, and readonly users with proper permissions
- **AWS Session Manager Access** - Secure shell access without SSH keys
- **Multi-Environment Support** - Dev, staging, and production configurations
- **Encrypted Storage** - EBS volumes and SSM parameters encrypted
- **Docker Integration** - Docker pre-installed for CI/CD pipelines

## Prerequisites

- AWS CLI configured with appropriate credentials
- Terraform >= 1.0 installed
- SSH key pair created in AWS (AM-KP-sandbox-Us-east)

## Quick Start

### 1. Clone and Initialize
```bash
git clone <repository-url>
cd DevOps-Jenkins-Automation-as-Code
terraform init
```

### 2. Deploy to Development
```bash
terraform plan -var-file="environments/dev/terraform.tfvars"
terraform apply -var-file="environments/dev/terraform.tfvars"
```

### 3. Access Jenkins
```bash
# Get Jenkins URL
terraform output jenkins_url

# Get login credentials
terraform output jenkins_credentials
```

**Default Credentials:**
- Admin: `admin` / `Admin@123`
- DevOps: `devops` / `DevOps@123`
- Readonly: `readonly` / `Readonly@123`

## Manual Deployment Guide

### Step 1: Initialize Terraform
```bash
terraform init
```

### Step 2: Validate Configuration
```bash
# Validate syntax and configuration
terraform validate

# Format code (optional)
terraform fmt -recursive
```

### Step 3: Plan Deployment

**For Development Environment:**
```bash
terraform plan -var-file="environments/dev/terraform.tfvars"
```

**For Staging Environment:**
```bash
terraform plan -var-file="environments/staging/terraform.tfvars"
```

**For Production Environment:**
```bash
terraform plan -var-file="environments/prod/terraform.tfvars"
```

### Step 4: Apply Configuration

**Deploy to Development:**
```bash
terraform apply -var-file="environments/dev/terraform.tfvars"
```

**Deploy to Staging:**
```bash
terraform apply -var-file="environments/staging/terraform.tfvars"
```

**Deploy to Production:**
```bash
terraform apply -var-file="environments/prod/terraform.tfvars"
```

### Step 5: Check Outputs
```bash
# View all outputs
terraform output

# View specific output
terraform output jenkins_public_ip
terraform output jenkins_url
terraform output jenkins_credentials
```

### Step 6: Access Jenkins

1. **Get Jenkins URL:**
   ```bash
   terraform output jenkins_url
   ```

2. **Access Jenkins web interface:**
   - Open the URL from terraform output
   - Login directly with admin/Admin@123 (no unlock screen)

3. **Verify JCasC Configuration:**
   - Go to **Manage Jenkins** → **Configuration as Code**
   - Check loaded configuration and system message

## Environment Configurations

| Environment | VPC CIDR | Instance Type | Purpose |
|-------------|----------|---------------|---------|
| dev | 10.0.0.0/16 | t3.medium | Development and testing |
| staging | 10.1.0.0/16 | t3.large | Pre-production validation |
| prod | 10.2.0.0/16 | t3.xlarge | Production workloads |

## Jenkins Configuration (JCasC)

### Automated Features
- **Setup Wizard Bypass** - No manual unlock required
- **User Management** - Admin, DevOps, and readonly users created automatically
- **Matrix Authorization** - Granular permissions assigned via JCasC
- **Plugin Installation** - Essential plugins installed automatically
- **System Configuration** - Git tools, update center, and security settings

### Pre-installed Plugins
- configuration-as-code
- matrix-auth
- git
- workflow-aggregator

### JCasC Configuration Location
- **Config File**: `/var/lib/jenkins/casc_configs/jenkins.yaml`
- **Environment Variable**: `CASC_JENKINS_CONFIG`

### User Roles and Permissions

| User | Password | Permissions |
|------|----------|-------------|
| admin | Admin@123 | Full administrator access |
| devops | DevOps@123 | Build, configure jobs, read access |
| readonly | Readonly@123 | Read-only monitoring access |

## AWS Session Manager Access

Connect to Jenkins server without SSH:

```bash
# Get instance ID
aws ec2 describe-instances --filters "Name=tag:Name,Values=jenkins-automation-dev-jenkins-server" --query "Reservations[0].Instances[0].InstanceId" --output text

# Connect via Session Manager
aws ssm start-session --target <instance-id>
```

Or use AWS Console → EC2 → Select Instance → Connect → Session Manager.

## Outputs

- `jenkins_public_ip` - Public IP address of Jenkins server
- `jenkins_private_ip` - Private IP address of Jenkins server
- `jenkins_url` - Direct URL to Jenkins web interface
- `jenkins_credentials` - Login credentials (sensitive)
- `vpc_id` - VPC identifier
- `public_subnet_ids` - Public subnet identifiers
- `ssm_parameters` - SSM parameter names for passwords

## Security Features

- **Encrypted EBS Volumes** - GP3 volumes with encryption enabled
- **Security Groups** - Minimal required ports (22, 8080)
- **Environment Isolation** - Separate VPC per environment
- **IAM Roles** - Least privilege access for Session Manager
- **SSM Parameter Store** - Secure password storage
- **Consistent Tagging** - Resource organization and cost tracking

## Customization

### Modify Environment Configuration
Edit `environments/{env}/terraform.tfvars`:
```hcl
instance_type             = "t3.large"
jenkins_admin_password    = "YourSecurePassword"
jenkins_readonly_password = "YourReadonlyPassword"
```

### Update JCasC Configuration
Modify the JCasC YAML in `modules/ec2/user_data.sh` to customize:
- Additional users and roles
- More plugins
- Jenkins system settings
- Security configurations

### Add New Environment
1. Create `environments/new-env/terraform.tfvars`
2. Update VPC CIDR and availability zones
3. Deploy: `terraform apply -var-file="environments/new-env/terraform.tfvars"`

## Cleanup

**Destroy infrastructure:**
```bash
terraform destroy -var-file="environments/dev/terraform.tfvars"
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Jenkins Not Starting
**Symptoms:** Service fails to start, port 8080 not listening

**Diagnosis:**
```bash
# Connect via Session Manager
aws ssm start-session --target <instance-id>

# Check Jenkins service status
sudo systemctl status jenkins

# Check Jenkins logs
sudo journalctl -u jenkins -n 50
```

**Common Causes:**
- **WAR File Path Issue**: `Error: Unable to access jarfile`
- **JCasC Configuration Error**: Check for YAML syntax errors
- **Plugin Installation Failure**: Missing required plugins

**Solution:**
```bash
# Find correct Jenkins WAR location
sudo find / -name "jenkins.war" 2>/dev/null

# Fix service file if needed
sudo sed -i 's|/usr/share/jenkins/jenkins.war|/usr/share/java/jenkins.war|g' /lib/systemd/system/jenkins.service

# Reload and restart
sudo systemctl daemon-reload
sudo systemctl restart jenkins
```

#### 2. JCasC Configuration Errors
**Symptoms:** Jenkins starts but users not created, configuration not applied

**Diagnosis:**
```bash
# Check if JCasC config exists
sudo cat /var/lib/jenkins/casc_configs/jenkins.yaml

# Check JCasC loading in logs
sudo journalctl -u jenkins | grep -i "casc\|configuration"

# Check for JCasC errors
sudo journalctl -u jenkins | grep -i "error\|exception"
```

**Solution:**
```bash
# Validate YAML syntax
sudo python3 -c "import yaml; yaml.safe_load(open('/var/lib/jenkins/casc_configs/jenkins.yaml'))"

# Restart Jenkins to reload JCasC
sudo systemctl restart jenkins
```

#### 3. Login Issues
**Symptoms:** Cannot login with provided credentials

**Diagnosis:**
```bash
# Check if users were created
sudo ls -la /var/lib/jenkins/users/

# Check JCasC user creation logs
sudo journalctl -u jenkins | grep -i "user\|security"
```

**Solution:**
```bash
# Use initial admin password if JCasC failed
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# Or restart Jenkins to retry JCasC
sudo systemctl restart jenkins
```

#### 4. Network Connectivity Issues
**Symptoms:** Cannot access Jenkins web interface

**Diagnosis:**
```bash
# Check if Jenkins is listening
sudo ss -tlnp | grep 8080

# Test local connectivity
curl -I http://localhost:8080

# Check security group rules (from local machine)
telnet <jenkins-public-ip> 8080
```

**Solution:**
- Verify security group allows inbound traffic on port 8080
- Check VPC routing and internet gateway
- Ensure Elastic IP is properly attached

#### 5. Plugin Installation Issues
**Symptoms:** Missing plugins, JCasC features not working

**Diagnosis:**
```bash
# Check installed plugins
sudo ls /var/lib/jenkins/plugins/ | grep configuration-as-code

# Check plugin installation logs
sudo cat /var/log/jenkins-install.log | grep -i plugin
```

**Solution:**
```bash
# Manually install plugins if needed
cd /var/lib/jenkins/plugins/
sudo wget https://updates.jenkins.io/latest/configuration-as-code.hpi
sudo chown jenkins:jenkins *.hpi
sudo systemctl restart jenkins
```

### Debug Commands Reference

```bash
# System Status
sudo systemctl status jenkins
sudo cloud-init status
ps aux | grep java

# Network Connectivity
sudo ss -tlnp | grep 8080
curl -I http://localhost:8080
sudo netstat -tlnp | grep 8080

# File System
sudo ls -la /var/lib/jenkins/
sudo cat /var/lib/jenkins/casc_configs/jenkins.yaml
sudo find / -name "jenkins.war" 2>/dev/null

# Logs
sudo journalctl -u jenkins -f
sudo cat /var/log/cloud-init-output.log
sudo cat /var/log/jenkins-install.log

# JCasC Specific
sudo journalctl -u jenkins | grep -i "casc\|configuration"
sudo systemctl show jenkins | grep Environment

# Service Management
sudo systemctl restart jenkins
sudo systemctl daemon-reload
sudo systemctl enable jenkins
```

### Deployment Timeline

**Expected deployment time: 4-6 minutes**

1. **EC2 Instance Launch**: ~1 minute
2. **User Data Execution**: ~3-4 minutes
   - System updates and Java installation: ~1 minute
   - Jenkins installation: ~1 minute
   - Plugin installation: ~1 minute
   - Jenkins startup and JCasC processing: ~1-2 minutes
3. **Service Ready**: Jenkins accessible via web interface

### Getting Help

If issues persist:
1. Check AWS CloudWatch logs for the EC2 instance
2. Review Terraform state: `terraform show`
3. Validate configuration: `terraform validate`
4. Check AWS Console for resource status
5. Review security group and VPC configuration

For JCasC specific issues, refer to the [Jenkins Configuration as Code documentation](https://github.com/jenkinsci/configuration-as-code-plugin).

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes and test thoroughly
4. Submit a pull request with detailed description

## License

This project is licensed under the MIT License - see the LICENSE file for details.
