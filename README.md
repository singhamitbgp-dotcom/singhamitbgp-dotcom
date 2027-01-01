<div align="center">

<!-- ANIMATED HEADER BANNER (AZURE TO CYBER CYAN WAVE) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020D1A,35:0078D4,100:00F2FE&height=220&section=header&text=AMIT%20ANAND&fontSize=48&fontColor=ffffff&fontAlignY=42&animation=fadeIn" alt="Amit Anand Header Banner" width="100%" />

<br/>

<!-- ANIMATED TYPING SVG HEADLINE -->
<a href="https://www.linkedin.com/in/amit-anand-294a3594">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=21&pause=1100&color=0078D4&center=true&vCenter=true&width=900&height=50&lines=Azure+DevOps+Engineer+%26+Cloud+Infrastructure+Builder;Microsoft+Azure+%7C+AWS+%7C+Google+Cloud+(GCP);Enterprise+IaC+with+Terraform+%26+Ansible;Kubernetes+(AKS)+%26+Docker+Containers;DevSecOps+with+Checkov%2C+Trivy+%26+TFLint;Building+Modular+Azure+Landing+Zones" alt="Animated Typing Headline" />
</a>

### 🔷 Azure DevOps Engineer | Cloud & Terraform Infrastructure Engineer

**Cloud Infrastructure · Terraform Modular IaC · DevSecOps · Kubernetes (AKS)**

<br/>

