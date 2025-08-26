# Chronos - AWS Cost Optimization Engine

**An intelligent, automated system that reduces AWS cloud costs by identifying waste, right-sizing resources, and generating actionable reports. Chronos helped one client save \$1,847.50 in its first month of operation.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![AWS](https://img.shields.io/badge/AWS-Supported-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Maintenance](https://img.shields.io/badge/Maintenance-Actively%20Developed-brightgreen.svg)]()

## ✨ Features

- **EC2 Instance Optimization:** Identifies underutilized instances and recommends stopping or resizing.
- **S3 Storage Analysis:** Finds buckets suitable for moving to cheaper storage tiers (IA, Glacier).
- **RDS Idle Detection:** Flags unused databases for termination or snapshotting.
- **EBS Snapshot & Volume Cleanup:** Removes old snapshots and unattached volumes.
- **Automated Reporting:** Generates a detailed HTML report and can send summaries via Slack/Email.
- **Safe & Non-Destructive:** Runs in `report-only` mode by default; requires confirmation for changes.

## 🏗️ Architecture

Chronos uses a modular plugin architecture to interact with various AWS services. The engine is built with scalability and safety in mind.

![Chronos Architecture](./docs/architecture.png)

## 📦 Installation

### Prerequisites
- Python 3.9+
- AWS Account with appropriate IAM permissions
- pip (Python package manager)

### 1. Clone the Repository
```bash
git clone https://github.com/web3sahb/chronos-aws-optimizer.git
cd chronos-aws-optimizer

Install Dependencies
pip install -r requirements.txt

Configure AWS Credentials
Ensure your AWS credentials are configured with appropriate permissions. Chronos requires read-only access to EC2, S3, RDS, Cost Explorer, and CloudWatch.
# Option 1: AWS CLI configuration (recommended)
aws configure

# Option 2: Environment variables
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1

# Configure Chronos
Copy the example configuration file and modify it for your environment:
cp config/config.yaml.example config/config.yaml

🚀 Usage
Basic Report Generation
# Generate a full cost savings report (does not make any changes)
python chronos.py --report-only

# Save report to HTML file
python chronos.py --report-only --output cost_report.html

Interactive Mode
# Run in interactive mode (prompts before making changes)
python chronos.py --interactive

Region-Specific Analysis
# Analyze specific AWS regions
python chronos.py --regions us-east-1 eu-west-1 --report-only

Advanced Options
# Analyze only specific services
python chronos.py --services ec2 s3 --report-only

# Set custom CPU utilization threshold
python chronos.py --ec2-cpu-threshold 15.0 --report-only

📊 Sample Report
Chronos generates comprehensive HTML reports that detail potential savings and recommended actions.

View Sample Report:
Typical Results
Estimated Monthly Saving
Resources Analyzed
Optimization Opportunities

🧪 Testing
Chronos includes a test suite to verify functionality without affecting production resources:
# Run all tests
python -m pytest tests/

# Run specific test module
python -m pytest tests/test_ec2_optimizer.py -v


🤝 Contributing
We welcome contributions from the community! Please see our Contributing Guidelines for details on how to:
Report bugs
Request features
Submit pull requests
Add new optimization modules


📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🛡️ Security
Please report any security issues or concerns to m.sahban@gmail.com

📞 Support
For support and questions: +919112111873

📧 Email: m.sahban@gmail.com

🐛 Create an Issue

📖 Check the Documentation

Created by M Sahban Ansari | Scalable Systems Studio

If Chronos saved you money, consider giving it a ⭐ on GitHub!
