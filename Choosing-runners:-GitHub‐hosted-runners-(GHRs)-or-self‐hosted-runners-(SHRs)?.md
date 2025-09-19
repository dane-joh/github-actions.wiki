## What is a runner?

In GitHub Actions, a _runner_ is a **virtual machine (VM) or Docker container** that executes _a job_ assigned to it by GitHub Actions.

Here's how jobs are assigned to and executed on runners within GitHub Actions:

> In order to receive and execute an assigned job (i.e. job-to-runner assignment is 1:1), a runner must first of all be configured with the GitHub Actions [runner application](https://github.com/actions/runner). When a user triggers a workflow to run in GitHub Actions, the GitHub Actions control plane parses the workflow file, extracts each job defined in the workflow, and then assigns each job (via coordination with an instance of the runner application) to its own _dedicated_ runner for job execution. Progress and end results of job execution are sent by the runner back to the GitHub Actions control plane for observability purposes.

In essence, a runner is a **job execution environment** for GitHub Actions. 

Teams must decide whether they want their CI/CD job execution in GitHub Actions to run on **GitHub-hosted runners (GHRs)** OR **self-hosted runners (SHRs)**. Read on for **guidance in making this decision**. 👇 

## The TL;DR on choosing a runner type

**GitHub-hosted runners (GHRs) are GitHub's official best practices recommendation** for job execution within GitHub Actions due to the fact that GHRs **meet or surpass team requirements** related to **security, performance, availability, total cost, and ease of troubleshooting for most Actions use cases**.

In use cases where GHRs cannot meet an operational requirement, GitHub encourages teams to evaluate self-hosted runners (SHRs) as an alternative resort.

Looking beyond the ability of GHRs to systematically and broadly meet and even surpass key operational requirements, here's the high-level differentiated value proposition leading GitHub to recommend that teams **evaluate GHRs first**... 👇 

<img width="1004" height="564" alt="Image" src="https://github.com/user-attachments/assets/99d66d13-1d29-4785-9899-f7e27fb88594" />

_This graphic briefly summarizes the differentiated value proposition of using GHRs (as compared to using SHRs)_

## Introduction to Github-hosted runners (GHRs)

### Ephemeral VMs

GHRs are provisioned as **ephemeral virtual machines (VMs)** based on Microsoft's Azure Virtual Machines cloud service. 

- **Dedicated to one job.** Each VM is created to run a single job and then destroyed once that job is completed.
- **Clean image per run.** Each VM is provisioned with a clean image sourced from [GitHub's managed images repository](https://github.com/actions/runner-images) OR from a [customer-generated custom image](https://docs.github.com/en/early-access/actions/custom-images). For images provided by GitHub, teams can [view a software bill of materials (SBOM)](https://docs.github.com/en/actions/reference/security/secure-use#reviewing-the-supply-chain-for-github-hosted-runners) to see what software was pre-installed on the runner.
- **Network-isolated.** Each VM is network-isolated from other VMs in the GHR fleet. No other VM in the GHR fleet can communicate with it and vice versa. In likewise fashion, no externally-initiated traffic can reach the VM. Additionally, GitHub does not provide direct SSH (or RDP) access to GitHub-hosted runners for interactive debugging or general system access.
- **Short queues.** GitHub maintains a pool of freshly re-imaged VMs waiting in standby for job assignment in an effort to keep job queuing times short for GitHub Actions users.
- **Logging.** Logs from job runs are sent from each VM to GitHub.com for observability and troubleshooting purposes.

### VM types and sizes

As it pertains to runner hardware, OS support, and sizing, the GHR fleet presently (as of September 2025) features the following instance types and sizes (i.e. SKUs): 

<img width="1003" height="566" alt="Image" src="https://github.com/user-attachments/assets/6737a38f-e7aa-4291-a79c-d907949002db" />

_This graphic summarizes the current state of the GHR fleet, showcasing both instance type/sizes and GitHub's "security by default" design of GHRs as job execution environments_

GitHub plans to add more types and sizes (i.e. SKUs) in the halves to come with the present intent of adding more GPU-enabled SKUs, as well as SKUs featuring compute, memory, and storage optimization.

### Runner Images

As mentioned above, GHRs by default use managed images secured, updated and provided by GitHub. These managed images (view the [actions/runner-images public repo](https://github.com/actions/runner-images)) feature a host of pre-installed tools as well as a software bill of material (SBOM) that using teams can factor into their SLSA attestation practices. 

Additionally, as mentioned above, **customers can generate their own custom images for GHRs** by using the [custom images generation feature](https://docs.github.com/en/early-access/actions/custom-images) offered by GitHub. This feature presently supports both Linux- and Windows-based GHRs. GitHub's intent is to add support for macOS-based GHRs in the future.

<img width="692" height="426" alt="Image" src="https://github.com/user-attachments/assets/328fb1be-f817-4522-bcfe-95fecfebdcbe" />

_Screen clipping taken from the actions/runner-images public repo on September 9, 2025_

### Secure network connectivity to private network resources

When it comes to providing GHRs as a service, our foremost concern is to provide a **_secure job execution service_** to teams. That starts with isolating the execution environment (i.e. ephemeral network-isolated VMs) and then continues on with **hardening GHR network access to private resources residing in private networks that GHRs need access to**. 

Per [this official docs article](https://docs.github.com/en/actions/concepts/runners/private-networking), **GitHub recommends utilizing one of following four secure network configurations** (or a combination of these configurations) to secure GHR network access to private network resources (i.e. in an AWS or GCP VPC, Azure VNET or on-premises vLAN):

<img width="1002" height="563" alt="Image" src="https://github.com/user-attachments/assets/cb5e2118-c1d8-4339-aa35-e9c1d3738e57" />

_This graphic outlines the four network configurations that Actions users can implement to secure GHR access to private resources running in private networks_

**GitHub (i.e. per the github/github repo), as _Customer 0_, prioritizes using GHRs** over SHRs for security purposes (i.e. zero trust network microsegmentation and SLSA Level 3 build isolation OOTB _and_ keeping highly-targeted runners out and away from private resources) and today **uses a combination of the OIDC API Gateway** (read more about their work [here](https://github.blog/engineering/how-github-uses-github-actions-and-actions-larger-runners-to-build-and-test-github-com/#private-service-access)) **and a mesh network overlay** (using Tailscale) to secure access to private resources running in GitHub on-premises datacenters (down to the job level).

Many other top GHR-consuming teams with some degree of investment in Azure and Azure networking **opt instead for Azure private networking**. In this network configuration, GitHub continues to provide the fully-managed runner service (i.e. using ephemeral VMs) but **the customer owns the networking** via assignment of the vNIC Azure resources to their subscriptions and networks.

And **some use cases do not require such hardening**, as runners don't need to access internal private resources.

> **NOTE:** Azure private networking and dedicated static IPs are **NOT currently supported for macOS-based GHRs or the _standard class_ of GHRs** (see screen clipping of the GHR fleet above for reference). It is GitHub's intent to add Azure private networking capabilities to the GHR MacCloud in the future.

### Usage Governance

Teams using GitHub Actions can control their users' access to and usage of GHRs by using the following governance controls:

- **Settings.** You can enable or disable Actions usage all-up via GitHub Settings. Read more [here](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository#about-github-actions-permissions-for-your-repository).
- **RBAC permissions.** Control access to **role-assigned permissions related to creating/managing runners and runner group policies**. Do this by carefully defining and monitoring who has the privilege of operating in the following roles: enterprise owners, org owners, CI/CD admins (an org role), and custom org roles with assigned permissions.
- **Runner group policies.** Runner groups are policy objects that grant/deny access to GHR SKUs. They currently apply to the larger class of GHRs for Linux and Windows, with support for macOS coming soon. They do NOT apply to the standard class of GHRs. **Without runner groups, users _cannot_ use larger runners**. To restrict usage of standard runners and/or macOS-based GHRs, create a support ticket with GitHub and ask GitHub to disable these runners. Read more [here](https://docs.github.com/en/actions/how-tos/manage-runners/larger-runners/control-access).
- **Cost centers and budgets.** Teams can use a combination of **cost centers** and **budgets** with alerts and spending limits to track and control usage of GHRs as well. Additionally, teams can use these governance objects to perform easy chargeback to the various teams using GHRs across the Org or Enterprise. Read more [here](https://docs.github.com/en/billing/tutorials/set-up-budgets).

<img width="981" height="236" alt="Image" src="https://github.com/user-attachments/assets/06752799-5d48-4020-976b-c10dbd4c79b4" />

_Screen clipping from the GitHub billing interface showcasing scoped budgets and spending limits for GHR usage_

### Pricing

GitHub charges for use of GHRs according to a **per-minute pricing model**. 

- **Rounding.** Every job run on a GHR is rounded up to the nearest minute after the job completes
- **Monthly billing.** Using organizations and teams are billed for GHR usage on a monthly basis
- **Free $400/month.** Customers with active GHE licensing are given a free $400/month to be used only on select GHR SKUs (i.e. standard GHR SKUs - see GHR fleet graphic above ☝️) for initial usage/experimentation
- **Free for public repos.** Open source community usage of standard GHRs in public repositories is free of charge (as subject to GitHub discretion)
- **Billing through Azure.** Customers may pay for GHR usage directly through GitHub or indirectly through Microsoft by using active Azure subscription IDs. In the latter case, Microsoft Azure Commitment Discounts (ACD) apply to GHR usage.
- **Savings plans.** _Scale usage_ discounts (i.e. savings plans) may be discussed with GitHub sales teams.

**The price of a GHR minute is an "all-inclusive price"** featuring the cost of compute, storage (i.e. not caching or artifact storage), networking, auto-scaling, patching and a host of other value-added services. Here's a summary of the value consumed in a GHR minute... 👇 **NOTE: With SHRs, customers must design, implement and manage all of this on their own time and with their own effort** while additionally paying a public cloud provider for compute, storage, networking and various governance services.

<img width="964" height="546" alt="Image" src="https://github.com/user-attachments/assets/3dbf47b1-f4d2-4e11-8cd0-af83b1236a8a" />

_This screen clipping highlights the "all costs included" nature of a charge GHR usage minute_

As of September 2025, **here are the per-minute list pricing rates for GHR instance types/sizes**:

<img width="735" height="419" alt="Image" src="https://github.com/user-attachments/assets/199bce84-1194-44e8-93f4-c7221ab3b7db" />

_The list pricing rate for the 1-core standard GHR SKU is TBD as it currently sits in private preview_

To **estimate the cost of using GHRs with GitHub Actions**, please [check out guidance in this issue](https://github.com/dane-joh/github-actions/issues/2).

## GHRs or SHRs: Which runner type should I use?

### Evaluate according to the 5 operational concerns of runner administration

When making a decision on whether to use GitHub-hosted runners (GHRs) or self-hosted runners (SHRs) for job execution within GitHub Actions, teams should first consider **which runner type puts them in the best position to meet and surpass key operational requirements** related to:

- **Security** i.e. isolation of the job run and degree of control over its access to resources
- **Performance** i.e. speed of the job run
- **Availability** i.e. resiliency of the infrastructure platform providing runners for job execution
- **Total cost** i.e. the cost of infrastructure/software services + the cost of implementing and maintaining
- **Troubleshooting** i.e. ease of troubleshooting

We call these five requirements arenas the **"5 Operational Concerns of Runner Administration"**.  For **most use cases** that we encounter in the wild, **GHRs can meet or surpass teams' requirements related to each of the five "OCs"** listed in the bulleted list above _and_ the graphics below. 👇 

<img width="1004" height="563" alt="Image" src="https://github.com/user-attachments/assets/6beb47c8-007a-4d18-9154-f2dd0b4725d5" />

_These are the five operational concerns of CI/CD runner administration_

<img width="957" height="537" alt="Image" src="https://github.com/user-attachments/assets/0d687034-b77c-4b0f-bbe0-cf58ab9cbb38" />

_GHRs meet or surpass requirements in each area of concern for most use cases, small and large_

### GHRs generally outperform SHRs

In light of the 5 operational concerns, when compared to SHRs, GHRs, for most uses cases, **generally outperform their SHR alternative counterparts**:

| Operational Concern | GHR vs. SHR Comparison Commentary |
| ----------- | ----------- |
| **Security** | As described earlier on in this issue, **GHRs are network-isolated and ephemeral VMs** that are booted from clean images for each and every job run and are dedicated to running a single job _only_ in their lifetime. Because they reside in GitHub-secure private networks, GHRs give customers **zero trust network microsegmentation** and **SLSA Level 3 build isolation** out of the box. With SHRs, namely Docker container runners living on Kubernetes and the Actions Runner Controller (ARC), such isolation _is not the default reality_. Customers opting for SHRs must design for this, implement it, and then monitor it for drift, malicious or careless developer activity, and vulnerabilities as SHRs already live behind the firewall, in the private network, and adjacent to private resources. **CI/CD runners are a favorite target for hackers.** That said, with the right attack plan, a bad actor can convert a SHR (especially in the case of container escape) into both a foothold and launchpad to execute malicious shell commands and move through your network to private resources. **Instead of attempting to rebuild what GitHub has already built with GHRs in terms of isolation, GitHub recommends that teams evaluate GHRs first, looking to secure network configurations for GHR-to-private resource network communication to secure access to private resources** in private networks (i.e. OIDC API gateway, mesh network overlay, Azure private networking, etc.). 
| **Performance** | Considering GHR support of both x64 and arm64 hardware, multiple OSes (Ubuntu, Windows Server/Desktop, and macOS), and various instance sizes, the auto-scaling, caching and managed/custom images services, and the fact that GitHub keeps a warm buffer of idle runners waiting for jobs to keep queues short, teams should have no issues with achieving high levels of performance on GHRs that rival or surpass performance experience on SHRs. **That said, we typically see shorter queue times on GHRs than we do with SHRs.** **NOTE:** Teams must "tune" their SHR clusters to properly auto-scale and maintain short queue times, both upfront and in ongoing fashion. |
| **Availability** | GitHub provides a **financially-backed SLA of 99.9% for Actions and GHRs**. It's challenging if not impossible to provide a better SLA than this by using SHRs. [Read more about the math here on Ken Muse's blog](https://www.kenmuse.com/blog/understanding-the-sla-of-arc/).
| **Total Cost** | Users of GHRs will pay a higher cost of sale than they would with using SHRs per-minute. **However, users of SHRs should prepare to tackle a large load of labor costs related to effectively implementing and managing secure, performant and highly available SHR clusters in ongoing fashion.** With GHRs, such labor costs are minimal. That said, **from a total cost of ownership (TCO) point of view, GHRs often come out as the more desirable option**, especially **if using GHRs at scale** and consuming minutes via a GitHub savings or discount plan of some kind. GHRs are **fully-managed and turnkey** and free up administrators (i.e. platform engineering, SRE, DevOps, infrastructure operations) to **focus labor efforts on bringing polish to the overall CI/CD DevEx** (as compared to managing and troubleshooting infrastructure and mitigating security risk). **NOTE: The per-minute price of running a GHR is a "buffet" minute, meaning that per-minute price is essentially an "all costs included" price.** See the graphic pasted earlier on. 👆 |
| **Troubleshooting** | To effectively troubleshoot issues experienced with SHRs on Kubernetes, teams must put in the work beforehand to make sure they have a proper monitoring and logging system in place to enable rapid issue investigation and mitigation. Additionally, administrators must be highly skilled Kubernetes experts. **With GHRs, Kubernetes is removed from the equation and teams can work with GitHub support professionals to resolve issues with GHRs**, if not yet already in the process of being resolved by engineering prior to teams reaching out via support tickets. 

### Comparing GHRs and SHRS side-by-side

Here are two tables side-by-side **comparing GHRs versus SHRs in tabular fashion** 👇 :

<img width="961" height="541" alt="Image" src="https://github.com/user-attachments/assets/24095c5c-f87c-47d4-8f70-d661de293c82" />

<img width="961" height="540" alt="Image" src="https://github.com/user-attachments/assets/14c766a5-5084-458e-98d7-eebd0266bdd4" />

_These two tables provide a side-by-side comparison of GHRs versus SHRs_

### In a few use cases, GHRs may not be the best option

GHRs will not be the best option for _several_ use cases. In such cases where they are not, GitHub recommends evaluating SHRs (using Actions Runner Controller and Kubernetes) as an alternative. **This graphic with the table pasted below 👇 will help you understand where SHRs may be the better option for job execution**:

<img width="961" height="541" alt="Image" src="https://github.com/user-attachments/assets/cb19862e-b2b9-425c-b145-699b6b262f46" />

_This table outlines several uses cases where SHRs may be the better option for job execution as compared to GHRs_

### GHRs are GitHub's best practice recommendation for job execution

With all of this outlined and explained, **GitHub officially recommends that customers evaluate GHRs _first_, turning only to SHR evaluation if a notable runner administration requirement _clearly_ cannot be met.**

The high-level benefits that organizations and teams experience when using GHRs (over SHRs) include:

- **Better CI/CD security posture** for job execution and private network/private resource access due to the isolated nature of job execution on GHRs. This is the **primary reason that GitHub, as a _Customer 0_ success story, uses GHRs for 99.9%+ of CI/CD automation in the github/github repo**. And please **note, as mentioned above**: GitHub uses a combination of secure networking configurations to secure GHR access to private resources in their on-premises datacenters.
- **Notably less administration and more development velocity** due to the fact that GHRs are fully-managed and turnkey, thus repurposing the time and effort of administrators and developers to focus on shipping code and pursuing DevEx continuous improvement
- **Easier fiscal accountability** amongst CI/CD-using teams due out-of-the-box chargeback features provided by the GitHub billing platform for metered services like GitHub Actions and GHRs
- **Easier usage of GitHub background agents and code/secret scanning** due to the fact that Copilot Coding Agent (and future background agents in GitHub.com) and GitHub Advanced Security (code scanning, secret scanning, dependabot analysis) are default engineered to use GitHub Actions and GHRs. **Please see the graphic below**. 👇 

<img width="863" height="485" alt="Image" src="https://github.com/user-attachments/assets/be181a97-4cee-4966-9411-ad230cff31d3" />

_This graphic points out that GitHub has intentionally engineered other GitHub products to use GitHub Actions and GHRs for task and job execution by default (due to benefits described above, starting with security), with some featuring the alternative ability to use SHRs_

<img width="863" height="484" alt="Image" src="https://github.com/user-attachments/assets/82bb9bf7-2f17-4bde-a57a-fe5cbbf144db" />

_This graphic features a screen clipping from Actions Usage Metrics showcasing GitHub engineering's almost exclusive use of GHRs for CI/CD automation in the github/github repo_