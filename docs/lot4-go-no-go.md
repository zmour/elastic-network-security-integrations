# Lot 4 : décision Go / No-Go (network-security)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 5 retenu(s) (APPROVE), 2 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `human_security` | HUMAN Security (ex-PerimeterX) | APPROVE | Datadog perimeterx ; Google SecOps ; export documenté vers Splunk/Sumo, pas Elastic | aws-s3 (Data Export) + http_endpoint | [lien](https://docs.cloud.google.com/chronicle/docs/ingestion/default-parsers/perimeterx-bot-protection) |
| `noname_security` | Noname API Security | APPROVE | Sentinel : NonameSecurity ; Google SecOps | webhook / syslog : incidents API | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/NonameSecurity) |
| `api42crunch` | 42Crunch API Protection | APPROVE | Sentinel : 42Crunch API Protection | filestream / http : logs API firewall | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/42Crunch%20API%20Protection) |
| `salt_security` | Salt Security | APPROVE | Google SecOps SALT_SECURITY | webhook / CEL : alertes API | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `trellix_ips` | McAfee NSP / Trellix IPS | APPROVE | Sentinel : McAfee Network Security Platform ; Google SecOps MCAFEE_NSP | syslog : alertes IPS | [lien](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/McAfee%20Network%20Security%20Platform) |
| `cilium_hubble` | Cilium Hubble | HOLD | Preuve de demande à trouver ; recouvrement possible avec cilium/tetragon | export flows JSON | — |
| `bitglass` | Bitglass (Forcepoint) | HOLD | Sentinel : Bitglass ; produit intégré à Forcepoint ONE, à confirmer | CEL | — |
