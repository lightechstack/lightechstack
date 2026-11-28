# Somasuntaram Mu

DevOps and platform engineer. I build and run cloud infrastructure on AWS and Google Cloud with Terraform and Kubernetes, and I build security and compliance into the platform instead of adding them at the end.

Open to DevOps, platform and SRE roles, remote or on-site.

[LinkedIn](https://www.linkedin.com/in/somasuntaram)

## Areas

- Infrastructure as code with Terraform, using the same patterns on AWS and Google Cloud.
- Kubernetes platforms on EKS and GKE, deployed with Helm.
- CI/CD pipelines that run secret, dependency and container scans before every deploy.
- Compliance controls written as code, to support audits such as SOC 2, PCI DSS and ISO 27001.
- Disaster recovery for multi-region setups.

## Principles

- No long-lived credentials. CI uses OIDC, and people get short-lived, audited access.
- Disaster recovery is done when a failover drill passes, not when Terraform applies.
- Cost is part of reliability. Waste hides risk.
- I only make claims I can defend. If something is not done, I say so.

## Code in this account

- [somasuntaram](https://github.com/lightechstack/somasuntaram): my portfolio site and its infrastructure. Astro on S3 and CloudFront, written in Terraform and deployed from GitHub Actions with OIDC. Four case studies. Not deployed yet.
- [.github](https://github.com/lightechstack/.github): a reusable gitleaks workflow that every repository here calls, plus the security policy and pull request template.
- [repo-template](https://github.com/lightechstack/repo-template): the starting point for new repositories, with secret scanning and the standard files already set up.
