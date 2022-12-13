Cert-manager is an open-source tool that manages X.509 certificates specifically for cloud native Kubernetes or OpenShift environments [1]. It was originally created by Jetstack (now part of Venafi) and was donated to Cloud Native Computing Foundation (CNCF) in 2020. Cert-manager obtains certificates from a variety of Issuers, both popular public Issuers as well as private Issuers, and ensures the certificates are valid and up-to-date. It also attempts to renew certificates at a configured time before expiry.

End-users of cert-manager like software developers, Quality Assurance Engineers and Site Reliability Engineers (SREs) currently face challenges with testing the capabilities and robustness of Kubernetes cluster deployments with cert-manager. This project addresses this challenge using chaos engineering. 

Chaos engineering is a method commonly used to enhance the stability and resiliency of the systems running. Creating reliable software is a fundamental necessity for modern cloud applications and architectures. Venafi is looking to build a custom-built issuer (henceforth called Chaos Issuer) to aid users in architecting resilient and stable systems against deployment of cert-manager in Kubernetes clusters.

- [Home](https://github.com/kxk-4498/Venafi-test-wizard/wiki)
- [Design Philosophy](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Design-Philosophy)
    - [Architecture Diagram](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Design-Philosophy#Architecture-Diagram)
    - [Steady Flow Diagram](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Design-Philosophy#Steady-Flow-Diagram)
    - [End to End scenarios](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Design-Philosophy#End-to-End-scenarios)
- [Chaos Scenarios](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Chaos-Scenarios)
    - [Network Chaos](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Chaos-Scenarios#Network-Chaos)
    - [CertificateRequest Controller Chaos](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Chaos-Scenarios#CertificateRequest-Controller-Chaos)
    - [Implementation](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Chaos-Scenarios#Implementation)
- [CLI Script](https://github.com/kxk-4498/Venafi-test-wizard/wiki/CLI-Script)
- [Code-Walkthrough](https://github.com/kxk-4498/Venafi-test-wizard/wiki/Code-Walkthrough)