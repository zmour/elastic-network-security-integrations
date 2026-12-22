# Elastic integrations : Network security

3 intégrations Elastic Agent / Fleet pour les pare-feu, proxys, NDR, VPN et la micro-segmentation, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh fortinet_fortianalyzer twingate
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `fortinet_fortianalyzer` | Fortinet FortiAnalyzer | Receive logs forwarded by FortiAnalyzer (FortiGate, FortiMail, FortiWeb, FortiProxy) over syslog with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23183](https://github.com/elastic/integrations/pull/23183) |
| `twingate` | Twingate | Collect Twingate network access events, audit logs and DNS filtering logs synced to Amazon S3 with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23193](https://github.com/elastic/integrations/pull/23193) |
| `authentic8_silo` | Authentic8 Silo | Collect Authentic8 Silo logs (sign-ins, browsing, downloads, uploads, admin audit) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23179](https://github.com/elastic/integrations/pull/23179) |
| `illumio_core` | Illumio Core | Receive Illumio Core (PCE) audit events in JSON over syslog with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23348](https://github.com/elastic/integrations/pull/23348) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `iboss` | iboss Zero Trust SASE | APPROVE | Sentinel ; Datadog ; Google SecOps ; add-on Splunk |
| `openvpn` | OpenVPN Access Server | APPROVE | Sentinel ; Datadog (openvpn) |
| `cisco_wsa` | Cisco Secure Web Appliance (WSA) | APPROVE | Sentinel (CiscoWSA) ; Google SecOps |
| `arista_ndr` | Arista NDR (ex-Awake) | APPROVE | Sentinel (AristaAwakeSecurity) |
| `perimeter81` | Check Point Harmony SASE (Perimeter 81) | APPROVE (réserve) | Sentinel (Perimeter 81) |
| `radiflow` | Radiflow iSID | APPROVE (réserve) | Sentinel (Radiflow) |
| `cynerio` | Cynerio | APPROVE (réserve) | Sentinel (Cynerio) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `human_security` | HUMAN Security (ex-PerimeterX) | APPROVE | Datadog perimeterx ; Google SecOps ; export documenté vers Splunk/Sumo, pas Elastic |
| `noname_security` | Noname API Security | APPROVE | Sentinel : NonameSecurity ; Google SecOps |
| `api42crunch` | 42Crunch API Protection | APPROVE | Sentinel : 42Crunch API Protection |
| `salt_security` | Salt Security | APPROVE | Google SecOps SALT_SECURITY |
| `trellix_ips` | McAfee NSP / Trellix IPS | APPROVE | Sentinel : McAfee Network Security Platform ; Google SecOps MCAFEE_NSP |
| `cilium_hubble` | Cilium Hubble | HOLD | Preuve de demande à trouver ; recouvrement possible avec cilium/tetragon |
| `bitglass` | Bitglass (Forcepoint) | HOLD | Sentinel : Bitglass ; produit intégré à Forcepoint ONE, à confirmer |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-devsecops-integrations](https://github.com/zmour/elastic-devsecops-integrations) : le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
