# Cloud infrastructure selection

We have chosen Microsoft Azure as the cloud virtual machine service for this project Yovi_es3b.

## Context

To deploy and run Yovi_es3b in a production-like environment accessible by external users and bots, a reliable cloud infrastructure was required to host backend services, Docker containers, and other infrastructure components.

## Alternatives Considered

Microsoft Azure – Chosen for its robust support for virtual machines, seamless integration with Docker and team's familiarity.

Amazon Web Services – Considered because of its maturity and extensive services, but deemed more complex to manage for this scope.

Google Cloud Platform (GCP) – Considered due to competitive pricing and performance, but offered fewer specific benefits for this project’s existing infrastructure and tooling preferences.

## Decision

Microsoft Azure was selected as the cloud service provider to host the Yovi_es3b project, using virtual machines for core infrastructure components.

### The main reasons for this decision are:

Full environment control: Virtual machines allow complete customization of OS, Docker, network settings, and deployed software.

Docker compatibility: Azure VMs support Docker containers and compose workflows used.

Scalability and availability: Azure provides easy scaling options and reliability for production usage.

Security and monitoring: Built-in networking rules, firewalls, and management tools simplify secure deployment.

Azure for Students benefits: The availability of Azure for Students credits significantly influenced the decision. It allows access to cloud resources without additional financial cost for the team, making it a practical and economically sustainable choice for an academic project like this one.

## Consequences
### Positive Consequences

High flexibility in configuring and customizing virtual environments.

Easy integration with Docker-based deployments used by the project.

Reliable infrastructure suited for both development and production.

Monitoring, backup, and security features built into Azure.

Scalability paths if the project grows in scope or user base.

### Negative Consequences

Higher operational complexity compared to fully managed platforms.

Responsibility for OS updates, patching, and maintenance lies with the team.

Potentially higher costs if resources are not optimized correctly.