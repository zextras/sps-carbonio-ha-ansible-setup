# Changelog

All notable changes to this project will be documented in this file. 


### [26.12.0] (2026-12-20)


### Features
* Removed the obsolete carbonio-license-service package from the LDAP Multi-Master installation playbook.
* Added TURN Server inventory support and validation across Kafka, LDAP, and Patroni playbooks, ensuring consistency with the Carbonio installation and upgrade playbooks.

### Bug Fixes
* Fixed Patroni installation on RHEL 9.9 by replacing the obsolete python3-consul dependency with py-consul, ensuring compatibility with the updated PGDG repositories.
* Fixed Ubuntu repository detection.
* Align legacy init.d service restart logic to ensure consistency across Carbonio Ansible collections.


### [26.9.0] (2026-10-15)


### Features
* Refactored the playbook structure and standardized Ansible content across roles, including task names, module FQCNs, inventory group references, and task conditions.
* Added migration of Preview DB connector packages during the DB connector migration process.
* Removed obsolete pgpool cleanup logic from the HAProxy installation role.
* Added pre-installation validation and confirmation for Kafka, LDAP, and Patroni playbooks, including Carbonio version, collection version, and Zextras repository checks where applicable.
* Added carbonio-license-service installation on second master LDAP node.
* Standardized confirmation handling across LDAP, Kafka, and Patroni collections, limiting automatic confirmation variables to `true` and `false`.

### Bug Fixes
* Fixed the Kafka producer configuration filename from `producer.propertiess` to `producer.properties`.
* Updated the Patroni setup to reuse the existing PostgreSQL pgdg.list repository configuration instead of creating a separate duplicate patroni.list, preventing duplicate APT repository warnings during HA installation.
* Kafka KRaft Cluster ID is now generated once and persisted to `{{ inventory_file }}_kafkaid` on the Ansible controller, reused on subsequent runs, preventing node Cluster ID mismatches after an interrupted install.
* Made LDAP MMR initialization idempotent by checking zmldapmmrtool -q before enabling MMR, skipping zmldapenable-mmr when the agreement already exists.
* Fixed PostgreSQL replica setup on RHEL to avoid overriding the existing Zextras repository with the release repository.
* Removed legacy service-discover LDAP attribute workaround from MMR LDAP playbook now resolved upstream.


### [26.6.0] (2026-07-07)


### Feature
* Added validation for inventory values (hostnames, domains, and IP addresses) to prevent misconfigurations caused by INI parsing
* Added netaddr dependency handling for inventory IP address validation

### Bug Fixes
* Fixed deprecated ansible_* facts usage by migrating to ansible_facts for compatibility with ansible-core 2.24
* Replaced ansible_facts.fqdn with inventory_hostname to avoid incorrect hostname resolution when hosts file entries are misconfigured
* Updated the `ansible.posix` dependency to version `2.2.0` to remove deprecation warnings related to the deprecated `to_native` import path in newer `ansible-core` versions
* Replaced deprecated apt_key usage with keyring-based APT repository configuration for PostgreSQL repositories
* Replaced the word "WSC" with "Chats" in the names of some tasks where necessary to avoid inconsistencies


### [26.3.1] (2026-03-24)


### Bug Fixes
* Fixed an issue where inline comments in inventory variable examples were propagated as part of the value into generated configuration files, causing invalid Postfix configuration


### [26.3.0] (2026-03-11)


### Feature
* Added new DBConnector package carbonio-videorecorder-db for DB-backed metadata storage and job management support

### Bug Fixes
* Added workaround to ensure service-discover is enabled after MMR bootstrap


### [25.12.0] (2025-12-17)


### Feature
* Implemented promotion of LDAP replica in a separate playbook (only for converting infrastructure to User Mail Replica)
* Added a check that password files exist and are located in the same folder as the inventory
* Added a check that workStreamServers group exists in the inventory


### [25.9.1] (2025-10-15)


### Bug Fixes
* Fixed carbonio.target restart condition


### [25.9.0] (2025-09-30)


### Features
* Upgraded Kafka version from 3.1.1 to 4.0.0
* Replaced Zookeeper with Kafka Kraft due to the use of a new version of Kafka
* Group [zookeeper_servers] is deprecated in inventory: As of version 25.9.0, this group is deprecated for new installations, leave it empty as Zookeeper has been replaced by Kafka Kraft and will no longer be used
* Replaced deprecated Ansible module postgresql_set with postgresql_alter_system (ensures forward compatibility with community.postgresql ≥ 5.0, removes deprecation warnings)
* Updated collection dependency: now requires community.postgresql version 3.13.0 or higher, as newer module is used
* Removed "Is this a full HA installation (yes/no)?" question. This user interaction will no longer occur during installation
* Renamed High Availability to Carbonio Cluster Services Redundancy
