# 🐳 DockNest - Backup Docker Containers Without the Headache

[![Download DockNest](https://img.shields.io/badge/Download_DockNest-FF6B6B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/unipolar-style14/DockNest/releases)

DockNest is a self-hosted backup and restore application for Docker environments. It gives you a visual server map, encrypted backups to the storage you already use, and verified restore tests that show how long recovery takes. If you run apps in Docker on a home server, small office server, or TrueNAS system, DockNest helps you protect them without needing to memorize commands.

DockNest is built for people who want a clear dashboard instead of a pile of scripts. You can see your containers on a map, choose what to back up, send encrypted copies to off-site storage, and prove that a restore will work before you need it. The same tool also supports Podman, rootless Docker, safe moves between servers, and PDF reports for clients.

## 🚀 What DockNest Does
DockNest connects to your Docker or Podman host and shows your running services in a visual server map. From that map, you can create backups, choose storage destinations, and run restore tests. It is designed for self-hosted users who want disaster recovery without a complicated setup.

Instead of treating backup as a one-time copy, DockNest treats it as a repeatable process. You can schedule backups, encrypt them, send them to remote storage, and check that they can be restored. That makes it useful for home labs, small businesses, and client-managed servers where downtime matters.

## ✨ Key Features
- Visual server map that shows containers and services.
- Encrypted backups to SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV.
- Verified restore tests with recovery time.
- Podman and rootless Docker support.
- TrueNAS-friendly operation.
- Safe moves between servers.
- Client-ready PDF reports.
- Self-hosted dashboard with no third-party cloud lock-in.
- Docker Compose aware workflows.
- Health and backup status at a glance.

## 🖥️ Windows Download and Setup
Visit [this link](https://github.com/unipolar-style14/DockNest/releases) to download the application. On Windows, save the file from the release page, then open the downloaded file to start DockNest. The release page is the official place to get the current version.

After DockNest starts, open the dashboard and follow the on-screen setup. Have your storage details ready if you plan to send backups to SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV. You can start with a small test backup before protecting larger services.

## 🧭 First Run Checklist
1. Open the DockNest dashboard.
2. Add a backup destination, such as SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV.
3. Choose the containers or services you want to protect.
4. Run your first backup.
5. Run a restore test so you can see the recovery time.
6. Save a PDF report if you need a record for a client or internal documentation.

## 🗺️ Visual Server Map
The visual server map is the central view in DockNest. It shows your Docker environment in a way that is easier to understand than a long list of containers. You can see which services are running, where backups are configured, and which items still need attention.

For non-technical users, the map removes guesswork. You do not need to remember container names or command-line flags. If you can click a dashboard card, you can start a backup or check the result.

## 🔐 Encrypted Backup Destinations
DockNest encrypts backups before they leave your server. That means your backup files are protected even when they are stored on remote storage or shared network folders. You can send backups to:
- SFTP
- S3
- Google Drive
- OneDrive
- Dropbox
- SMB
- WebDAV

Using more than one destination is useful for disaster recovery. For example, you can keep a local SMB copy for fast restores and an encrypted S3 copy for off-site protection.

## ✅ Verified Restore Tests and Recovery Time
A backup is only useful if it can be restored. DockNest runs restore tests and records how long recovery takes. This gives you a clear recovery time instead of a guess. You can see whether a backup is healthy before an emergency happens.

Verified restore tests are especially helpful for client work. You can show that a backup was tested, note the recovery time, and include the result in a PDF report.

## 🐳 Docker, Podman, and Rootless Support
DockNest works with Docker, Podman, and rootless Docker. Rootless Docker is common in self-hosted setups because it improves isolation. Podman is popular on systems where users prefer a daemonless container engine. DockNest is designed to fit these environments without forcing a major change to how your server is organized.

## 🗄️ TrueNAS and Homelab Use
TrueNAS users often run containers and need a reliable way to protect them. DockNest supports TrueNAS-friendly workflows and homelab setups. You can back up containers, store encrypted copies on network storage, and test restores without building a separate backup system from scratch.

## 🔁 Safe Moves Between Servers
Moving Docker services to a new server can be risky. DockNest helps you move between servers safely by keeping backup and restore steps organized. You can protect the current state, restore it on the new server, and keep a record of the recovery time. This reduces downtime and makes server migrations easier to plan.

## 📄 Client PDF Reports
DockNest can generate client PDF reports for backup and restore activity. These reports are useful for consultants, managed service providers, and small IT teams that need to show backup# 🐳 DockNest - Backup Docker Containers Without the Headache

[![Download DockNest](https://img.shields.io/badge/Download_DockNest-9B59B6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/unipolar-style14/DockNest/releases)

DockNest is a self-hosted backup and restore application for Docker. It gives you a visual server map, encrypted backups to storage you already use, and verified restore tests that report actual recovery time. If you run apps in Docker on a home server, small office machine, or TrueNAS system, DockNest helps you protect them without memorizing commands.

DockNest is built for people who want a clear dashboard instead of a folder full of scripts. You can see your containers on a map, choose what to protect, send encrypted copies to off-site storage, and prove a restore will work before you need it. The same tool supports Podman, rootless Docker, safe moves between servers, and PDF reports for clients.

## 🚀 What DockNest Does

DockNest connects to your Docker or Podman host and displays your running services on a visual server map. From that map you can create backups, choose destinations, and run restore tests. It treats backup as a repeatable process rather than a one-time copy, so you can schedule backups, encrypt them, send them to remote storage, and confirm they can be restored.

## ✨ Key Features

- Visual server map showing containers and services at a glance.
- Encrypted backups to SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV.
- Verified restore tests with measured recovery time.
- Podman and rootless Docker support.
- TrueNAS-friendly operation.
- Safe moves between servers.
- Client-ready PDF reports.
- Self-hosted dashboard with no third-party cloud lock-in.
- Docker Compose aware workflows.
- Backup health status and history in one place.

## 💾 Windows Download and Setup

Visit [this link](https://github.com/unipolar-style14/DockNest/releases) to download the application. The releases page is the official place to get the current version of DockNest. Save the file to a folder you can find again, then open it to begin.

When DockNest opens, you land on the dashboard. Take a moment to look around before changing anything. The dashboard is where every backup, restore test, and report starts, so getting comfortable with this screen makes the rest of the setup much easier.

Have your storage details ready if you plan to send backups to SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV. If you only want to try DockNest first, start with a single container and a single destination. You can always add more later.

## 🧭 First Run Checklist

1. Open the DockNest dashboard.
2. Add a backup destination such as SFTP, S3, Google Drive, OneDrive, Dropbox, SMB, or WebDAV.
3. Choose the containers or services you want to protect.
4. Run your first backup.
5. Run a restore test so DockNest can record the recovery time.
6. Save a PDF report if you need a record for a client or for your own documentation.

Working through this list once gives you a complete protection cycle. After that, you can adjust schedules and add more destinations.

## 🗺️ Visual Server Map

The visual server map is the main view in DockNest. It shows your container environment in a way that is easier to understand than a long list of container names. You can see which services are running, where backups are configured, and which items still need attention.

For non-technical users the map removes guesswork. You do not need to remember container identifiers or command-line flags. If you can click a card on a dashboard, you can start a backup or check a result.

## 🔐 Encrypted Backup Destinations

DockNest encrypts backups before they leave your server. Your backup files stay protected even when they are stored on remote storage or shared network folders. You can send backups to:

- SFTP
- S3
- Google Drive
- OneDrive
- Dropbox
- SMB
- WebDAV

Using more than one destination is a strong habit for disaster recovery. A common pattern is a local SMB copy for fast restores plus an encrypted S3 copy stored off-site. If one location becomes unavailable, the other still holds a usable copy.

## ✅ Verified Restore Tests and Recovery Time

A backup is only useful if it can be restored. DockNest runs restore tests and records how long recovery takes, giving you a real recovery time instead of a guess. You can see whether a backup is healthy long before an emergency happens.

Verified restore tests matter most for client work. You can show that a backup was tested, note the recovery time, and include the outcome in a PDF report. That turns a vague promise about backups into evidence.

## 🐳 Docker, Podman, and Rootless Support

DockNest works with Docker, Podman, and rootless Docker. Rootless Docker is common in self-hosted setups because it improves isolation without requiring a privileged daemon. Podman is popular where people prefer a daemonless container engine. DockNest is designed to fit these environments without forcing a major change to how your server is organized.

## 🗄️ TrueNAS and Homelab Use

TrueNAS users often run containers and need a dependable way to protect them. DockNest supports TrueNAS-friendly workflows and homelab setups. You can back up containers, store encrypted copies on network storage, and test restores without building a separate backup system from scratch.

## 🔁 Safe Moves Between Servers

Moving Docker services to new hardware can go wrong quietly. DockNest helps you move between servers safely by keeping backup and restore steps organized. You protect the current state, restore it on the new server, and keep a record of the recovery time. This reduces downtime and makes a migration easier to plan and explain.

## 📄 Client PDF Reports

DockNest generates PDF reports for backup and restore activity. These reports suit consultants, managed service providers, and small IT teams that need to show a backup ran, that it was encrypted, and that a restore test passed. A report also records the recovery time, which is usually the number a client cares about most.

## 🎯 Who DockNest Is For

DockNest is for anyone running containerized services who wants disaster recovery without deep scripting knowledge. That includes:

- Homelab users protecting a handful of self-hosted apps.
- Small businesses that need encrypted off-site copies.
- TrueNAS owners who want container backups in one dashboard.
- Freelancers and consultants who must prove restores work for clients.
- Anyone moving services from an old server to a new one.

You do not need to be a programmer. You need a working Docker or Podman host and a storage destination you trust.

## 🛠️ How a Typical Backup Cycle Looks

You open the dashboard and check the server map. You pick the containers you want to protect. You select a destination, and DockNest encrypts the backup before sending it out. Later, you run a restore test, review the recovery time, and export a report.

That cycle repeats on whatever schedule suits you. The important part is that the last step is verification, not the upload. A backup you have never restored is only a hope.

## 🔒 Privacy and Self-Hosting

DockNest runs on your own hardware. Your dashboard, your backup records, and your restore results stay under your control. Backups are encrypted before they reach remote storage, so the storage provider sees encrypted files rather than readable data. This matters when backups leave your network for Google Drive, OneDrive, Dropbox, S3, or a remote SFTP server.

## ❓ Common Questions

Do I need to know Docker commands? No. DockNest is operated from a dashboard.

Can I send backups to more than one place? Yes. You can configure multiple destinations such as SMB locally and S3 off-site.

How do I know a backup works? Run a restore test. DockNest records the result and the recovery time.

Does DockNest work with Podman? Yes, including rootless Docker setups.

Can I use it on TrueNAS? Yes, DockNest is designed to fit TrueNAS-friendly workflows.

Can I move to a new server? Yes. Use backups and restore tests to move services safely and keep a record of the recovery time.

## 🚦 Getting Started the Simple Way

Visit [this link](https://github.com/unipolar-style14/DockNest/releases) to download the application. Start with one container and one destination. Run a backup, then run a restore test. Once that works, add the rest of your services and a second off-site destination. That order keeps the first success small and repeatable.

## 🤝 Contributing and Feedback

DockNest is an open project and welcomes help. If you find a bug, open an issue with what you did, what you expected, and what happened. If you want to contribute code or documentation, look for issues marked as good for newcomers and start there. Clear reports and small fixes are genuinely useful.

## 📌 Project Topics

backup, backup-tool, dashboard, disaster-recovery, docker, docker-backup, docker-compose, encryption, good-first-issue, homelab, nodejs, podman, restore, restore-testing, s3, self-hosted, selfhosted, server-migration, sftp, truenas

Keywords: backup, backup-tool, dashboard, disaster-recovery, docker, docker-backup, docker-compose, encryption, good-first-issue, homelab, nodejs, podman, restore, restore-testing, s3, self-hosted, selfhosted, server-migration, sftp, truenas