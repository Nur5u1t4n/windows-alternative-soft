# Security, encryption and backup

| Project | Official source | License / model | Notes |
|---|---|---|---|
| KeePassXC | [Website](https://keepassxc.org/) · [GitHub](https://github.com/keepassxreboot/keepassxc) | GPL-2.0 / GPL-3.0 and third-party licenses | Local password database, TOTP, attachments and integrations. |
| Bitwarden | [Website](https://bitwarden.com/) · [GitHub](https://github.com/bitwarden/clients) | Client GPL-3.0; server and other components have separate terms | Password manager with hosted and self-hosted options. |
| VeraCrypt | [Website](https://veracrypt.fr/) · [GitHub](https://github.com/veracrypt/VeraCrypt) | Apache-2.0 plus TrueCrypt License 3.0 | Disk and container encryption; licensing is multi-part. |
| Sandboxie-Plus | [Website](https://sandboxie-plus.com/) · [GitHub](https://github.com/sandboxie-plus/Sandboxie) | GPL-3.0 | Application isolation/sandboxing; not a substitute for a full security boundary. |
| Cryptomator | [Website](https://cryptomator.org/) · [GitHub](https://github.com/cryptomator/cryptomator) | GPLv3; commercial licensing terms also exist for certain uses | Client-side encryption for cloud-synced files. |
| Kopia | [Website](https://kopia.io/) · [GitHub](https://github.com/kopia/kopia) | Apache-2.0 | Encrypted, deduplicated backups to local and remote storage. |
| restic | [Website](https://restic.net/) · [GitHub](https://github.com/restic/restic) | BSD-2-Clause | Encrypted deduplicating backup CLI. |
| Duplicati | [Website](https://duplicati.com/) · [GitHub](https://github.com/duplicati/duplicati) | LGPL-2.1+ | Backup client with GUI and multiple storage backends. |
| FreeFileSync | [Website](https://freefilesync.org/) | GPL-3.0; donation edition terms may apply | File and folder synchronization. |
| BleachBit | [Website](https://www.bleachbit.org/) · [GitHub](https://github.com/bleachbit/bleachbit) | GPL-3.0 | Privacy cleanup and temporary-file removal; review every cleanup action. |

## Practical guidance

- A password manager is not a backup system. Keep recovery codes and database backups safely.
- Test restores; a successful backup job does not prove that files can be restored.
- Understand encryption key recovery before encrypting important data.
- Cleanup utilities can remove useful caches or application state. Review selections before deleting.
