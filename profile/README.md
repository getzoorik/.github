<p align="center">
  <a href="https://zoorik.com"><img alt="Zoorik. Unified Kubernetes Infrastructure Optimization." src="brand/zoorik-banner-2560x640.jpg" width="100%"></a>
</p>

<p align="center">
  Zoorik continuously secures and optimizes Kubernetes infrastructure on AKS and EKS,<br>reducing costs and security risks autonomously without downtime.
  <br><br>
  <a href="https://zoorik.com"><b>Website</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://zoorik.com/assessment"><b>Free assessment</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://zoorik.com/docs"><b>Docs</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://cal.com/zoorik/talk"><b>Book a demo</b></a>
</p>

<br>

| Cloud cost | Security |
|---|---|
| **Monitoring**<br><sub>Shows what each cluster and machine costs, and what nobody uses.</sub> | **Vulnerability patching**<br><sub>Finds every known vulnerability and patches live apps, no rebuild.</sub> |
| **Workload optimization**<br><sub>Gives every app the CPU and memory it really needs, while it runs.</sub> | **Security hardening**<br><sub>Checks AKS and EKS against the CIS benchmarks, and fixes risks in one click.</sub> |
| **Node optimization**<br><sub>Rebalances to fewer and cheaper machines, and removes every spare node.</sub> | **Threat protection**<br><sub>Blocks attacks before they run, and keeps your apps up under attack.</sub> |

### See your own saving

One command in your terminal, one PDF report with your estimated saving at list prices. It reads only, uploads nothing, and you decide who gets the report.

```bash
npx zoorik assess
```

<sub>Read the code first in <a href="https://github.com/getzoorik/assessment">getzoorik/assessment</a>, or follow the steps at <a href="https://zoorik.com/assessment">zoorik.com/assessment</a>.</sub>

<details>
<summary><b>Connect a cluster with <code>zoorikctl</code></b></summary>
<br>

| Platform | Install |
|---|---|
| macOS | `brew tap getzoorik/tap && brew trust getzoorik/tap && brew install zoorikctl` |
| Windows | `irm https://get.zoorik.com/windows.ps1 \| iex` |
| Linux | `curl -fsSL https://get.zoorik.com/linux \| sh` |

Then run the `zoorikctl cluster connect` command from "Connect cluster" in the Zoorik console. Its connect token works once and expires after 60 minutes.

</details>

<details>
<summary><b>Public repositories</b></summary>
<br>

| Repository | What it is |
|---|---|
| [assessment](https://github.com/getzoorik/assessment) | The free assessment scripts |
| [zoorikctl](https://github.com/getzoorik/zoorikctl) | The command that connects a Kubernetes cluster to Zoorik: releases and installers |
| [homebrew-tap](https://github.com/getzoorik/homebrew-tap) | Homebrew tap for zoorikctl |
| [scoop-bucket](https://github.com/getzoorik/scoop-bucket) | Scoop bucket for zoorikctl |
| [terraform-azurerm-zoorik-coral](https://github.com/getzoorik/terraform-azurerm-zoorik-coral) | Terraform module: the Azure permissions the Zoorik agent needs on an AKS cluster |
| [terraform-aws-zoorik-coral](https://github.com/getzoorik/terraform-aws-zoorik-coral) | Terraform module: the AWS permissions the Zoorik agent needs on an EKS cluster |
| [kubernetes-scenarios](https://github.com/getzoorik/kubernetes-scenarios) | Ready-made Kubernetes situations for testing cost optimizers on kind |
| [website](https://github.com/getzoorik/website) | The source of zoorik.com |

</details>

<br>

<p align="center">
  <a href="https://zoorik.com">zoorik.com</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:founders@zoorik.com">founders@zoorik.com</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://www.linkedin.com/company/zoorik">LinkedIn</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://www.youtube.com/@getzoorik">YouTube</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://x.com/getzoorik">X</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://www.reddit.com/r/zoorik">Reddit</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://medium.com/zoorik">Medium</a>
  <br>
  <sub>Zoorik Private Limited · Bengaluru, India · <a href="https://zoorik.com/privacy">Privacy policy</a></sub>
</p>
