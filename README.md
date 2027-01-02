# terraform-aws-dss

Runs [Dataiku DSS](https://www.dataiku.com/) on an EC2 instance.

> This is an independent community project. It is not affiliated with,
> endorsed by or supported by Dataiku. Dataiku and Dataiku DSS are
> trademarks of Dataiku. DSS is Dataiku's software under Dataiku's licence:
> this module downloads it from Dataiku and contains none of it.

The module creates a security group and an instance, then installs DSS through
user-data: download, install, apply a licence, register the boot service, and
optionally mint the API key needed to configure the instance afterwards.

| Requirement | Version |
| --- | --- |
| Terraform | >= 1.5 |
| `hashicorp/aws` | ~> 6.0 |

## Usage

```hcl
provider "aws" {
  region = "eu-west-1"
}

module "dss" {
  source  = "amrutp24/dss/aws"
  version = "~> 0.3"

  allowed_cidr_blocks = ["203.0.113.0/24"] # replace: your office or VPN range

  # A shell on the instance, and the only way to read the admin API key.
  enable_ssm = true

  # The instance reads its licence from here at boot. See docs/licensing.md.
  license_ssm_parameter = "/dss/license"
}

output "dss_url" {
  value = module.dss.dss_url
}
```

`203.0.113.0/24` above is RFC 5737 documentation space and matches nothing real.
Put your own range there.

With no `vpc_id` the instance lands in the account's default VPC and takes the
first subnet it finds, which is fine for a trial and not for production. Set
`vpc_id` and `subnet_id` to place it deliberately.

## While it installs

`terraform apply` returns in about a minute. DSS does not answer for several
more: the installer pulls down roughly two gigabytes and then builds a Python
environment. Until that finishes the port refuses connections outright, so a
browser shows a connection error rather than a DSS page.

To watch it, read the user-data log on the instance:

```bash
ssh ubuntu@$(terraform output -raw public_ip) 'sudo tail -f /var/log/cloud-init-output.log'
```

Every line the bootstrap writes is prefixed `[dss-bootstrap]`, and the last one
is `done`. Without SSH the same output is in the console log, under
Actions -> Monitor and troubleshoot -> Get system log.

To block until it is up:

```bash
until curl -sf "$(terraform output -raw dss_url)" >/dev/null; do sleep 15; done
```

If it never comes up, that log names the step that failed. DSS keeps its own
logs under `run/` inside the data directory once the installer has got that far.

## Configuring DSS is a second apply

This module gets you a running instance. Everything inside it (projects, groups,
connections, code environments) belongs to the
[`dataiku` provider](https://registry.terraform.io/providers/amrutp24/dataiku/latest),
and that has to live in a **separate root configuration**.

Terraform builds provider configuration during planning, before any resource
exists. One configuration that created this instance and also pointed the
`dataiku` provider at it would need the address, and an API key from a machine
that has not booted yet, just to produce a plan. It deadlocks, and no
arrangement of modules gets around it.

So apply this, wait for DSS to answer, then apply a second configuration that
reads these outputs:

```hcl
provider "dataiku" {
  host = data.terraform_remote_state.instance.outputs.dss_url
  # api_key from DATAIKU_API_KEY
}
```

The split earns its keep anyway. You can rebuild the instance without touching
its configuration, and change configuration without risking the instance.

## Getting the API key out

The `dataiku` provider needs an API key, and a brand-new DSS has no way to
produce one without a browser. With `create_api_key` left on, the bootstrap runs
`dsscli api-key-create` and writes the result to `api_key_path`, mode 0600.

It writes an array of one object, not a bare object, so anything reading it
has to index in: `[{"id": ..., "key": ..., "label": "terraform"}]`.

Moving it off the instance is the part this module deliberately leaves to you.
Secrets Manager is the cleanest option: extend the instance's role, push the key
there from user-data, and read it back with `aws_secretsmanager_secret_version`,
so nothing sensitive passes through Terraform state. Fetching the file over SSH
with an `external` data source works too.

Or skip it. Set `create_api_key = false` and create a global API key under
Administration -> Security once DSS is up.

With `enable_ssm = true` there is also `scripts/fetch-key.sh`, which does the
two SSM calls and checks that the key authenticates. It is a convenience, not
a substitute for the above: the key still lands on your machine rather than in
a secret store.

## Outputs

| Output | Use |
| --- | --- |
| `dss_url` | The `dataiku` provider's `host`. |
| `public_ip`, `private_ip` | Instance addresses. |
| `instance_id` | SSM sessions, snapshots, anything referencing the instance. |
| `data_dir` | Path holding every project. This is what to back up. |
| `session_command` | Ready-made `aws ssm start-session` line. Null unless `enable_ssm`. |
| `api_key_path` | Where on the instance the bootstrap wrote the admin API key. |
| `instance_profile_name` | The profile attached to the instance, if one was created. |
| `instance_role_name` | The role behind that profile, for attaching policies of your own. Null when there is none. |

## EKS clusters from DSS

DSS can create an EKS cluster, or attach to one, through
[Dataiku's EKS plugin](https://doc.dataiku.com/dss/latest/containers/eks/managed.html).
The plugin runs eksctl on the instance, so the instance needs some tools and
some rights. Both are off by default.

```hcl
module "dss" {
  source  = "amrutp24/dss/aws"
  version = "~> 0.3"

  name                = "dss"
  region              = "us-east-1"
  allowed_cidr_blocks = ["203.0.113.4/32"]

  eks_manage_clusters = true
}
```

| Variable | What it does |
| --- | --- |
| `eks_tools` | Installs kubectl, the AWS CLI and aws-iam-authenticator at boot. Creates no IAM. |
| `eks_manage_clusters` | The same tools, plus the policies eksctl documents as [its minimum](https://docs.aws.amazon.com/eks/latest/eksctl/minimum-iam-policies.html) on the instance's role, so DSS can create and delete clusters with no access key anywhere. |

`eks_manage_clusters` is wide, and it is meant to be a decision. It attaches
`AmazonEC2FullAccess` and `AWSCloudFormationFullAccess`, every EKS action, and
IAM actions on roles, profiles and policies named `eksctl-*`. eksctl builds a
VPC, subnets, a NAT gateway and node groups for each cluster, and nothing
narrower creates all of them. Anyone who can run code as the DSS user can use
the role.

`eks_tools` on its own is for the cases that need less: a plugin given
credentials in its own settings, or DSS attaching to a cluster somebody else
runs. For the second, attach what that needs to `instance_role_name`.

Then the cluster itself is a resource of the `dataiku` provider, in the second
apply:

```hcl
resource "dataiku_plugin" "eks" {
  plugin_id          = "eks-clusters"
  python_interpreter = "PYTHON312"
}

resource "dataiku_cluster" "eks" {
  name = "analytics"
  type = "pycluster_${dataiku_plugin.eks.plugin_id}_create-eks-cluster"

  config_json = jsonencode({
    connectionInfo = {
      mode                = "INLINE"
      inlinedConfig       = { region = "us-east-1" }
      inlinedPluginConfig = {}
    }

    # Has to be sent even when it is empty.
    networkingSettings = {
      mode                = "INLINE"
      inlinedConfig       = {}
      inlinedPluginConfig = {}
    }

    # The plugin's own default is three m7i.4xlarge with 200 GB each.
    nodePool = {
      mode = "INLINE"
      inlinedConfig = {
        machineType         = "t3.medium"
        numNodes            = 1
        numNodesAutoscaling = false
        diskSizeGb          = 30
      }
      inlinedPluginConfig = {}
    }

    installMetricsServer = true
  })

  started = true
}
```

Checked on 2027-01-01 with DSS 15.2.0 and version 1.6.0 of the plugin: on an
instance this module had just created with `eks_manage_clusters`, and
nothing installed or granted by hand, DSS created a cluster with that
configuration, kept it running through a change, and deleted it. It took 24
minutes and left nothing in the account. Attaching to a cluster that exists
has not been run.

Three things to know:

- The cluster is not in this module's state. Destroying the instance does not
  remove a cluster DSS created. Destroy the `dataiku_cluster` first.
- That destroy returns about two minutes before AWS has finished deleting the
  cluster, and the deletion runs with the instance's role. Wait for the
  `eksctl-<name>-cluster` CloudFormation stack to go before destroying the
  instance.
- The tools are installed at first boot and only then. Turning either
  variable on for an instance that already exists changes its user data, which
  Terraform does by stopping and starting the instance, and still installs
  nothing. Set them when the instance is created, or replace it.

## Limits

The data directory sits on the root volume, which keeps the module small and
means replacing the instance loses every project. Attach an EBS volume and mount
it at `data_dir` if you want it to survive a rebuild.

There is no load balancer, TLS or DNS. DSS answers directly on its port over
plain HTTP, so put it behind an ALB with an ACM certificate before anyone types
a password into it.

Nothing replaces a broken node either: no autoscaling group, no health check.
DSS is stateful and does not cluster this way, so recovery means restoring the
data directory from a backup you took yourself.

Code environments need `python_interpreter` set. The image is Ubuntu 24.04,
which ships Python 3.12 only, while DSS 15 defaults new Python environments to
`python3.9`. Left unset the build fails with `python3.9: command not found`,
and DSS reports the environment as created anyway. Pass `PYTHON312` to
`dataiku_code_env`.

It also costs money. DSS drops into a low-memory mode below roughly 16 GB and
says so in its logs, so the default is `m5.xlarge`, which bills for as long as
it exists. Destroy it when you are done.

## Licensing

Dataiku's documentation says DSS
[requires a licence](https://doc.dataiku.com/dss/latest/operations/license.html),
and the Free Edition one costs nothing. A fresh instance asks whoever opens
it first to register. Until somebody does, it licenses only the `NONE` user
profile, which is not enough for the `dataiku` provider to create a usable
user, so register before using the instance for anything.

`license_ssm_parameter` makes that a one-time job: register once, keep the
licence in Parameter Store, and every instance after that reads it at boot.
`license_json` works too and is simpler, but it ends up in Terraform state
and instance metadata. [docs/licensing.md](docs/licensing.md) has both.

None of them removes the DSS login page. DSS always asks for credentials,
`admin` / `admin` on a fresh install.

Whether the API answers at all is separate, and worth checking once the
instance is registered. A registered Free Edition of DSS 14.7.0, in Docker,
answered it. An older `dataiku/dss` container refused with `DSS API is not
available with your Free Edition license`.

```bash
curl -su "$DATAIKU_API_KEY:" -o /dev/null -w '%{http_code}' \
  "$(terraform output -raw dss_url)/public/api/admin/general-settings/"; echo
```

`200` means the provider will work. `401` is a bad key. A licence error names
itself in the body, and then you need a licence with API access.

## Security defaults

`allowed_cidr_blocks` has **no default and refuses `0.0.0.0/0`**. DSS holds your
data, and its login page should not become reachable from the whole internet
because a variable had a convenient default. Edit the validation if you
genuinely mean it.

SSH is closed unless you set `ssh_cidr_blocks`. IMDSv2 is required, and the root
volume is encrypted.

## License

Mozilla Public License 2.0.
