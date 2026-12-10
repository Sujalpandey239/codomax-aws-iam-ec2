# codomax-aws-iam-ec2

- **Intern:** Sujal Pandey (`CDS/INT/2026/26110569`) — Codomax Digital Solutions (AWS Cloud & DevOps Track)
- **EC2 Compute:** Deployed `codomax-mod2-web` on an Amazon Linux 2023 `t3.micro` instance (`ap-south-1b`) running Apache HTTP Server (`httpd`) via EC2 User Data.
- **Network Security:** Configured Security Group `launch-wizard-1` to allow inbound HTTP traffic on **Port 80** so the static HTML page (`index.html`) is publicly accessible.
- **IAM Least Privilege:** Defined a scoped IAM policy (`iam-least-privilege-policy.json`) granting only essential `ec2:DescribeInstances`, `ec2:StartInstances`, and `ec2:StopInstances` permissions.
