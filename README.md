# AWS Management Console Simulator

A zero-cost, browser-based **AWS Management Console Simulator** for learning and practicing real-world cloud engineering workflows—completely offline or on **GitHub Pages**, with no AWS account, credit card, backend, or build tools required.

Practice launching EC2 instances, configuring VPC networks, testing IAM policies and MFA, hosting static S3 websites, writing CloudFormation stacks, mounting EBS volumes in Linux, running `aws` / `docker` / `kubectl` commands in CloudShell, and exploring Databases, Migration, and Kubernetes—all in one interactive web app.

---

## Why This Project Exists

Learning AWS hands-on usually requires a real cloud account, billing alerts, and cleanup scripts to avoid surprise charges. This simulator recreates the core AWS Management Console experience and CLI/SSH workflows directly in your browser so beginners, students, and developers can safely experiment, break things, and reset anytime.

---

## Key Features

### Authentic Console Experience
- **AWS-Style Navigation**: Global top bar, Services mega-menu, Favorites bar, Region switcher (`ap-south-1` default), instant search across services, features, and live resources (`/` shortcut), light/dark mode, and collapsible sidebars.
- **20 Interactive Guided Cloud Labs**: Built-in walkthrough drawer with **Guided Mode** (step-by-step hints, next-step highlights, and *"Why"* explanations) and **Exam Mode** (hides hints and pre-filled values to test your knowledge).
- **Progress Tracking & Export**: Automatically ticks off steps as you complete real console/CLI actions, supports surgical per-lab **Reset**, and exports a clean HTML progress report with timestamps and created resource IDs.
- **100% Client-Side Persistence**: All resources, IAM sessions, terminal histories, and lab progress save locally in your browser (`localStorage`).

### Simulated AWS Services
| Category | Included Services & Interactive Workflows |
| :--- | :--- |
| **Compute** | **Amazon EC2** (Instance Launch wizard with AMI catalog, key pairs, security groups, Detailed Monitoring, EC2 Instance Connect / SSH / RDP / Serial Console tabs, Windows `.pem` password decryption + Windows Security login + RDP desktop, Custom AMIs, EBS Volumes, Snapshots, cross-region snapshot copy) |
| **Storage & CDN** | **Amazon S3** (Full-page drag-and-drop Upload, Block Public Access with `confirm` safeguard, Bucket Policy editor with public-policy validation, Static Website Hosting live preview, Versioning & Delete Markers, Cross-Bucket Replication), **Amazon CloudFront** |
| **Networking & Security** | **Amazon VPC** (IPv4/IPv6 VPCs, DNS hostnames, multi-tier Subnets, Internet Gateways, Route Tables, NAT Gateways, Security Groups, NACLs), **AWS IAM** (Users, Groups, Roles, Inline & Managed Policies with live Explicit Deny evaluation, IAM Sign-In switcher, Multi-Step MFA Wizard with Authenticator App & simulated browser Passkey prompt, Access Key creation & `.csv` download) |
| **Management & IaC** | **AWS CloudFormation** (Ready-to-deploy YAML stacks for EC2, IAM policy labs, VPCs, EBS instances, and end-to-end WordPress deployment), **Amazon CloudWatch** (CPU Alarms that trigger under real terminal load, Log Groups), **AWS CloudTrail** (Trails streaming to CloudWatch Logs, Event History) |
| **Databases** | **Amazon RDS** (Create/Start/Stop/Reboot/Delete databases + dedicated detail view with Connectivity & security, Configuration, and Monitoring tabs), **Amazon DynamoDB** (Tables & item scans) |
| **Cloud Migration** | **AWS DMS** (Replication instances, endpoints, and full-load/CDC migration tasks), **AWS Migration Hub** (Server & database migration waves) |
| **Containers & Kubernetes** | **Amazon ECR** (Docker repositories with `docker push` sync), **Amazon ECS** (Clusters & task definitions), **Amazon EKS** (Clusters, node groups, deployments, and live `kubectl` scaling) |

### Realistic Stateful Terminal Engine
- **Full-Page AWS CloudShell (`~ $`)**: Run `aws` CLI v2 (`s3`, `ec2`, `iam`, `rds`, `dynamodb`, `dms`, `ecr`, `ecs`, `eks`, `sts`, `cloudformation`, `cloudwatch`), `docker`, `kubectl` (`get`, `create deployment`, `scale`, `delete`), and direct `ssh` into running EC2 instances.
- **Expiring SigV4 Presigned URLs**: `aws s3 presign s3://<bucket>/<key> --expires-in 30` generates a realistic SigV4 presigned URL with an interactive live expiration preview.
- **Linux SSH & Windows CMD Simulation**: Strict syntax, flag, path, and `sudo` validation—mistyped commands return authentic Linux, OpenSSH, Windows CMD, or AWS CLI errors. Includes interactive **GNU nano** (`Ctrl+O` / `Ctrl+X`), live 1-second **`top`** (`q` / `Ctrl+C`), CPU stress testing (`stress --cpu 2`, `yes > /dev/null &`), and persistent EBS formatting, mounting, `/etc/fstab` auto-mount across `sudo reboot`, and cross-instance volume migration.

