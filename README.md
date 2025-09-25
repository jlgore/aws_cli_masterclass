# AWS CLI Masterclass: Mastering Command Line Cloud Operations

## Table of Contents
- [Introduction and Philosophy](#introduction-and-philosophy)
- [PART 1: Understanding Output Formats](#part-1-understanding-output-formats)
- [PART 2: JMESPath Query Fundamentals](#part-2-jmespath-query-fundamentals)
- [PART 3: Advanced Filtering Techniques](#part-3-advanced-filtering-techniques)
- [PART 4: Real-World Scenarios](#part-4-real-world-scenarios)
- [PART 5: Performance and Optimization](#part-5-performance-and-optimization)
- [PART 6: Advanced Patterns](#part-6-advanced-patterns)
- [Lab Exercises](#lab-exercises)
- [Troubleshooting Guide](#troubleshooting-guide)

## Introduction and Philosophy

### Why Master the AWS CLI?

The AWS CLI isn't just a tool—it's your gateway to infrastructure automation, investigation, and rapid prototyping. While the console is great for learning and visualizing, the CLI is where you become productive. Here's why:

1. **Repeatability**: Every command can be scripted, versioned, and shared
2. **Speed**: Complex operations that take minutes in the console take seconds in CLI
3. **Precision**: Query exactly what you need without clicking through pages
4. **Automation**: Foundation for Infrastructure as Code and DevOps practices
5. **Debugging**: Fastest way to investigate issues in production

### Quick Start: Deploy Test Resources

> **🚀 SANDBOX USERS START HERE!** If you're in a fresh AWS sandbox, run this script to create various resources for practicing CLI commands:

```bash
#!/bin/bash
# Quick setup script for AWS CLI practice

echo "Setting up AWS CLI practice environment..."

# Get current region and AZ
export AWS_REGION=$(aws configure get region)
export AWS_AZ=$(aws ec2 describe-availability-zones --query "AvailabilityZones[0].ZoneName" --output text)

# 1. Create a tagged EC2 instance
echo "Creating EC2 instance..."
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $(aws ec2 describe-images --owners amazon \
    --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
    --query "Images[0].ImageId" --output text) \
  --instance-type t2.micro \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=CLI-Demo},{Key=Environment,Value=development},{Key=Team,Value=Learning}]' \
  --query "Instances[0].InstanceId" --output text)
echo "  Created instance: $INSTANCE_ID"

# 2. Create an unattached EBS volume
echo "Creating EBS volume..."
VOLUME_ID=$(aws ec2 create-volume \
  --size 20 \
  --availability-zone $AWS_AZ \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=Unattached-Test-Volume}]' \
  --query "VolumeId" --output text)
echo "  Created volume: $VOLUME_ID"

# 3. Create a security group with some rules
echo "Creating security group..."
SG_ID=$(aws ec2 create-security-group \
  --group-name cli-test-sg \
  --description "Security group for CLI testing" \
  --query "GroupId" --output text)
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp --port 443 --cidr 0.0.0.0/0
echo "  Created security group: $SG_ID"

# 4. Create an S3 bucket
echo "Creating S3 bucket..."
BUCKET_NAME="cli-demo-$(date +%s)"
aws s3 mb s3://$BUCKET_NAME
echo "  Created bucket: $BUCKET_NAME"

# 5. Create a test snapshot
echo "Creating snapshot..."
SNAPSHOT_ID=$(aws ec2 create-snapshot \
  --volume-id $VOLUME_ID \
  --description "Test snapshot for CLI practice" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=CLI-Test-Snapshot}]' \
  --query "SnapshotId" --output text)
echo "  Created snapshot: $SNAPSHOT_ID"

echo ""
echo "✅ Practice environment ready! You now have:"
echo "  - 1 EC2 instance (with tags)"
echo "  - 1 unattached EBS volume"
echo "  - 1 security group (with rules)"
echo "  - 1 S3 bucket"
echo "  - 1 EBS snapshot"
echo ""
echo "These resources will make the CLI examples much more interesting!"
echo "Remember to clean up when you're done to avoid charges."
```

Save this script as `setup-practice-env.sh`, make it executable with `chmod +x setup-practice-env.sh`, and run it to create your practice environment!

### Prerequisites and Setup

```bash
# Install AWS CLI v2 (recommended)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify installation
aws --version

# Install essential tools for this masterclass
# jq - JSON processor (critical for AWS CLI work)
sudo yum install -y jq       # Amazon Linux/RHEL
# or
sudo apt-get install -y jq   # Ubuntu/Debian

# column - for formatting table output
# Usually pre-installed, but verify:
column --version

# Create a working directory for our labs
mkdir -p ~/aws-cli-masterclass/{scripts,queries,outputs}
cd ~/aws-cli-masterclass
```

> **🚀 SANDBOX TIP**: If you're working in a fresh AWS sandbox environment, you may not have any resources deployed yet. Many commands in this masterclass will return empty results until you create some resources. We recommend deploying a simple EC2 instance or creating an S3 bucket to practice with. Don't worry - we'll show you how!

## PART 1: Understanding Output Formats

### The Three Pillars: JSON, Text, and Table

Understanding when and why to use each output format is crucial for AWS CLI mastery.

#### JSON Output: The Default Powerhouse

JSON is the native language of AWS APIs. Every AWS service returns JSON, making it the most complete and reliable format.

```bash
# Basic JSON output - full information
aws ec2 describe-instances --output json

# WHY JSON?
# 1. Complete data structure preserved
# 2. Works perfectly with jq for complex processing
# 3. Can be saved and processed by other tools
# 4. Maintains data types (numbers, booleans, arrays)

# Save JSON for later analysis
aws ec2 describe-instances --output json > instances.json

# Process saved JSON with jq
jq '.Reservations[].Instances[] | {id: .InstanceId, state: .State.Name}' instances.json
```

> **⚠️ NO RESOURCES?** If the above commands return empty results like `{"Reservations": []}`, it means you don't have any EC2 instances in your current region. Let's fix that! Deploy a test instance:
> ```bash
> # Quick instance for testing (t2.micro is free tier eligible)
> aws ec2 run-instances \
>   --image-id $(aws ec2 describe-images --owners amazon \
>     --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
>     --query "Images[0].ImageId" --output text) \
>   --instance-type t2.micro \
>   --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=CLI-Test-Instance}]'
> ```
> Now try the describe-instances command again!

#### Text Output: Unix Pipeline Integration

Text output strips away structure, giving you raw values perfect for shell scripting.

```bash
# Get just instance IDs - perfect for loops
aws ec2 describe-instances \
  --query "Reservations[].Instances[].InstanceId" \
  --output text

# WHY TEXT?
# 1. Direct integration with bash loops and commands
# 2. No quotes or JSON structure to parse
# 3. Tab-separated for multi-column data
# 4. Perfect for feeding into other AWS CLI commands

# Real-world example: Stop all running instances
for instance_id in $(aws ec2 describe-instances \
  --query "Reservations[].Instances[?State.Name=='running'].InstanceId" \
  --output text); do
    echo "Stopping instance: $instance_id"
    aws ec2 stop-instances --instance-ids "$instance_id"
done

# Process multi-column text output
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType]" \
  --output text | while read id state type; do
    echo "Instance $id is $state (type: $type)"
done
```

#### Table Output: Human-Readable Reports

Table format creates ASCII tables, perfect for reports and quick visual inspection.

```bash
# Create a formatted report
aws ec2 describe-instances \
  --query "Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name,Name:Tags[?Key=='Name']|[0].Value}" \
  --output table

# WHY TABLE?
# 1. Instant visual comprehension
# 2. Column alignment for easy scanning
# 3. Great for documentation and reports
# 4. Headers included automatically

# Advanced table with custom formatting
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,LaunchTime]" \
  --output table

# Pro tip: Combine with Unix tools for better tables
aws ec2 describe-volumes \
  --query "Volumes[].[VolumeId,Size,State,VolumeType]" \
  --output text | column -t -s $'\t' -N "VolumeID,Size(GB),State,Type"
```

### Understanding the Output Pipeline

```bash
# The AWS CLI output pipeline looks like this:
# AWS API → JSON Response → Query Filter → Output Formatter → Your Terminal

# Let's trace through this:
# 1. Raw API response (always JSON)
aws ec2 describe-instances --output json | head -20

# 2. Apply JMESPath query to filter/transform
aws ec2 describe-instances \
  --query "Reservations[0].Instances[0].InstanceId" \
  --output json

# 3. Format for final output
aws ec2 describe-instances \
  --query "Reservations[0].Instances[0].InstanceId" \
  --output text

# Understanding this pipeline helps you debug when queries don't work as expected
```

## PART 2: JMESPath Query Fundamentals

### Building Blocks of Queries

JMESPath is a query language for JSON. Think of it as SQL for JSON data.

```bash
# Basic navigation with dots
aws ec2 describe-instances \
  --query "Reservations[0].Instances[0].InstanceId"
# Navigates: root → Reservations array → first element → Instances array → first element → InstanceId

# Array access and wildcards
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].InstanceId"
# The [*] means "all elements in this array"
# This flattens nested arrays into a single result

# Flatten operator [] - crucial for AWS queries
aws ec2 describe-instances \
  --query "Reservations[].Instances[].InstanceId"
# [] is shorthand for [*] and automatically flattens one level
```

### Filtering: The Heart of Efficient Queries

```bash
# Basic filtering with ? operator
aws ec2 describe-instances \
  --query "Reservations[].Instances[?State.Name=='running'].InstanceId"
# Read as: "From all instances, filter where State.Name equals 'running', then get InstanceId"

# Multiple conditions with && (AND)
aws ec2 describe-instances \
  --query "Reservations[].Instances[?State.Name=='running' && InstanceType=='t2.micro'].InstanceId"

# OR conditions with ||
aws ec2 describe-instances \
  --query "Reservations[].Instances[?InstanceType=='t2.micro' || InstanceType=='t3.micro'].InstanceId"

# Combining AND and OR with parentheses
aws ec2 describe-instances \
  --query "Reservations[].Instances[?(State.Name=='running' || State.Name=='stopped') && InstanceType=='t2.micro'].InstanceId"
```

### Working with Tags: A Critical Skill

Tags are everywhere in AWS, and querying them efficiently is essential.

```bash
# Find instances with a specific tag key
aws ec2 describe-instances \
  --query "Reservations[].Instances[?Tags[?Key=='Environment']].InstanceId"

# Find instances with specific tag key AND value
aws ec2 describe-instances \
  --query "Reservations[].Instances[?Tags[?Key=='Environment' && Value=='production']].InstanceId"

# More elegant tag filtering using contains()
aws ec2 describe-instances \
  --query "Reservations[].Instances[?contains(Tags[].Key, 'Environment')].InstanceId"

# Get instance ID with its Name tag
aws ec2 describe-instances \
  --query "Reservations[].Instances[].{ID:InstanceId,Name:Tags[?Key=='Name']|[0].Value}"
# The |[0] is a pipe expression that takes the first element after filtering
```

> **💡 EMPTY RESULTS?** If your tag queries return `[]` or `null`, your resources might not have tags yet! Add some tags to practice:
> ```bash
> # First, get an instance ID
> INSTANCE_ID=$(aws ec2 describe-instances --query "Reservations[0].Instances[0].InstanceId" --output text)
> 
> # Add tags to practice with
> aws ec2 create-tags --resources $INSTANCE_ID \
>   --tags Key=Environment,Value=development \
>          Key=Team,Value=DevOps \
>          Key=Application,Value=WebServer
> 
> # Now try the tag queries again - they should return results!
> ```

### Multi-Select: Creating Custom Objects

```bash
# Multi-select hash - creates custom objects
aws ec2 describe-instances \
  --query "Reservations[].Instances[].{
    ID:InstanceId,
    Type:InstanceType,
    State:State.Name,
    AZ:Placement.AvailabilityZone,
    Name:Tags[?Key=='Name']|[0].Value
  }" --output table

# Multi-select list - creates arrays
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name]" \
  --output text

# WHY use multi-select hash vs list?
# Hash: Named fields, better for tables and JSON output
# List: Positional fields, better for text output and shell processing
```

## PART 3: Advanced Filtering Techniques

### String Functions and Operations

```bash
# starts_with() - filter by prefix
aws s3api list-buckets \
  --query "Buckets[?starts_with(Name, 'prod-')].Name"

# contains() - substring matching
aws ec2 describe-instances \
  --query "Reservations[].Instances[?contains(InstanceType, 'large')].InstanceId"

# ends_with() - suffix matching
aws iam list-users \
  --query "Users[?ends_with(UserName, '-admin')].UserName"

# Combining string functions
aws ec2 describe-instances \
  --query "Reservations[].Instances[?starts_with(InstanceType, 't3.') && contains(Tags[].Value, 'web')]"
```

### Numeric Comparisons and Date Filtering

```bash
# Find large volumes
aws ec2 describe-volumes \
  --query "Volumes[?Size > \`100\`].{ID:VolumeId,Size:Size}" \
  --output table
# Note: Numbers in JMESPath need backticks when used as literals

# Find instances launched in the last 7 days
aws ec2 describe-instances \
  --query "Reservations[].Instances[?LaunchTime >= '2024-01-01'].{ID:InstanceId,Launched:LaunchTime}" \
  --output table

# Complex date filtering with multiple conditions
SEVEN_DAYS_AGO=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S)
aws ec2 describe-instances \
  --query "Reservations[].Instances[?LaunchTime >= '$SEVEN_DAYS_AGO'].{
    ID:InstanceId,
    Launched:LaunchTime,
    State:State.Name
  }" --output table
```

> **🔍 NO LARGE VOLUMES?** If the volume query returns empty, you probably only have small default volumes. Create a larger test volume:
> ```bash
> # Create a 150GB volume for testing
> aws ec2 create-volume \
>   --size 150 \
>   --availability-zone $(aws ec2 describe-availability-zones --query "AvailabilityZones[0].ZoneName" --output text) \
>   --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=Large-Test-Volume}]'
> 
> # Now the query for volumes > 100GB will return results!
> ```

### Server-Side vs Client-Side Filtering

Understanding the difference between server-side and client-side filtering is crucial for performance.

```bash
# SERVER-SIDE filtering (--filters parameter)
# This happens at AWS before data is sent to you
time aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text

# CLIENT-SIDE filtering (--query parameter only)
# AWS sends ALL data, then your client filters it
time aws ec2 describe-instances \
  --query "Reservations[].Instances[?State.Name=='running'].InstanceId" \
  --output text

# BEST PRACTICE: Combine both for optimal performance
time aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
              "Name=instance-type,Values=t3.*" \
  --query "Reservations[].Instances[?Tags[?Key=='Environment' && Value=='production']].InstanceId" \
  --output text

# WHY combine both?
# 1. Server-side reduces network transfer
# 2. Client-side provides more complex filtering
# 3. Together = faster and more powerful
```

## PART 4: Real-World Scenarios

> **🎯 PRACTICE TIP**: These scenarios work best when you have various AWS resources deployed. If you're in a clean sandbox, consider creating a few resources first:
> ```bash
> # Create some test resources to make these scenarios more interesting
> # 1. Launch an EC2 instance (already covered above)
> # 2. Create an unattached EBS volume
> aws ec2 create-volume --size 10 --availability-zone $(aws ec2 describe-availability-zones --query "AvailabilityZones[0].ZoneName" --output text)
> # 3. Create an S3 bucket
> aws s3 mb s3://cli-test-bucket-$(date +%s)
> # 4. Create a test security group
> aws ec2 create-security-group --group-name test-sg --description "Test security group for CLI practice"
> ```

### Scenario 1: Cost Analysis - Finding Expensive Resources

```bash
# Find all running instances grouped by type with costs
echo "=== Instance Cost Analysis ==="
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].{
    Type:InstanceType,
    ID:InstanceId,
    Name:Tags[?Key=='Name']|[0].Value,
    LaunchTime:LaunchTime
  }" --output json | jq -r '
  group_by(.Type) | 
  map({
    Type: .[0].Type,
    Count: length,
    Instances: map(.ID)
  })' | jq -r '.[] | "Type: \(.Type), Count: \(.Count)"'

# Find unattached EBS volumes (wasting money)
echo "=== Unattached EBS Volumes ==="
aws ec2 describe-volumes \
  --filters "Name=status,Values=available" \
  --query "Volumes[].{
    ID:VolumeId,
    Size:Size,
    Type:VolumeType,
    Created:CreateTime
  }" --output table

# Calculate total unattached storage
TOTAL_UNATTACHED=$(aws ec2 describe-volumes \
  --filters "Name=status,Values=available" \
  --query "sum(Volumes[].Size)" \
  --output text)
echo "Total unattached storage: ${TOTAL_UNATTACHED} GB"

# Find old snapshots
echo "=== Snapshots older than 30 days ==="
THIRTY_DAYS_AGO=$(date -u -d '30 days ago' +%Y-%m-%d)
aws ec2 describe-snapshots \
  --owner-ids self \
  --query "Snapshots[?StartTime <= '$THIRTY_DAYS_AGO'].{
    ID:SnapshotId,
    Size:VolumeSize,
    Started:StartTime,
    Description:Description
  }" --output table
```

### Scenario 2: Security Audit - Finding Vulnerabilities

```bash
# Find security groups with unrestricted access (0.0.0.0/0)
echo "=== Security Groups with Public Access ==="
aws ec2 describe-security-groups \
  --query "SecurityGroups[?IpPermissions[?IpRanges[?CidrIp=='0.0.0.0/0']]].{
    ID:GroupId,
    Name:GroupName,
    VPC:VpcId,
    Rules:IpPermissions[?IpRanges[?CidrIp=='0.0.0.0/0']].{
      Protocol:IpProtocol,
      FromPort:FromPort,
      ToPort:ToPort
    }
  }" --output json | jq -r '.[] | 
  "SG: \(.ID) (\(.Name))\nVPC: \(.VPC)\nPublic Rules: \(.Rules | tostring)\n"'

# Find instances with public IPs in private subnets
echo "=== Instances with Public IPs ==="
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[?PublicIpAddress!=null].{
    ID:InstanceId,
    PublicIP:PublicIpAddress,
    PrivateIP:PrivateIpAddress,
    Subnet:SubnetId,
    SG:SecurityGroups[].GroupId | join(',', @)
  }" --output table

# Find IAM users without MFA
echo "=== IAM Users without MFA ==="
for user in $(aws iam list-users --query "Users[].UserName" --output text); do
  MFA_DEVICES=$(aws iam list-mfa-devices --user-name "$user" --query "length(MFADevices)")
  if [ "$MFA_DEVICES" -eq 0 ]; then
    echo "User without MFA: $user"
  fi
done
```

### Scenario 3: Automated Backup Verification

```bash
# Create a backup verification script
cat > scripts/verify-backups.sh << 'SCRIPT'
#!/bin/bash
# Verify that all production instances have recent snapshots

echo "=== Backup Verification Report ==="
echo "Generated: $(date)"
echo ""

# Get all production instances
PROD_INSTANCES=$(aws ec2 describe-instances \
  --filters "Name=tag:Environment,Values=production" \
            "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text)

for instance in $PROD_INSTANCES; do
  echo "Checking instance: $instance"
  
  # Get instance volumes
  VOLUMES=$(aws ec2 describe-instances \
    --instance-ids "$instance" \
    --query "Reservations[].Instances[].BlockDeviceMappings[].Ebs.VolumeId" \
    --output text)
  
  for volume in $VOLUMES; do
    # Check for snapshots of this volume in the last 24 hours
    YESTERDAY=$(date -u -d '1 day ago' +%Y-%m-%dT%H:%M:%S)
    RECENT_SNAPSHOTS=$(aws ec2 describe-snapshots \
      --owner-ids self \
      --filters "Name=volume-id,Values=$volume" \
      --query "Snapshots[?StartTime >= '$YESTERDAY'].SnapshotId" \
      --output text)
    
    if [ -z "$RECENT_SNAPSHOTS" ]; then
      echo "  ⚠️  WARNING: Volume $volume has no recent snapshots!"
    else
      echo "  ✓ Volume $volume backed up: $RECENT_SNAPSHOTS"
    fi
  done
  echo ""
done
SCRIPT

chmod +x scripts/verify-backups.sh
```

### Scenario 4: Dynamic Inventory for Ansible

```bash
# Create dynamic inventory script
cat > scripts/aws-inventory.sh << 'INVENTORY'
#!/bin/bash
# Generate Ansible inventory from AWS

# Generate JSON inventory
generate_inventory() {
  # Get all instances grouped by environment tag
  aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query "Reservations[].Instances[].{
      IP:PublicIpAddress,
      PrivateIP:PrivateIpAddress,
      ID:InstanceId,
      Env:Tags[?Key=='Environment']|[0].Value,
      Role:Tags[?Key=='Role']|[0].Value,
      Name:Tags[?Key=='Name']|[0].Value
    }" --output json | jq '
    group_by(.Env) |
    map({
      (.[0].Env // "untagged"): {
        hosts: map(.IP // .PrivateIP),
        vars: {
          ansible_user: "ec2-user",
          ansible_ssh_common_args: "-o StrictHostKeyChecking=no"
        }
      }
    }) | add'
}

# Output based on Ansible requirements
case "$1" in
  --list)
    generate_inventory
    ;;
  --host)
    echo '{}'
    ;;
  *)
    echo "Usage: $0 [--list|--host <hostname>]"
    exit 1
    ;;
esac
INVENTORY

chmod +x scripts/aws-inventory.sh

# Test the inventory
./scripts/aws-inventory.sh --list | jq
```

## PART 5: Performance and Optimization

### Pagination: Handling Large Result Sets

```bash
# Understanding pagination
# AWS limits results (usually 100-1000 items per call)
# Use pagination to get ALL results

# Method 1: Built-in --no-paginate and manual pagination
NEXT_TOKEN=""
ALL_INSTANCES=""

while true; do
  if [ -z "$NEXT_TOKEN" ]; then
    RESPONSE=$(aws ec2 describe-instances \
      --max-results 10 \
      --query "{Instances:Reservations[].Instances[].InstanceId,NextToken:NextToken}")
  else
    RESPONSE=$(aws ec2 describe-instances \
      --max-results 10 \
      --starting-token "$NEXT_TOKEN" \
      --query "{Instances:Reservations[].Instances[].InstanceId,NextToken:NextToken}")
  fi
  
  # Extract instances and token
  INSTANCES=$(echo "$RESPONSE" | jq -r '.Instances[]')
  ALL_INSTANCES="$ALL_INSTANCES $INSTANCES"
  NEXT_TOKEN=$(echo "$RESPONSE" | jq -r '.NextToken // empty')
  
  if [ -z "$NEXT_TOKEN" ]; then
    break
  fi
done

echo "All instances: $ALL_INSTANCES"

# Method 2: Use the paginator (automatic)
aws ec2 describe-instances \
  --query "Reservations[].Instances[].InstanceId" \
  --output text
# This automatically handles pagination for you!

# Method 3: Using --cli-auto-prompt for complex pagination
aws s3api list-objects-v2 \
  --bucket my-bucket \
  --page-size 100 \
  --max-items 1000
```

### Parallel Processing for Speed

```bash
# Process multiple resources in parallel
cat > scripts/parallel-describe.sh << 'PARALLEL'
#!/bin/bash
# Describe multiple resources in parallel for speed

# Get all instance IDs
INSTANCES=$(aws ec2 describe-instances \
  --query "Reservations[].Instances[].InstanceId" \
  --output text)

# Function to describe one instance
describe_instance() {
  local instance_id=$1
  aws ec2 describe-instances \
    --instance-ids "$instance_id" \
    --query "Reservations[].Instances[].{
      ID:InstanceId,
      Type:InstanceType,
      State:State.Name
    }" --output json
}

# Export function for parallel
export -f describe_instance

# Run in parallel (max 10 concurrent)
echo "$INSTANCES" | tr '\t' '\n' | \
  xargs -P 10 -I {} bash -c 'describe_instance "{}"' | \
  jq -s '.'
PARALLEL

chmod +x scripts/parallel-describe.sh
```

### Caching Strategies

```bash
# Cache expensive queries
cat > scripts/cached-query.sh << 'CACHE'
#!/bin/bash
# Implement simple caching for expensive AWS queries

CACHE_DIR="$HOME/.aws-cli-cache"
mkdir -p "$CACHE_DIR"

cached_aws() {
  local cache_key=$(echo "$@" | md5sum | cut -d' ' -f1)
  local cache_file="$CACHE_DIR/$cache_key"
  local cache_age=$((5 * 60))  # 5 minutes
  
  # Check if cache exists and is fresh
  if [ -f "$cache_file" ]; then
    local file_age=$(($(date +%s) - $(stat -c %Y "$cache_file")))
    if [ $file_age -lt $cache_age ]; then
      echo "Using cached result (age: ${file_age}s)" >&2
      cat "$cache_file"
      return 0
    fi
  fi
  
  # Execute query and cache result
  echo "Executing fresh query..." >&2
  aws "$@" | tee "$cache_file"
}

# Usage example
cached_aws ec2 describe-instances --query "Reservations[].Instances[].InstanceId"
CACHE

chmod +x scripts/cached-query.sh
```

## PART 6: Advanced Patterns

### Pattern 1: Resource Dependency Mapping

```bash
# Map out resource dependencies
cat > scripts/dependency-map.sh << 'DEPMAP'
#!/bin/bash
# Map EC2 instance dependencies

map_instance_dependencies() {
  local instance_id=$1
  
  echo "=== Dependencies for $instance_id ==="
  
  # Get instance details
  INSTANCE=$(aws ec2 describe-instances \
    --instance-ids "$instance_id" \
    --query "Reservations[].Instances[0]")
  
  # Security Groups
  echo "Security Groups:"
  echo "$INSTANCE" | jq -r '.SecurityGroups[].GroupId' | while read sg; do
    echo "  - $sg"
  done
  
  # Volumes
  echo "EBS Volumes:"
  echo "$INSTANCE" | jq -r '.BlockDeviceMappings[].Ebs.VolumeId' | while read vol; do
    SIZE=$(aws ec2 describe-volumes --volume-ids "$vol" --query "Volumes[0].Size" --output text)
    echo "  - $vol (${SIZE}GB)"
  done
  
  # Network Interfaces
  echo "Network Interfaces:"
  echo "$INSTANCE" | jq -r '.NetworkInterfaces[].NetworkInterfaceId' | while read eni; do
    echo "  - $eni"
  done
  
  # IAM Role
  ROLE=$(echo "$INSTANCE" | jq -r '.IamInstanceProfile.Arn // "none"')
  echo "IAM Role: $ROLE"
  
  # Key Pair
  KEY=$(echo "$INSTANCE" | jq -r '.KeyName // "none"')
  echo "Key Pair: $KEY"
}

# Example usage
map_instance_dependencies "i-1234567890abcdef0"
DEPMAP

chmod +x scripts/dependency-map.sh
```

### Pattern 2: Cross-Service Correlation

```bash
# Correlate resources across services
cat > scripts/correlate-resources.sh << 'CORRELATE'
#!/bin/bash
# Find all resources related to an application

find_app_resources() {
  local app_name=$1
  
  echo "=== Resources for application: $app_name ==="
  
  # EC2 Instances
  echo -e "\n[EC2 Instances]"
  aws ec2 describe-instances \
    --filters "Name=tag:Application,Values=$app_name" \
    --query "Reservations[].Instances[].{ID:InstanceId,State:State.Name}" \
    --output table
  
  # Load Balancers
  echo -e "\n[Load Balancers]"
  aws elbv2 describe-load-balancers \
    --query "LoadBalancers[?contains(LoadBalancerName, '$app_name')].{Name:LoadBalancerName,DNS:DNSName}" \
    --output table
  
  # RDS Databases
  echo -e "\n[RDS Instances]"
  aws rds describe-db-instances \
    --query "DBInstances[?contains(DBInstanceIdentifier, '$app_name')].{ID:DBInstanceIdentifier,Status:DBInstanceStatus}" \
    --output table
  
  # S3 Buckets
  echo -e "\n[S3 Buckets]"
  aws s3api list-buckets \
    --query "Buckets[?contains(Name, '$app_name')].Name" \
    --output table
  
  # Lambda Functions
  echo -e "\n[Lambda Functions]"
  aws lambda list-functions \
    --query "Functions[?contains(FunctionName, '$app_name')].{Name:FunctionName,Runtime:Runtime}" \
    --output table
}

find_app_resources "myapp"
CORRELATE

chmod +x scripts/correlate-resources.sh
```

### Pattern 3: Change Detection and Monitoring

```bash
# Monitor for configuration changes
cat > scripts/change-monitor.sh << 'MONITOR'
#!/bin/bash
# Detect changes in AWS resources

BASELINE_DIR="$HOME/.aws-monitor/baselines"
mkdir -p "$BASELINE_DIR"

create_baseline() {
  local resource_type=$1
  local baseline_file="$BASELINE_DIR/${resource_type}_$(date +%Y%m%d_%H%M%S).json"
  
  case $resource_type in
    "security-groups")
      aws ec2 describe-security-groups --output json > "$baseline_file"
      ;;
    "iam-users")
      aws iam list-users --output json > "$baseline_file"
      ;;
    "s3-buckets")
      for bucket in $(aws s3api list-buckets --query "Buckets[].Name" --output text); do
        aws s3api get-bucket-acl --bucket "$bucket" --output json
      done > "$baseline_file"
      ;;
  esac
  
  echo "Baseline created: $baseline_file"
}

detect_changes() {
  local resource_type=$1
  local latest_baseline=$(ls -t "$BASELINE_DIR/${resource_type}_"*.json 2>/dev/null | head -1)
  
  if [ -z "$latest_baseline" ]; then
    echo "No baseline found. Create one first with: $0 baseline $resource_type"
    return 1
  fi
  
  local temp_file="/tmp/current_${resource_type}.json"
  
  case $resource_type in
    "security-groups")
      aws ec2 describe-security-groups --output json > "$temp_file"
      ;;
    # Add other resource types...
  esac
  
  # Compare with baseline
  diff -u "$latest_baseline" "$temp_file" | grep -E "^[+-]" | grep -v "^[+-]{3}"
  
  rm "$temp_file"
}

# Usage
case "$1" in
  "baseline")
    create_baseline "$2"
    ;;
  "check")
    detect_changes "$2"
    ;;
  *)
    echo "Usage: $0 {baseline|check} {security-groups|iam-users|s3-buckets}"
    ;;
esac
MONITOR

chmod +x scripts/change-monitor.sh
```

### Pattern 4: Cost Optimization Automation

```bash
# Automated cost optimization
cat > scripts/cost-optimizer.sh << 'COSTOPT'
#!/bin/bash
# Find and report cost optimization opportunities

find_optimization_opportunities() {
  echo "=== AWS Cost Optimization Report ==="
  echo "Generated: $(date)"
  echo ""
  
  # 1. Unattached EBS Volumes
  echo "[Unattached EBS Volumes]"
  UNATTACHED_VOLS=$(aws ec2 describe-volumes \
    --filters "Name=status,Values=available" \
    --query "Volumes[].{ID:VolumeId,Size:Size,Type:VolumeType}" \
    --output json)
  
  TOTAL_SIZE=$(echo "$UNATTACHED_VOLS" | jq '[.[].Size] | add // 0')
  ESTIMATED_COST=$(echo "$TOTAL_SIZE * 0.10" | bc)  # Assuming $0.10/GB/month
  
  echo "Found $(echo "$UNATTACHED_VOLS" | jq 'length') unattached volumes"
  echo "Total size: ${TOTAL_SIZE}GB"
  echo "Estimated monthly cost: \$${ESTIMATED_COST}"
  echo "$UNATTACHED_VOLS" | jq -r '.[] | "  - \(.ID): \(.Size)GB (\(.Type))"'
  echo ""
  
  # 2. Underutilized Instances
  echo "[Potentially Underutilized Instances]"
  # This requires CloudWatch metrics
  for instance in $(aws ec2 describe-instances \
    --filters "Name=instance-state-name,Values=running" \
    --query "Reservations[].Instances[].InstanceId" \
    --output text); do
    
    # Get average CPU utilization for the last 7 days
    AVG_CPU=$(aws cloudwatch get-metric-statistics \
      --namespace AWS/EC2 \
      --metric-name CPUUtilization \
      --dimensions Name=InstanceId,Value="$instance" \
      --start-time "$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S)" \
      --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
      --period 86400 \
      --statistics Average \
      --query "Datapoints[].Average" \
      --output text | awk '{sum+=$1; count++} END {if (count>0) printf "%.1f", sum/count; else print "N/A"}')
    
    if [ "$AVG_CPU" != "N/A" ] && (( $(echo "$AVG_CPU < 10" | bc -l) )); then
      INSTANCE_TYPE=$(aws ec2 describe-instances \
        --instance-ids "$instance" \
        --query "Reservations[].Instances[].InstanceType" \
        --output text)
      echo "  - $instance ($INSTANCE_TYPE): ${AVG_CPU}% average CPU"
    fi
  done
  echo ""
  
  # 3. Old Snapshots
  echo "[Old Snapshots (>90 days)]"
  NINETY_DAYS_AGO=$(date -u -d '90 days ago' +%Y-%m-%d)
  OLD_SNAPSHOTS=$(aws ec2 describe-snapshots \
    --owner-ids self \
    --query "Snapshots[?StartTime <= '$NINETY_DAYS_AGO'].{ID:SnapshotId,Size:VolumeSize,Date:StartTime}" \
    --output json)
  
  SNAP_COUNT=$(echo "$OLD_SNAPSHOTS" | jq 'length')
  SNAP_SIZE=$(echo "$OLD_SNAPSHOTS" | jq '[.[].Size] | add // 0')
  SNAP_COST=$(echo "$SNAP_SIZE * 0.05" | bc)  # Assuming $0.05/GB/month
  
  echo "Found $SNAP_COUNT old snapshots"
  echo "Total size: ${SNAP_SIZE}GB"
  echo "Estimated monthly cost: \$${SNAP_COST}"
  echo ""
  
  # 4. Unused Elastic IPs
  echo "[Unused Elastic IPs]"
  aws ec2 describe-addresses \
    --query "Addresses[?InstanceId==null].{IP:PublicIp,AllocationId:AllocationId}" \
    --output table
  
  UNUSED_EIP_COUNT=$(aws ec2 describe-addresses \
    --query "length(Addresses[?InstanceId==null])" \
    --output text)
  EIP_COST=$(echo "$UNUSED_EIP_COUNT * 3.60" | bc)  # $3.60/month per unused EIP
  echo "Estimated monthly cost: \$${EIP_COST}"
}

find_optimization_opportunities
COSTOPT

chmod +x scripts/cost-optimizer.sh
```

## Lab Exercises

### Exercise 1: Build a Resource Explorer

Create a script that lets you explore any AWS resource type interactively.

```bash
# Your task: Complete this resource explorer
cat > scripts/resource-explorer.sh << 'EXPLORER'
#!/bin/bash
# Interactive AWS Resource Explorer

explore_resource() {
  local service=$1
  local resource=$2
  
  case $service in
    "ec2")
      case $resource in
        "instances")
          # TODO: Add instance exploration logic
          ;;
        "volumes")
          # TODO: Add volume exploration logic
          ;;
      esac
      ;;
    "s3")
      # TODO: Add S3 exploration
      ;;
    "iam")
      # TODO: Add IAM exploration
      ;;
  esac
}

# Add interactive menu
echo "AWS Resource Explorer"
echo "===================="
echo "1. EC2 Resources"
echo "2. S3 Resources"
echo "3. IAM Resources"
read -p "Select service: " choice

# TODO: Implement the menu logic
EXPLORER
```

### Exercise 2: Multi-Region Aggregator

Build a tool that aggregates resources across all regions.

```bash
# Your task: Complete this multi-region aggregator
cat > scripts/multi-region.sh << 'MULTIREGION'
#!/bin/bash
# Multi-region resource aggregator

aggregate_across_regions() {
  local resource_type=$1
  
  # Get all regions
  REGIONS=$(aws ec2 describe-regions --query "Regions[].RegionName" --output text)
  
  for region in $REGIONS; do
    echo "Checking region: $region"
    
    case $resource_type in
      "instances")
        # TODO: Count instances in each region
        ;;
      "volumes")
        # TODO: Count volumes in each region
        ;;
      "snapshots")
        # TODO: Count snapshots in each region
        ;;
    esac
  done
}

# TODO: Add summary statistics
MULTIREGION
```

### Exercise 3: Compliance Checker

Create a compliance checking tool that verifies resources meet your organization's standards.

```bash
# Your task: Build a compliance checker
cat > scripts/compliance-check.sh << 'COMPLIANCE'
#!/bin/bash
# AWS Compliance Checker

check_compliance() {
  local report_file="compliance-report-$(date +%Y%m%d-%H%M%S).txt"
  
  echo "AWS Compliance Check Report" > "$report_file"
  echo "=========================" >> "$report_file"
  echo "" >> "$report_file"
  
  # Check 1: All instances must have Environment tag
  # TODO: Implement this check
  
  # Check 2: No security groups with 0.0.0.0/0 on port 22
  # TODO: Implement this check
  
  # Check 3: All S3 buckets must have encryption enabled
  # TODO: Implement this check
  
  # Check 4: All IAM users must have MFA enabled
  # TODO: Implement this check
  
  echo "Report saved to: $report_file"
}

check_compliance
COMPLIANCE
```

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: Query Returns Empty Results

```bash
# Debugging empty results
# Step 1: Check if the data exists without query
aws ec2 describe-instances --output json | jq '.' | head -50

# Step 2: Build query incrementally
aws ec2 describe-instances --query "Reservations"
aws ec2 describe-instances --query "Reservations[0]"
aws ec2 describe-instances --query "Reservations[0].Instances"
aws ec2 describe-instances --query "Reservations[0].Instances[0]"
aws ec2 describe-instances --query "Reservations[0].Instances[0].InstanceId"

# Step 3: Check for typos (case-sensitive!)
# Wrong: instanceid, instanceId, InstanceID
# Right: InstanceId
```

> **📝 MOST COMMON CAUSE**: Empty results often mean you simply don't have resources in your current region! Check:
> ```bash
> # See what region you're in
> aws configure get region
> 
> # List all your EC2 instances across ALL regions
> for region in $(aws ec2 describe-regions --query "Regions[].RegionName" --output text); do
>   echo "Checking region: $region"
>   aws ec2 describe-instances --region $region --query "Reservations[].Instances[].InstanceId" --output text
> done
> 
> # If everything is empty, create a test resource:
> aws ec2 run-instances --image-id $(aws ec2 describe-images --owners amazon --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" --query "Images[0].ImageId" --output text) --instance-type t2.micro
> ```

#### Issue 2: Performance Problems

```bash
# Diagnose slow queries
# Add --debug to see what's happening
aws ec2 describe-instances --debug 2>&1 | grep -i "time"

# Profile the query
time aws ec2 describe-instances --output json > /dev/null
time aws ec2 describe-instances --query "Reservations[].Instances[].InstanceId" --output json > /dev/null

# Use server-side filtering
time aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --output json > /dev/null
```

#### Issue 3: Complex Nested Structures

```bash
# Understanding nested structures
# Use jq to explore structure
aws ec2 describe-instances --output json | jq 'keys'
aws ec2 describe-instances --output json | jq '.Reservations[0] | keys'
aws ec2 describe-instances --output json | jq '.Reservations[0].Instances[0] | keys'

# Pretty print specific paths
aws ec2 describe-instances --output json | \
  jq '.Reservations[0].Instances[0].Tags'
```

#### Issue 4: Authentication and Permission Errors

```bash
# Debug authentication issues
aws sts get-caller-identity

# Check specific permissions
aws iam simulate-principal-policy \
  --policy-source-arn $(aws sts get-caller-identity --query Arn --output text) \
  --action-names ec2:DescribeInstances \
  --resource-arns "*"

# Use --debug for detailed error messages
aws ec2 describe-instances --debug 2>&1 | grep -i "error\|denied"
```

### Best Practices Summary

1. **Always filter server-side when possible** - Reduces data transfer and improves performance
2. **Use appropriate output formats** - JSON for processing, text for scripting, table for humans
3. **Cache expensive queries** - Don't repeatedly fetch static data
4. **Handle pagination properly** - AWS limits results; always check for NextToken
5. **Test queries incrementally** - Build complex queries step by step
6. **Use version 2 of AWS CLI** - Better performance and features
7. **Leverage JMESPath functions** - contains(), starts_with(), etc. are powerful
8. **Combine with Unix tools** - jq, grep, awk make CLI even more powerful
9. **Document your queries** - Complex JMESPath expressions can be cryptic
10. **Monitor API rate limits** - Some AWS APIs have throttling limits

## Advanced Resources and Next Steps

### Recommended Learning Path

1. **Master JMESPath** - Practice at https://jmespath.org/tutorial.html
2. **Learn jq deeply** - Essential for JSON processing
3. **Study AWS service APIs** - Each service has unique query patterns
4. **Practice automation** - Convert manual tasks to scripts
5. **Build reusable tools** - Create your own CLI toolkit

### Useful AWS CLI Environment Variables

```bash
# Set these in your ~/.bashrc or ~/.zshrc

# Default output format
export AWS_DEFAULT_OUTPUT=json

# Default region
export AWS_DEFAULT_REGION=us-east-1

# Enable auto-prompt for v2
export AWS_CLI_AUTO_PROMPT=on-partial

# Pager configuration
export AWS_PAGER=""  # Disable pager
# or
export AWS_PAGER="less -FRX"  # Better pager settings

# CLI history
export AWS_CLI_HISTORY_FILE=~/.aws/cli_history

# Timestamp in debug output
export AWS_CLI_TIMESTAMP_FORMAT='%Y-%m-%d %H:%M:%S'
```

### Creating Your AWS CLI Toolkit

```bash
# Create a collection of useful aliases
cat >> ~/.bashrc << 'ALIASES'
# AWS CLI Aliases
alias aws-whoami='aws sts get-caller-identity'
alias aws-regions='aws ec2 describe-regions --query "Regions[].RegionName" --output text'
alias aws-instances='aws ec2 describe-instances --query "Reservations[].Instances[].{ID:InstanceId,Type:InstanceType,State:State.Name,Name:Tags[?Key=='"'"'Name'"'"']|[0].Value}" --output table'
alias aws-volumes='aws ec2 describe-volumes --query "Volumes[].{ID:VolumeId,Size:Size,State:State,Type:VolumeType}" --output table'
alias aws-sgs='aws ec2 describe-security-groups --query "SecurityGroups[].{ID:GroupId,Name:GroupName,VPC:VpcId}" --output table'
alias aws-costs='~/aws-cli-masterclass/scripts/cost-optimizer.sh'

# Functions for complex operations
aws-instance-details() {
  aws ec2 describe-instances --instance-ids "$1" --output json | jq '.'
}

aws-sg-rules() {
  aws ec2 describe-security-groups --group-ids "$1" --output json | jq '.SecurityGroups[0].IpPermissions'
}

aws-find-resource() {
  local resource_id=$1
  echo "Searching for resource: $resource_id"
  
  # Try different resource types
  aws ec2 describe-instances --instance-ids "$resource_id" 2>/dev/null && echo "Found: EC2 Instance" && return
  aws ec2 describe-volumes --volume-ids "$resource_id" 2>/dev/null && echo "Found: EBS Volume" && return
  aws ec2 describe-security-groups --group-ids "$resource_id" 2>/dev/null && echo "Found: Security Group" && return
  aws rds describe-db-instances --db-instance-identifier "$resource_id" 2>/dev/null && echo "Found: RDS Instance" && return
  
  echo "Resource not found or you don't have permissions"
}
ALIASES

source ~/.bashrc
```

## Conclusion

Mastering the AWS CLI is about understanding three key concepts:

1. **Data Flow**: AWS API → JSON → Query → Format → Output
2. **Query Power**: JMESPath is your Swiss Army knife for JSON
3. **Automation Mindset**: Every manual task can become a script

The real power comes from combining AWS CLI with Unix philosophy: small tools that do one thing well, connected together to solve complex problems. Start with simple queries, build your toolkit gradually, and soon you'll be managing infrastructure with the speed and precision that only command-line mastery can provide.

Remember: The console is for learning, the CLI is for doing.

### Cleanup: Remove Practice Resources

> **🧹 IMPORTANT**: Don't forget to clean up your practice resources to avoid charges!

```bash
#!/bin/bash
# Cleanup script for practice resources

echo "Cleaning up AWS CLI practice resources..."

# Terminate EC2 instances with our practice tags
echo "Terminating EC2 instances..."
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=CLI-Demo" "Name=instance-state-name,Values=running,stopped" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text | xargs -r aws ec2 terminate-instances --instance-ids

# Delete unattached volumes
echo "Deleting unattached volumes..."
aws ec2 describe-volumes \
  --filters "Name=status,Values=available" "Name=tag:Name,Values=*Test-Volume*" \
  --query "Volumes[].VolumeId" \
  --output text | xargs -r -n1 aws ec2 delete-volume --volume-id

# Delete test snapshots
echo "Deleting test snapshots..."
aws ec2 describe-snapshots --owner-ids self \
  --filters "Name=tag:Name,Values=CLI-Test-Snapshot" \
  --query "Snapshots[].SnapshotId" \
  --output text | xargs -r -n1 aws ec2 delete-snapshot --snapshot-id

# Delete test security groups
echo "Deleting security groups..."
aws ec2 delete-security-group --group-name cli-test-sg 2>/dev/null || true

# Delete S3 buckets starting with cli-demo
echo "Deleting S3 buckets..."
aws s3 ls | grep cli-demo | awk '{print $3}' | while read bucket; do
  echo "  Removing bucket: $bucket"
  aws s3 rb s3://$bucket --force
done

echo "✅ Cleanup complete!"
echo "Run 'aws ec2 describe-instances' to verify all resources are gone."
```

Save this as `cleanup-practice-env.sh` and run it when you're done practicing!
