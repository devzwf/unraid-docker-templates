# Change Log

All major changes to this project will be documented here.
### 2026.12.15
- **Homebox**
  - Auth API Key Pepper (HBOX_AUTH_API_KEY_PEPPER) is now always visible, with instructions: it was required but hidden under "Show more settings", so Apply did nothing on a new install. Existing installs updated to v0.26 or later must add this variable by hand
  - Fix variable name: HBOX_OPTIONS_GITHUB_RELEASE_CHECK instead of HBOX_OPTIONS_CHECK_GITHUB_RELEASE, which Homebox ignored
  - Mailer Password is now masked
### 2026.12.14
- **hydroqc2mqtt**
  - Deprecated: upstream project archived by its developer, no longer works since Hydro-Québec requires MFA. Replaced by the hydroqc-ha Home Assistant integration
- **wallos**
  - New optional SSRF Allowlist field (SSRF_ALLOWLIST, advanced view): lets Wallos reach webhook, SMTP and OIDC servers on your private network. Left empty, the allowlist of the Admin page is used as before
  - New PUID and PGID fields (advanced view), 99 and 100 by default: the database and logos now belong to nobody:users instead of 82:82. Existing files are converted when the container starts, data is kept
### 2026.11.29
- **proxmox-backup-server**
  - Image switched to the maintained fork ghcr.io/marcinmajsc/pve-backup-server-dockerfiles (PBS 4.2.14); ayufan image no longer updated since PBS 4.2.0. Same paths and settings, existing installs keep their data
### 2026.11.28
- **proxmox-datacenter-manager**
  - Image published automatically for each PDM release (tags latest and x.y.z-zNN), PDM 1.1.10
  - Root Password field, Unraid timezone by default; cgroup mapping, --cgroupns=host and /run/lock removed (no longer needed)
- **M.I.M.O.S.A**
  - Deprecated: image no longer updated since August 2024. Upstream renamed Spotlight Storage; maintained alternative: StorParts
- **StorParts**
  - New addition
### 2026.11.16
- **PartScout**
  - New addition
### 2026.11.07
- **brscan-skey**
  - New addition
### 2026.10.21
- **CertWarden**
  - New addition
### 2026.07.25
- **Printbuddy**
  - New addition
### 2026.07.11
- **SketchForge**
  - New addition
### 2026.06.13
- **Homebox**
  - added HBOX_AUTH_API_KEY_PEPPER env variable config
### 2026.05.29
- **Bambuddy**
  - Optimised database shutdown handling with extended 30s stop timeout.
  - Dynamic WebUI port routing alignment.
### 2026.04.24
- **DBackup**
  - New addition
- **Bootimus**
  - Add missing category  
### 2026.04.25
- **Bootimus**
  - fix restart policy to unless-stopped
  - added BOOTIMUS_PROXY_DHCP_ENABLED env variable config for proxyDHCP coexistence
  - added BOOTIMUS_WINDOWS_SMB_ENABLED env variable config to enable Windows SMB support
### 2026.04.24
- **Bootimus**
  - New addition
### 2026.02.21
- **Unifi-toolkit**
  - Add a quick guide link
### 2026.02.19
- **Unifi-toolkit**
  - New addition
### 2026.02.10
- **Nutify**
  - New addition
### 2026.02.08
- **Pihole-DoT-DoH**
  - Re-organisation and update
### 2026.02.04
- **Hawser**
  - New addition
### 2026.01.29
- **Zerobyte**
  - added 2 Env Variable configs: Base URL and App Secret
### 2026.01.22
- **bambuddy**
  - Fix port for webui issue
### 2026.01.21
- **bambuddy**
  - New addition

### 2026.01.05
- **Databesemnet**
  - New addition

### 2026.01.03
- **Bichon**
  - Updated default credentials in Overview section to reflect latest changes from Bichon project.

## 2025.12.30
- **Zerobyte**
  - use latest as tag instead of specific version

### 2025.12.20

- **Proxmox Datacenter Manager**
  - Update to latest stable version 1.0.1
  - remove beta tag
  - add optional root home mapping

### 2025.12.18

- **Zerobyte**
  - New addition

### 2025.12.11

- **LightNVR**
  - New addition
  
### 2025.12.06

- **Bichon**
  - New addition

### 2025.11.20

- **Pulse**
  - Added Log Level environment variable
  
### 2025.11.17

- **Termix**
  - Added persistent Data directory mappingß

### 2025.10.24ß

- **Pulse**
  - New addition

### 2025.09.30

- **HomeBox**
  - Fix Typo HBOX_MODE

- **Proxmox Datacenter Manager**
  - Update Overview

- **DumbTerm**
  - New addition

## 2025.09.28

- **Proxmox Datacenter Manager**
  - Update to latest Beta

## 2025.08.23

- depracating PiHole Sync (sender and receiver)

## 2025.08.22

- **BirdNET-Go**
  - New addition
  
## 2025.06.10

- **DumbAssets**
  - New addition

- **PiHole-DoT-DoH**
  - pin tag to 2024.07.0 

## 2025.05.01

- **PiHole-DoT-DoH V6**
  - New addition

## 2025.03.12

- **Termix**
  - New addition

## 2025.02.17

- **HomeBox**
  - Fix value for TIMEOUT environment variables (adding s)
  
## 2025.02.12

- **DumbKan**
  - Fix Typo - Thanks wmbirken
  
## 2025.02.09

- **DumbKan**
  - New addition

## 2025.02.07
  
- **DumbBudget**
  - New addition
  
## 2025.01.29

- **DumbWhoIs**
  - New addition