---

## Included Hands-On Cloud Labs (20 Scenarios)

The built-in Lab Guide walks you through 20 progressive real-world cloud exercises:

1. **AWS Console & Services Exploration** — Navigate Console Home, regions, and core service categories.
2. **Linux EC2 Launch & SSH Access** — Launch a RHEL 9 instance, download a `.pem` key pair, and connect via SSH / Windows CMD.
3. **Multi-Factor Authentication (MFA)** — Secure the root account using the Passkey or Authenticator App wizard.
4. **IAM User Creation & Sign-In** — Create an IAM user with policies and sign in via the IAM sign-in portal.
5. **Access Keys & Credentials** — Generate programmatic access keys and download the `.csv` credentials file.
6. **Windows Server EC2 & RDP** — Launch Windows Server, decrypt the Administrator password with your `.pem` key, and connect via RDP.
7. **S3 Buckets & Object Uploads** — Create buckets, manage public access settings, and upload real local files.
8. **CloudWatch CPU Alarms & Stress Testing** — Create a CPU alarm and run `stress --cpu 2` or `yes > /dev/null &` over SSH to trigger `In alarm`.
9. **CloudTrail Auditing + CloudWatch Logs** — Create a trail and inspect live JSON API audit events in CloudWatch Log Groups.
10. **S3 Static Website Hosting** — Enable static hosting, configure a `PublicRead` bucket policy, upload `index.html`, and preview the live site.
11. **S3 Versioning & Delete Markers** — Upload multiple object versions, inspect delete markers, and restore deleted files.
12. **S3 Cross-Bucket Replication** — Configure versioning and replication rules to automatically sync new objects to a destination bucket.
13. **AWS CloudShell & Presigned URLs** — Generate time-limited S3 presigned URLs in CloudShell and test access before and after expiration.
14. **Custom VPC Networking** — Build a multi-tier VPC (IPv4/IPv6), subnets, Internet Gateway, and public route tables, then launch EC2 inside it.
15. **Infrastructure as Code (CloudFormation)** — Deploy YAML stacks for EC2, IAM Explicit Deny testing (`animalpics` vs `catpics`), and VPC networks.
16. **EBS Volumes, Linux Mounting & Migration** — Format an EBS volume with XFS (`mkfs`), mount it, persist via `/etc/fstab`, test `sudo reboot`, and migrate data to a second EC2 instance.
17. **EBS Snapshots & Cross-Region Copy** — Snapshot a volume, restore a new volume from it, and copy snapshots across AWS regions.
18. **End-to-End WordPress Deployment** — Deploy a bootstrapped WordPress stack via CloudFormation, complete setup, and publish pages.
19. **Custom Amazon Machine Images (AMI)** — Capture a custom AMI from a configured EC2 instance and launch a clone from it.
20. **Bonus Cloud Workloads** — Practice **RDS**, **DynamoDB**, **DMS**, **Migration Hub**, **ECR**, **ECS**, and **EKS (`kubectl`)** directly from the console and CloudShell.

---

## Project Structure

```text
.
├── index.html                         # Entry point (plain relative paths — no bundler or server needed)
├── README.md                          # Project documentation
├── css/
│   └── styles.css                     # AWS Cloudscape-inspired UI styling & dark mode
└── js/
    ├── state.js                       # State store, localStorage persistence, IAM evaluator, CFN templates
    ├── ui_shell.js                    # Header, mega-menu, search, sidebar, breadcrumbs, 20-Lab Guide
    ├── services_compute.js            # EC2, Launch Wizard, Connect/RDP, EBS Volumes, Snapshots, AMIs
    ├── services_storage_ops.js        # S3, CloudWatch, CloudTrail, CloudFormation, CloudFront
    ├── services_net_iam.js            # VPC, Subnets, IGW, Route Tables, NAT, SGs, NACLs, IAM, MFA
    ├── services_database_migration.js # Amazon RDS (+ detail tabs), DynamoDB, AWS DMS, Migration Hub
    ├── services_containers.js         # Amazon ECR, Amazon ECS, Amazon EKS
    └── terminal_engine.js             # Full-page CloudShell, EC2 SSH/CMD terminals, Docker/kubectl, previews
