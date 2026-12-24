# 11 · Terraform

**1. Have you worked with Terraform?**
> I haven't used Terraform in my project, but I did the same kind of changes manually: DNS records to Adobe's CDN, SSL certificates and IP allowlists. Terraform is how I'd make those changes repeatable and reviewed.

## What Terraform is

**2. What is Terraform?**
> Terraform is an Infrastructure as Code tool. We describe the infrastructure we want in configuration files, keep them in Git, and Terraform creates or changes the real resources through providers, such as AWS, Azure or a DNS provider. Because changes go through Git and a reviewed plan, they're repeatable, auditable and the same in every environment.

**3. What is Infrastructure as Code?**
> Managing infrastructure with configuration files in Git instead of manual console changes, so every change is reviewed, repeatable and recorded.

**4. Explain the Terraform workflow.**
> Init, plan and apply. Init downloads the providers, plan shows exactly what will be added, changed or destroyed, and apply makes the change.

**5. What is the difference between declarative and imperative?**
> Declarative says what the end result should be. Imperative lists the commands to run. Terraform is declarative.

**6. Why is Infrastructure as Code better than console changes?**
> Every change is reviewed in a pull request, it's the same in every environment, and there's a history of who changed what.

## State

**7. What is Terraform state?**
> The state file maps the resources in the code to the real objects and their IDs.

**8. Why use remote state?**
> In a team, the state is stored in a remote backend, like an S3 bucket or Azure storage, with locking so two people can't apply at the same time. The state can contain secrets, so it must be encrypted and never committed to Git.

**9. What is drift?**
> When someone changes a resource manually, outside Terraform. The next plan shows the difference.

**10. A resource already exists. How do you bring it under Terraform?**
> With `terraform import`. To rename a resource safely, we use a moved block.

## Modules, environments and pipelines

**11. What is a Terraform module?**
> A reusable block of Terraform code with inputs and outputs, for example one module for site DNS records.

**12. How do you manage multiple environments?**
> Each environment, like dev, stage and production, uses the same module with its own variables and its own state, so a mistake in dev can't affect production.

**13. How do you run Terraform in CI/CD?**
> A pull request triggers format and validation checks and a plan, which the team reviews, especially anything that will be destroyed. After approval, the saved plan is applied and the change is verified, for DNS with `dig` and `curl`.

**14. How does this compare to your release process?**
> It's the same idea as AEM run-mode configs and our releases: one definition, different values per environment, and approval before production.

## Terraform around AEM

**15. How can Terraform be used with AEM?**
> In AEM as a Cloud Service, Adobe manages the infrastructure, so we don't build servers for AEM itself. Terraform is useful for what's around it: DNS records pointing domains to Adobe's CDN, domain verification records, a customer-managed CDN if one is used, certificates, and one reviewed list of office IP ranges. It can also manage CI/CD infrastructure like Jenkins agents and GitHub repositories.

**16. Can you manage AEM as a Cloud Service itself with Terraform?**
> No. Adobe manages the infrastructure, and Cloud Manager settings are managed through its UI, API or the Adobe I/O CLI.

**17. Can Terraform be used for AEM 6.5?**
> Yes. For self-hosted AEM 6.5, Terraform can build the whole setup: network, servers for Author, Publish and Dispatcher, load balancer, storage and DNS.

**18. How would you automate your DNS go-live with Terraform?**
> In my project I did these changes manually: SSL in Cloud Manager, DNS records to Adobe's CDN with the network team, and an IP allowlist update when one region's authors got a 403. With Terraform, the DNS records and the IP range list would be code, reviewed in a pull request, and the missing range would have been caught earlier.