<!-- QUICK BADGES BAR -->
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amit-anand-294a3594)
[![Email](https://img.shields.io/badge/Email-singhamitbgp%40gmail.com-0078D4?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhamitbgp@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-singhamitbgp--dotcom-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/singhamitbgp-dotcom)
[![Cloud Stack](https://img.shields.io/badge/Cloud-Azure%20%7C%20AWS%20%7C%20GCP-232F3E?style=for-the-badge&logo=icloud&logoColor=white)](https://github.com/singhamitbgp-dotcom)
[![Location](https://img.shields.io/badge/Location-India-107C41?style=for-the-badge&logo=googlemaps&logoColor=white)](https://maps.google.com)

</div>

---

## 👨‍💻 Executive Summary

> **"Architecting scalable cloud platforms, resilient automation pipelines, and secure infrastructure as code."**

I am an **Azure DevOps & Cloud Infrastructure Engineer** focused on **Microsoft Azure**, **Terraform (IaC)**, **GitHub Actions**, **Azure DevOps**, **Kubernetes (AKS)**, **Docker**, and **DevSecOps**.

I design and build reusable **parent-child Terraform modules**, automated CI/CD workflows, and structured Azure networking architectures (Resource Groups, VNets, Subnets, NSGs, Public IPs, NICs, and Virtual Machines).

* 🎯 **Core Domains:** Infrastructure as Code (Terraform), Cloud Architecture (Azure / AWS / GCP), Kubernetes (AKS), CI/CD Automation (Azure DevOps & GitHub Actions), DevSecOps.
* 💼 **Open To:** Cloud & DevOps Engineering Roles, Infrastructure Automation Projects, and Collaboration.

---

## 🏛️ Enterprise Multi-Cloud & DevOps Architecture Blueprint

```mermaid
flowchart LR
    subgraph Developer["👨‍💻 Developer & Version Control"]
        GIT["Git / GitHub / Azure Repos"] --> PR["Branching & Controlled Pull Requests"]
    end

    subgraph CI_CD["⚙️ Automated CI/CD & DevSecOps Gate"]
        PR --> PIPELINE["Azure DevOps / GitHub Actions"]
        subgraph Security["🛡️ Shift-Left Security Scans"]
            TFLINT["TFLint Syntax Check"]
            CHECKOV["Checkov IaC Compliance"]
            TRIVY["Trivy Container Scan"]
            SONAR["SonarQube Quality Gate"]
        end
        PIPELINE --> Security
    end

    subgraph IaC["🏗️ Infrastructure as Code"]
        Security --> TF["Terraform Core Engine"]
        TF --> BACKEND["Azure Blob Remote State + Concurrency Lease Locking"]
        TF --> MODULES["Reusable Enterprise Modules"]
    end

    subgraph MultiCloud["☁️ Enterprise Multi-Cloud Deployments"]
        MODULES --> AZURE["🔷 Microsoft Azure\n(Hub-Spoke VNet, AKS, Key Vault, App Gateway)"]
        MODULES --> AWS["🔶 Amazon Web Services\n(VPC, EKS, S3, IAM)"]
        MODULES --> GCP["🔴 Google Cloud Platform\n(VPC, GKE, Cloud Storage)"]
    end

    subgraph Monitoring["📊 Observability & Reliability"]
        AZURE & AWS & GCP --> OBS["Prometheus | Grafana | Azure Monitor | Log Analytics"]
    end

    classDef primary fill:#0078D4,stroke:#002050,stroke-width:2px,color:#fff;
    classDef security fill:#D83B01,stroke:#701200,stroke-width:2px,color:#fff;
    classDef cloud fill:#107C41,stroke:#043918,stroke-width:2px,color:#fff;
    class AZURE,AWS,GCP cloud;
    class Security,TFLINT,CHECKOV,TRIVY,SONAR security;
```

#### 🔑 Key Architecture & Security Pillars:
* 🏛️ **Modular Azure Landing Zone:** Clean parent-child Terraform modules separating root orchestration from reusable child resource definitions.
* 🛡️ **Shift-Left DevSecOps:** Automated security checks (Checkov, TFLint, Trivy) embedded into CI/CD pipelines to catch misconfigurations early.
* 🔒 **State Integrity & Zero Secrets:** Remote state management with locking and dynamic credential injection via Azure Key Vault / GitHub Secrets.
* 📊 **Observability & Reliability:** End-to-end monitoring and diagnostics with Azure Monitor, Log Analytics, Prometheus, and Grafana.

---

## 🧰 Technology Stack & Tooling

<div align="center">

### 🌐 Cloud, Containers & Automation Toolchain
[![Tech Stack](https://skillicons.dev/icons?i=azure,aws,gcp,terraform,kubernetes,docker,githubactions,ansible,linux,bash,powershell,python&perline=6)](https://skillicons.dev)

</div>

<br/>

| Domain | Skills & Tools |
| :--- | :--- |
| ☁️ **Cloud Platforms** | **Microsoft Azure** (Primary), **AWS** (Amazon Web Services), **GCP** (Google Cloud Platform) |
| 🏗️ **Infrastructure as Code (IaC)** | **Terraform** (Parent-Child Modules, `for_each`, Remote State, Data Blocks, Variables & Outputs), **Ansible** |
| ☸️ **Containers & Orchestration** | **Kubernetes**, **Azure Kubernetes Service (AKS)**, **Docker**, Azure Container Registry (ACR), Helm |
| 🔄 **CI/CD & Source Control** | **GitHub Actions**, **Azure DevOps YAML Pipelines**, Git, GitHub, Pull Request Workflows |
| 🌐 **Azure Networking** | VNets, Subnets, NSGs, Public IPs, NICs, VNet Peering, Hub-and-Spoke Architecture, App Gateway, Azure Firewall, Bastion |
| 🛡️ **DevSecOps & Code Quality** | **Checkov**, **Trivy**, **tfsec**, **TFLint**, **Gitleaks**, **SonarQube**, Shift-Left IaC Scanning |
| 🔐 **Identity, Governance & Compliance** | Microsoft Entra ID (Azure AD), Azure RBAC, Azure Policy, Management Groups, Key Vault |
| 📈 **Observability & Reliability** | **Prometheus**, **Grafana**, **Azure Monitor**, Log Analytics Workspaces, Application Insights |
| 💻 **Scripting & OS** | **Linux (RHEL/Ubuntu)**, **Bash**, **PowerShell**, **Azure CLI**, Python Automation |

---

## 🚀 Featured Repositories

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🔷 <a href="https://github.com/singhamitbgp-dotcom/tf-bunty-monolithic-lz">tf-bunty-monolithic-lz</a></h3>
      <p><b>Modular Azure Landing Zone with Terraform &amp; GitHub Actions</b></p>
      <p>Parent-child modular Terraform architecture (<code>azurerm</code> v5.0.0) provisioning Azure Resource Groups, VNets, Subnets, NSGs, Public IPs, NICs, and Virtual Machines with explicit module ordering and automated GitHub Actions <code>terraform-plan</code> CI/CD workflow.</p>
      <p>
        <img src="https://img.shields.io/badge/Terraform-HCL-844FBA?style=flat-square&logo=terraform" />
        <img src="https://img.shields.io/badge/Azure-Landing_Zone-0078D4?style=flat-square&logo=microsoftazure" />
        <img src="https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🧪 <a href="https://github.com/singhamitbgp-dotcom/codespace-lab">codespace-lab</a></h3>
      <p><b>Cloud Development &amp; GitHub Codespaces Sandbox</b></p>
      <p>Dedicated cloud workspace and lab repository for experimenting with GitHub Codespaces, DevOps tooling, scripting, and rapid infrastructure prototyping.</p>
      <p>
        <img src="https://img.shields.io/badge/Environment-Codespaces-181717?style=flat-square&logo=github&logoColor=white" />
        <img src="https://img.shields.io/badge/Focus-DevOps_Lab-0078D4?style=flat-square" />
        <img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" />
      </p>
    </td>
  </tr>
</table>

---

## 📊 Live GitHub Activity & Insights

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=singhamitbgp-dotcom&show_icons=true&theme=tokyonight&hide_border=false&count_private=true&title_color=00F2FE&icon_color=00FF87&text_color=FFFFFF&bg_color=0D1117" width="48%" alt="Amit's GitHub Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=singhamitbgp-dotcom&layout=compact&theme=tokyonight&hide_border=false&title_color=00F2FE&text_color=FFFFFF&bg_color=0D1117" width="48%" alt="Amit's Top Languages" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=singhamitbgp-dotcom&theme=tokyonight&hide_border=false&background=0D1117&ring=00F2FE&fire=00FF87&currStreakLabel=00F2FE" width="97%" alt="GitHub Streak" />

</div>

---

## 💼 Let's Connect & Collaborate

Whether you are looking to build or optimize Cloud & DevOps infrastructure:

* 💼 **LinkedIn:** [linkedin.com/in/amit-anand-294a3594](https://www.linkedin.com/in/amit-anand-294a3594)
* 📧 **Email:** [singhamitbgp@gmail.com](mailto:singhamitbgp@gmail.com)
* 🐙 **GitHub:** [github.com/singhamitbgp-dotcom](https://github.com/singhamitbgp-dotcom)
* 📍 **Location:** India

<div align="center">

<br/>

<!-- ANIMATED FOOTER WAVE -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F2FE,65:0078D4,100:020D1A&height=120&section=footer" width="100%" />

</div>
