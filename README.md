# VCF JSON Spec Creators

> **Disclaimer:** These scripts are provided as-is. Use at your own risk. Always validate the generated JSON payload via the SDDC Manager API's validation endpoints before submitting to production.
>
> **Testing status (VCF 9.1):**
> - `New-VCFWorkloadDomain.ps1` and `New-VCFClusterSpec.ps1` — payloads POSTed to the `/validations` endpoints of a live VCF 9.1 SDDC Manager; both clear schema validation.
> - `New-VCFvSANStretchSpec.ps1` — **field-proven on both variants**; the stretch completed in each case. Management domain (`networkProfiles[].isDefault` = `true`) and workload domain (`isDefault` = `false`, confirmed 2026-07-20 on a live VCF 9.1 customer environment). That flag is the only payload difference between the two.
> - `New-VCFNetworkPool.ps1` — used against a live SDDC Manager.
>
> Note that `clusterStretchSpec` is a different model from `DomainCreationSpec` and is legitimately shaped differently: its `nsxClusterSpec` takes `{ipAddressPoolsSpec, uplinkProfiles}` **directly** (no `nsxTClusterSpec` wrapper), and it uses lowercase `hostname`. Do not "fix" it to match the domain spec.

Interactive PowerShell scripts that build, validate, and export **VMware Cloud Foundation** JSON payloads via the SDDC Manager API — no manual JSON editing required.

