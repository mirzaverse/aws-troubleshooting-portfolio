# aws-troubleshooting-portfolio
When AWS breaks, I don't guess—I diagnose. Real-world cloud incidents, root-cause analyses, and CLI-driven fixes.
# AWS Operations Runbooks & Troubleshooting Playbooks

Production-oriented AWS technical scenarios, diagnostic workflows, and verifiable pass/fail evaluation rubrics—focused on IAM, EC2/VPC networking, S3, and CloudWatch operations.

**Author:** Mohsin Mirza | **Focus:** Enterprise IT Infrastructure, Cloud Security & Technical Documentation

---

## Runbook 01: Private EC2 to S3 Connectivity Without Public Internet

* **Scenario:** An EC2 instance running inside a private subnet needs to list and download objects from an S3 bucket without routing traffic over the public internet or adding a NAT Gateway.
* **Constraints:**
  * Do not attach a public IP to the EC2 instance.
  * Minimize ongoing AWS costs (avoid NAT Gateway charges).
  * Enforce least-privilege IAM permissions.
* **Resolution Procedure:**
  1. Verify the VPC's private **Route Table** associated with the instance's subnet.
  2. Create a **Gateway VPC Endpoint** for `com.amazonaws.<region>.s3` and attach it to that private route table.
  3. Attach an **IAM Instance Profile** to the EC2 instance with a policy allowing only `s3:ListBucket` and `s3:GetObject` on the target bucket ARN.
  4. Verify outbound HTTPS (port 443) is allowed in the instance's **Security Group** (and NACL if customized).
  5. Test access from the instance using `aws s3 ls s3://<bucket-name>`.
* **Verification / Pass Criteria:**
  * Command returns bucket contents with exit code `0`.
  * Route table shows an active prefix-list route (`pl-...`) pointing to `vpce-...`.
  * Instance has no public IPv4 address.
* **Common Pitfalls:**
  * Creating the VPC endpoint but forgetting to associate it with the *private* route table.
  * Granting `s3:*` on `*` instead of scoping to the specific bucket and object ARNs.

---

## Runbook 02: Cross-Account S3 Read-Only Access (`AccessDenied` Resolution)

* **Scenario:** An IAM role in Account A fails with `AccessDenied` when attempting to read objects from an S3 bucket owned by Account B.
* **Constraints:**
  * Do not make the bucket public.
  * Do not use long-term IAM access keys.
* **Resolution Procedure:**
  1. Check the **S3 Bucket Policy** in Account B to confirm it explicitly allows `s3:GetObject` and `s3:ListBucket` for Account A's role ARN (`Principal`).
  2. Check the **IAM Identity Policy** on the role in Account A to confirm it also allows those same actions on Account B's bucket ARN (cross-account access requires *both* sides to allow).
  3. Confirm **S3 Block Public Access** does not interfere (it blocks public policies, not explicit cross-account IAM principals).
  4. If the objects are encrypted with a **Customer Managed KMS Key**, ensure the key policy in Account B grants `kms:Decrypt` to Account A's role.
* **Verification / Pass Criteria:**
  * `aws s3 cp s3://<account-b-bucket>/test.txt .` succeeds using assumed role credentials from Account A.
* **Common Pitfalls:**
  * Updating only the Bucket Policy while forgetting the Identity Policy in Account A (or vice versa).
  * Overlooking KMS key permissions on encrypted objects.

---

## Runbook 03: EC2 High CPU Alerting & Automated Notification (CloudWatch)

* **Scenario:** Operations needs an automated email alert whenever a production EC2 instance sustains CPU utilization above 80% for 10 consecutive minutes.
* **Constraints:**
  * Avoid noisy single-spike false alerts.
  * Use native AWS monitoring services with minimal overhead.
* **Resolution Procedure:**
  1. Create an **SNS Topic** and subscribe the ops email address (confirm subscription via email).
  2. Open **CloudWatch → Alarms → Create alarm**.
  3. Select metric **EC2 → Per-Instance Metrics → `CPUUtilization`** for the target instance ID.
  4. Configure **Period:** `5 minutes`, **Evaluation Periods:** `2` (or `1 minute` × `10` datapoints), **Threshold:** Greater than `80`.
  5. Set **Alarm state trigger** to notify the created SNS topic.
* **Verification / Pass Criteria:**
  * Alarm shows `OK` under normal load and transitions to `In alarm` (triggering email delivery) during a controlled stress test.
* **Common Pitfalls:**
  * Leaving SNS email subscription in `Pending confirmation` state.
  * Setting only 1 evaluation period, causing brief boot/cron spikes to trigger alerts.