- **DumbDrop**
  - update repository
- **DumbPad**
  - update repository
- **DumbDo**
  - update repository

## 2025.01.28

- **DumbDrop**

  - New addition

- **DumbPad**

  - New addition

- **DumbDo**

  - New addition

## 2025.01.21

- **HomeBox**
  - Add project's Docker environment variables

## 2025.01.13

- **LubeLogger**
  - Update target for documents and images directory to reflect change in 1.4.3

## 2025.01.07

- **Hydroqc2MQTT**

  - Update to reflect the new requierments of v 2.0.0

## 2024.12.27

- **Nebula-sync**

  - Add support forum
    
## 2024.12.26

- **Nebula-sync**

  - New addition
  
## 2024.12.25

- **Proxmox Datacenter Manager**

  - remove privileges and it is not needed

## 2024.12.21

- **Proxmox Datacenter Manager**
  
  - New addition

## 2024.08.04

- **Vouchervault**
  - Bump to 1.4.x
  - removed the `REDIS_HOST` environment variable, as it is deprecated
  - add the new env `REDIS_URL` with the value `redis://redis:6379/0`
  - add link to instructions
  - Add support forum

## 2024.08.05
  
- **Vouchervault**  
  - Bump to 1.5.x
  
## 2024.07.29

- **Vouchervault**
  - Update description
  - fix issue with /etc/timezone

## 2024.07.28

- **Vouchervault**

  - New addition

## 2024.07.27

- **M.I.M.O.S.A**

  - Fix a typo in WEBUI 

## 2024.07.23

- **M.I.M.O.S.A**
  
  - New addition

## 2024.07.21

- **Docmost**

  - add support forum

## 2024.07.20

- **Docmost**

  - New addition

## 2024.06.19

- **MySpeed.dev**

  - New addition

- **Homebox**

  - reflect the change of maintainer (new repo)

- **Speedtest Tracker**
  - Deprecated this template , Use LSIO template
  - Update for BREAKING CHANGES in 0.20.0 see https://github.com/alexjustesen/speedtest-tracker/releases/tag/v0.20.0

## 2024.06.09

- **glance**
  - Fix formating
  - add support forum

## 2024.06.08

- **glance**
  - New addition

## 2024.04.19

- **Speedtest Tracker**
  - Update to LSIO Image

## 2024.02.12

- **silverbullet**
  - New addition

## 2024.02.03

- **tasks.md**
  - New addition

## 2024.01.11

- **LubeLogger**
  - Add support forum

## 2024.01.10

- **LubeLogger**
  - Fix typo on the some path - thanks @C4ArtZ

## 2024.01.08

- **LubeLogger**
  - New addition

## 2023.12.08

- **Speedtest Tracker**
  - removed time zone environment variable

## 2023.11.18

- **iventoy**
  - Add support forum
  - Fix Iso Directory

## 2023.11.15

- **iventoy**

  - New addition

- **Juicepass2mqtt**
  - add UPDATE_UDPC and JPP_HOST for those who do have a lan wide dns rewriter in their DHCP

## 2023.11.14

- **Juicepass2mqtt**
  - Update to the official docker image
  - Update the config env accordingly

## 2023.11.09

- **wallos**
  - New addition

## 2023.11.08

- **Juicepass2mqtt**
  - New addition (beta)

## 2023.10.08

- **Proxmox-Backup-Server Dockerfiles**
  - Update to latest container image

## 2023.10.07

- **Speedtest Tracker**

  - add APP_KEY variable since it is now require for v13.x + see https://docs.speedtest-tracker.dev/faqs#i-get-a-warning-on-container-start-up-that-the-app_key-is-missing

- **ESPHome-LibreTuya / ESPHome-LibreTiny **
  - Remove since merge now in ESPHome

## 2023.09.06

- **Speedtest Tracker**
  - add Support for MySQL/Mariadb or Postgres to fix issue https://github.com/alexjustesen/speedtest-tracker/issues/701

## 2023.04.23

- **Blocky**
  - New addition

## 2023.04.06

- **ESPHome-LibreTuya**
  - New addition

## 2023.01.02

- **Proxmox-Backup-Server Dockerfiles**
  - New addition (beta)

## 2022.12.22

- **PiHole-DoT-DoH**
  - populate the following path (pihole config, dnsmasq config, DoT DoH config)

## 2022.12.14

- **PiHole Sync Receiver**
  - Fix the default Node variable to be receiver

## 2022-12-12

- **Postfix-Relay**
  - add MYNETWORKS to be compatible with v1.3.0

## 2022-12-06

### Changed

- **PiHole-DoT-DoH**
  - New addition

## 2022-11-29

### Changed

- **PiHole Sync Receiver**
  - New addition

## 2022-11-13

### Changed

- **Postfix-Relay**
  - New addition

## 2022-11-10

### Changed

- **Onedev**
  - New addition

## 2022-11-02

### Changed

- **Binner**
  - New addition

## 2022-10-28

### Changed

- **Speedtest-tracker**
  - New addition

## 2022-10-12

### Changed

- **CUPS-Airprint**
  - New addition

## 2022-10-13

### Changed

- **Homebox**
  - Fix incorrect xml
  - Fix Webui Port

## 2022-10-12

### Changed

- **Homebox**
  - New addition

## 2022-10-03

### Changed

- **PiHole Sync**
  - New addition
  - adding changelog file

## 2022-09-30

### Changed

- **Hydroqc2MQTT**
  - Update registry
  - add changelog

## 2022-09-29

### Changed

- Initial Release
- Add hrodroqc2mqtt