> ### Scope: vSAN only
>
> These scripts build **vSAN clusters only**. `datastoreSpec` is always `vsanDatastoreSpec`; the ESA/OSA prompt is a choice *within* vSAN (it sets `esaConfig.enabled`), not a choice of principal storage.
>
> The SDDC Manager UI also offers **NFS**, **VMFS on FC** and **vVol** on its Storage page. None of those have a code path here — they are not partially supported or untested, they are absent. NFS and VMFS on FC are planned ([#18](https://github.com/pauldiee/VCFJsonSpecCreators/issues/18)); vVol is deliberately out of scope, as Broadcom is deprecating it.

## Step-by-step guide

The VCF 9 deployment guide on vcf-planning.hollebollevsan.nl shows when a JSON spec beats the wizard, and which IDs to look up first:

- [Workload Domain Creation, building the JSON by hand](https://vcf-planning.hollebollevsan.nl/docs/23-workload-domain-creation/#building-the-json-by-hand): the host IDs, the cluster image ID and the license key the spec needs.
- [Stretch Execution, building the JSON by hand](https://vcf-planning.hollebollevsan.nl/docs/22-stretch-execution/#building-the-json-by-hand): the lookups for a stretch spec.

## Workflow

These scripts are the second step in a two-repo VCF deployment workflow:

| Step | Repo | What it does |
|---|---|---|
| 1 | [VCFHostPreparation](https://github.com/pauldiee/VCFHostPreparation) | Prepares and commissions ESXi hosts into SDDC Manager |
| 2 | **VCFJsonSpecCreators** *(this repo)* | Builds JSON payloads to create network pools, workload domains, and clusters using those hosts |

Run `HostPrep.ps1` and `Commission-VCFHosts.ps1` from **VCFHostPreparation** first. The host UUIDs returned by SDDC Manager after commissioning are what you supply to the scripts in this repo.

| Script | Version | Purpose |
|---|---|---|
| `New-VCFWorkloadDomain.ps1` | 2.1.0 | Create a new workload domain |
| `New-VCFClusterSpec.ps1` | 2.1.0 | Add a cluster to an existing workload domain |
| `New-VCFvSANStretchSpec.ps1` | 2.4.1 | Stretch an existing vSAN cluster across two availability zones |
| `New-VCFNetworkPool.ps1` | 3.0.0 | Create a network pool in SDDC Manager |

---

## New-VCFWorkloadDomain.ps1

### What it does

1. **SDDC Manager connection** — authenticates and retrieves a Bearer token
2. **Host selection** — queries unassigned commissioned hosts; accepts comma-separated or range input (e.g. `1-3`)
3. **vSAN storage type** — prompts for ESA or OSA. This is a design choice (the "Enable vSAN ESA" checkbox in the UI), not a host property — `/v1/hosts?status=UNASSIGNED_USEABLE` does not return `storageType`
4. **Domain and vCenter configuration** — domain name, vCenter FQDN/name/datacenter/cluster, IP, gateway, subnet mask, appliance size, root and admin passwords
5. **VDS and network configuration** — VDS name and MTU, uplink names, vMotion/vSAN/NSX TEP VLAN IDs, optional static TEP IP pool or DHCP
6. **NSX configuration** — deploy a new NSX Manager (1 or 3 nodes) or join an existing instance
7. **Network pool selection** — picks from pools registered in SDDC Manager
8. **Build, validate, and save** — assembles the JSON payload, validates via `POST /v1/domains/validations`, saves to disk

### Usage

```powershell
# Interactive -- prompts for everything
.\New-VCFWorkloadDomain.ps1

# Offline testing with built-in stub data
.\New-VCFWorkloadDomain.ps1 -MockMode
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-MockMode` | `switch` | — | Skip all SDDC Manager calls; use built-in stub data |

### Pre-filled variables

Open the script and populate the variables block at the top to skip repetitive prompts:

```powershell
$SDDCManagerFQDN   = 'sddc-manager.vcf.lab'
$DomainName        = 'wld-01'
$vCenterFQDN       = 'vcenter-wld01.vcf.lab'
$vCenterIP         = '192.168.10.10'
$vCenterGateway    = '192.168.10.1'
$vCenterSubnetMask = '255.255.255.0'
$VMotionVlanId     = '100'
$VSanVlanId        = '101'
$NSXTepVlanId      = '102'
# ...etc
```

### Output

```
POST https://<sddc-manager>/v1/domains
```

JSON saved as `<domainName>-workload-domain-<timestamp>.json`.

---

## New-VCFClusterSpec.ps1

### What it does

1. **SDDC Manager connection** — authenticates and retrieves a Bearer token
2. **Target workload domain** — lists existing domains; select the one to add a cluster to
3. **Host selection** — queries unassigned commissioned hosts; accepts comma-separated or range input
4. **vSAN storage type** — prompts for ESA or OSA. This is a design choice (the "Enable vSAN ESA" checkbox in the UI), not a host property — `/v1/hosts?status=UNASSIGNED_USEABLE` does not return `storageType`
5. **Cluster and vSAN configuration** — cluster name, vSAN datastore name, failures to tolerate (FTT 1 or 2)
6. **VDS and network configuration** — VDS name and MTU, uplink names, vMotion/vSAN/NSX TEP VLAN IDs, optional static TEP IP pool or DHCP, network pool selection
7. **Build, validate, and save** — assembles the JSON payload, validates via `POST /v1/clusters/validations`, saves to disk

### Usage

```powershell
# Interactive -- prompts for everything
.\New-VCFClusterSpec.ps1

# Offline testing with built-in stub data
.\New-VCFClusterSpec.ps1 -MockMode
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-MockMode` | `switch` | — | Skip all SDDC Manager calls; use built-in stub data |

### Output

```
POST https://<sddc-manager>/v1/clusters
```

JSON saved as `<clusterName>-cluster-<timestamp>.json`.

---

## New-VCFvSANStretchSpec.ps1

### What it does

1. **SDDC Manager connection** — authenticates and retrieves a Bearer token
2. **Target cluster** — lists existing clusters; select the one to stretch
3. **Witness host configuration** — FQDN, vSAN IP address, and vSAN network CIDR for the witness appliance
4. **Availability zone 2 host selection** — queries unassigned commissioned hosts for AZ2
5. **Network configuration** — VDS name, uplink names, AZ2 NSX host TEP pool (CIDR, gateway, range, transport VLAN), and multi-AZ flags
6. **Build and save** — assembles the `clusterStretchSpec` JSON payload and writes it to disk **before** validation, so a failed or interrupted validation costs a retry rather than the whole run
7. **Validate (optional)** — `POST /v1/clusters/{id}/validations`. This call is **synchronous**: the response *is* the finished validation result (`executionStatus`, `resultStatus`, `validationChecks`). Do not poll `GET .../validations/{validationId}` for it — the validation completes before it is ever a queryable task, so that GET returns `TASK_NOT_FOUND`
8. **Execute (optional)** — prompts for a stretch spec JSON file (defaults to the one just saved) and submits `PATCH /v1/clusters/{id}` after you confirm by typing the cluster name; reports the SDDC Manager task ID to monitor

### Witness traffic (WTS)

The witness traffic prompt sets `witnessTrafficSharedWithVsanTraffic`, which is the **inverse** of Witness Traffic Separation:

| Answer | Flag | Meaning |
|---|---|---|
| `n` | `false` | **WTS.** Witness traffic is separated from vSAN data traffic — typically over the management VMkernel with a static route to the witness, so the vSAN network never has to be routed to the third site. The common VCF design. |
| `y` | `true` | Witness traffic rides the vSAN network, which then has to be routed to the witness. No WTS. |

This flag is **descriptive, not prescriptive** — it tells SDDC Manager how the hosts are already configured. The spec does not create the VMkernel tagging or the static routes. Validation will not catch a mismatch, because nothing in the payload is malformed; you find out when the witness is unreachable after the stretch.

### Usage

```powershell
# Interactive -- prompts for everything
.\New-VCFvSANStretchSpec.ps1

# Offline testing with built-in stub data
.\New-VCFvSANStretchSpec.ps1 -MockMode
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-MockMode` | `switch` | — | Skip all SDDC Manager calls; use built-in stub data |

### Output

```
PATCH https://<sddc-manager>/v1/clusters/{clusterId}
```

JSON saved as `<clusterName>-vsan-stretch-<timestamp>.json`.

---

## New-VCFNetworkPool.ps1

### What it does

1. **Input collection** — cluster name, SDDC Manager FQDN, credentials, MTU, VLAN IDs, and subnets
2. **Input validation** — validates every field before proceeding, re-prompts on errors
3. **Duplicate check** — verifies no pool with the same name already exists in SDDC Manager
4. **JSON build and preview** — assembles the payload for vSAN and vMotion networks, saves to `NetworkPools\`, and shows a preview before submitting
5. **Submit** — POSTs to `/v1/network-pools` and reports the resulting pool ID

Pool names follow the format `NP-<cluster-name>` — for example, `cluster-mgmt-01a` becomes `NP-cluster-mgmt-01a`.

### Usage

```powershell
# Interactive -- prompts for everything
.\New-VCFNetworkPool.ps1

# Offline testing with built-in stub data
.\New-VCFNetworkPool.ps1 -MockMode

# Lab -- skip certificate validation
.\New-VCFNetworkPool.ps1 -SkipCertCheck

# Save credentials for reuse
.\New-VCFNetworkPool.ps1 -SkipCertCheck -SaveCredentials

# Subsequent runs with saved credentials
.\New-VCFNetworkPool.ps1 -SkipCertCheck -CredentialFile '.\SavedCredentials\vcf-creds.xml'
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `-MockMode` | Switch | Skip all SDDC Manager calls; use built-in stub data. |
| `-SkipCertCheck` | Switch | Disables SSL/TLS certificate validation. For lab use only. |
| `-SaveCredentials` | Switch | Encrypts and saves credentials to disk after the `Get-Credential` prompt. |
| `-CredentialFile` | String | Path to a saved credential file. Skips the interactive credential prompt. |

`-SaveCredentials` and `-CredentialFile` are mutually exclusive.

### Output

```
POST https://<sddc-manager>/v1/network-pools
```

JSON saved as `.\NetworkPools\NP-<cluster-name>.json`.

### Compatibility

- VCF 5.0, 5.1, 5.2, and VCF 9.0
- Windows PowerShell 5.1 and PowerShell 7.x

> **VCF 9 note:** The SDDC Manager UI no longer exposes network pool management (moved to vCenter → Global Inventory List → Hosts → Network Pools), but the `/v1/network-pools` API endpoint remains fully supported.

---

## Common

All scripts share the same patterns:

- **Pre-fillable variables** — populate the block at the top of each script to skip prompts
- **Mock mode** — run with `-MockMode` or set `$MockModeVar = $true` for fully offline testing
- **Input validation** — FQDNs, IP addresses, VLAN IDs, CIDRs, and passwords validated before the JSON is built
- **UTF-8 BOM output** — JSON files saved with UTF-8 BOM for compatibility with all tools
- **deployWithoutLicenseKeys** — workload domain, cluster, and vSAN stretch payloads include `deployWithoutLicenseKeys: true` (VCF 9 consumption-based licensing)

### Requirements

| Requirement | Notes |
|---|---|
| PowerShell 5.1 or 7+ | Included with Windows 10 / Server 2016 and later |
| SDDC Manager access | Not required in mock mode |

---

## Examples

The [`Examples/`](Examples/) folder contains reference JSON payloads for each script — useful for understanding the expected structure before running a script, or for constructing payloads manually.

| File | Description |
|---|---|
| [`network-pool.json`](Examples/network-pool.json) | Network pool with vSAN and vMotion networks |
| [`workload-domain-new-nsx.json`](Examples/workload-domain-new-nsx.json) | Workload domain with a new 3-node NSX Manager |
| [`workload-domain-existing-nsx.json`](Examples/workload-domain-existing-nsx.json) | Workload domain joining an existing NSX Manager |
| [`cluster-spec.json`](Examples/cluster-spec.json) | New cluster added to an existing workload domain |
| [`vsan-stretch.json`](Examples/vsan-stretch.json) | vSAN cluster stretched across two availability zones |

See [`Examples/README.md`](Examples/README.md) for field-by-field notes on each file.

---

## Author

Paul van Dieen — [hollebollevsan.nl](https://www.hollebollevsan.nl)

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Paul van Dieen.
