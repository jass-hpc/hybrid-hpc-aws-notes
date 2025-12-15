# Hybrid HPC on AWS – Notes & Reference Architecture

This repository documents a real-world hybrid HPC architecture where
short-running, interruptible HPC workloads were executed on AWS using
Spot Instances, while maintaining integration with an existing
IBM Spectrum LSF environment.

The goal was to extend on-prem HPC capacity into the cloud for burst
compute in a cost-efficient and operationally safe way.

---

## Use Case

- Offload **short-running LSF jobs** to AWS Spot capacity
- Preserve existing **LSF job submission workflows**
- Reduce on-prem overprovisioning
- Optimize cost without sacrificing reliability

Workloads were selected based on runtime, retry tolerance, and
interruptibility.

---

## High-Level Architecture

- On-prem LSF scheduler manages job submission
- Eligible jobs are routed to cloud-backed queues
- AWS-based worker nodes dynamically scale based on demand
- Spot interruptions handled via job retry and runtime constraints

---

## AWS Services Used

- **Amazon EC2 (Spot Instances)** – Cost-optimized compute capacity
- **Auto Scaling Groups** – Dynamic scaling of worker nodes
- **Amazon VPC** – Isolated and secure network environment
- **Security Groups & Subnets** – Traffic control and segmentation
- **IAM Roles** – Instance and service-level permissions
- **Amazon S3** – Job artifacts, logs, and intermediate outputs
- **Amazon EBS / Instance Store** – Local and persistent storage
- **CloudWatch** – Instance health and basic monitoring

---

## Scheduler Integration (LSF)

- LSF queues configured to target cloud-backed execution hosts
- Runtime limits enforced to reduce Spot interruption risk
- Automatic job resubmission for interrupted jobs
- Consistent environment configuration between on-prem and cloud nodes

---

## Key Design Considerations

- Job suitability analysis (runtime, restart behavior)
- Cost vs reliability tradeoffs using Spot capacity
- Automation-first provisioning to match on-prem standards
- Minimal disruption to end users

---

## Outcome

- Significant cost reduction for burst compute workloads
- Improved turnaround time during peak demand
- Proven model for hybrid HPC cloud adoption
- Foundation for future cloud-based HPC expansion

---

## Notes

This repository contains documentation and reference patterns only.
Production implementations were part of internal, proprietary systems.

