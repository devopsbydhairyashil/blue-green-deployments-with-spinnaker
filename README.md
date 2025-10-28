# blue-green-deployments-with-spinnaker

Continuous delivery pipeline that demonstrates blue-green deployment strategy using Spinnaker on AWS EC2/ALB.
This repo contains a sample CloudFormation template for the application stack, a Spinnaker pipeline spec example and helper scripts
to simulate traffic shifting during deployment.

## Contents
- `spinnaker/` - pipeline spec and example artifact configurations
- `cloudformation/` - stack templates for web servers + ALB
- `docs/` - deployment strategy and verification checklist

## Highlights
- Pipeline automates image bake, deploy to a standby ASG, swap traffic on ALB, and destroy old ASG on success.
- Health checks and automated rollbacks are enforced.
- Uses parameterized CloudFormation templates to create isolated environments.

## Local testing
Spinnaker requires a running Spinnaker control plane. This repo includes pipeline spec that can be imported into a Spinnaker instance.

---

Connect with me on LinkedIn: https://www.linkedin.com/in/dhairyashilclouddevops/


---

License: MIT. See LICENSE file.
