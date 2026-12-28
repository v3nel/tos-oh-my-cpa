# Privacy policy — Oh-My-CPA for TerraMaster TOS 7

Last updated: 2026-12-28. This policy covers the TOS 7 package of Oh-My-CPA published by Venel (https://github.com/v3nel/tos-oh-my-cpa). The package runs the upstream application (https://github.com/WizisCool/oh-my-cpa) on your own NAS.

## 1. Who is responsible (Data Controller)

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics, and no crash reports are added by the package.

## 2. What is stored, and where (Data Flow)

All data stays on your NAS, under the application data folder (`/Volume1/DockerAppData/oh-my-cpa`):

- CLIProxyAPI usage records, request metadata (model, tokens, latency, estimated cost), provider settings, and locally generated encryption/management keys stored in /Volume1/DockerAppData/oh-my-cpa/data.
- DockerAppData/oh-my-cpa/data (mounted at /data): SQLite usage database, configuration and generated secrets (.secrets/)

## 3. Retention period

Request records default to 90 days retention (configurable via OMCPA_USAGE_RETENTION_DAYS); aggregated usage facts remain in /Volume1/DockerAppData/oh-my-cpa/data until you delete them or uninstall and remove the data folder. Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is permanently removed.

## 4. Your rights & self-service procedure (Access, Rectification, Export, Deletion)

Because all data is stored locally on your own NAS, you can exercise every data subject right directly without contacting a third party (GDPR Articles 15–21 where applicable):

- **Access**: Open the application web UI or browse `/Volume1/DockerAppData/oh-my-cpa` via the TOS File Manager to inspect all stored files and records.
- **Rectification (Correction)**: Edit or update records directly inside the application UI, or edit configuration files under `/Volume1/DockerAppData/oh-my-cpa`.
- **Portability (Export)**: Export data from the application UI (where supported) or copy the `/Volume1/DockerAppData/oh-my-cpa` folder via the TOS File Manager or NAS backup tools.
- **Erasure (Deletion)**: Delete individual items inside the application UI, or erase all application data via App Center → Oh-My-CPA → Uninstall → "Delete application data" (or delete `/Volume1/DockerAppData/oh-my-cpa` in File Manager).

If other users access your NAS instance, you (the NAS administrator) are responsible for responding to their rights requests.

## 5. Security measures

- The containers run as a non-root user (UID:GID 10001:10001), with all Linux capabilities dropped and no-new-privileges set.
- No privileged mode, no host network, no Docker socket and no reserved TOS system port are used.
- The image is pulled from Docker Hub and pinned by digest (wiziscool/oh-my-cpa:0.5.6).
- Runs as non-root UID 10001:10001 with cap_drop: [ALL], no-new-privileges:true, init: true, and without the root Docker-socket updater sidecar.
- Master and management keys are generated on first boot with umask 077, chmod 700 on .secrets and chmod 600 on key files, and are never logged to stdout/stderr.
- Container hardening: runs as non-root UID:GID, `cap_drop: [ALL]`, `no-new-privileges:true`, `init: true`, no `--privileged`, no `network_mode: host`, and restrictive file permissions (`0700`/`0600`) on generated secrets/config.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Third-party APIs & data sharing

The TOS 7 package itself shares no data with any third party. Outbound network connections and third-party APIs used by the application:

- Connects to the CLIProxyAPI instance you configure via OMCPA_CPA_BASE_URL (defaults to local http://127.0.0.1:8317).
- Optional third-party endpoints: when used, Oh-My-CPA may contact the CPA Usage Ranking service (https://ranking.router-for.ai, configurable via OMCPA_RANKING_SERVICE_URL) or provider OAuth endpoints initiated by the operator; update checks are disabled by default (OMCPA_UPDATE_CHECK_ENABLED=false).
- No telemetry or analytics are sent to the package publisher.

*(If no external services are listed above, the application operates 100% locally with zero third-party API calls or external data transfers.)*

## 7. Deletion channel and contact

- **Deletion channel**: App Center → Oh-My-CPA → Uninstall → choose to delete the application data, or delete the folder `/Volume1/DockerAppData/oh-my-cpa` in the TOS File Manager.
- **Package or policy questions**: Open an issue at https://github.com/v3nel/tos-oh-my-cpa/issues (no account data is needed; do not post personal data).
- **Upstream application support**: https://github.com/WizisCool/oh-my-cpa/issues

## Résumé en français

Toutes les données restent localement sur votre NAS, dans `/Volume1/DockerAppData/oh-my-cpa`. L'auteur du paquet ne reçoit aucune donnée (aucune télémétrie). Conservation : jusqu'à suppression par vos soins. Vos droits (accès, rectification, export, suppression) s'exercent directement via l'interface de l'app ou le gestionnaire de fichiers TOS. Partage tiers : aucun par le paquet (voir section 6 pour les connexions réseau de l'application). Suppression : désinstaller l'app en cochant la suppression des données, ou supprimer le dossier. Contact : https://github.com/v3nel/tos-oh-my-cpa/issues
