# DevDome Backup & Migration - free WordPress backup plugin for site migration and update rollback

Create a full site backup on demand or set up scheduled backups. Each `.ddbak` archive holds a database backup and files from `wp-content` in one download. Restore a saved backup, upload one to move a site, or use Update Guard to roll back a failed plugin or theme update. Every feature is free, with no paywall and no DevDome account required.

<a href="https://wordpress.org/plugins/devdome-backup-migration/"><img src="https://img.shields.io/wordpress/plugin/v/devdome-backup-migration?label=wp.org" alt="WordPress Plugin Version"></a>
<a href="https://wordpress.org/plugins/devdome-backup-migration/"><img src="https://img.shields.io/wordpress/plugin/installs/devdome-backup-migration" alt="Active Installs"></a>
<a href="https://wordpress.org/plugins/devdome-backup-migration/reviews/"><img src="https://img.shields.io/wordpress/plugin/rating/devdome-backup-migration" alt="Rating"></a>
<a href="https://wordpress.org/plugins/devdome-backup-migration/"><img src="https://img.shields.io/wordpress/plugin/tested/devdome-backup-migration" alt="Tested WordPress Version"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--2.0%2B-blue.svg" alt="License GPL-2.0 or later"></a>

<a href="https://devdome.com/wp-plugins/backup-migration/"><img src="https://ps.w.org/devdome-backup-migration/assets/banner-1544x500.png" alt="DevDome Backup &amp; Migration for WordPress"></a>

- [Install from WordPress.org](https://wordpress.org/plugins/devdome-backup-migration/)
- [Website](https://devdome.com/wp-plugins/backup-migration/)
- [Support](https://wordpress.org/support/plugin/devdome-backup-migration/)

## Full site backup and scheduled backups

Choose **Create Backup** to save your site's database tables, plugins, themes and uploads. The plugin checks available disk space before it starts, then reads the finished archive from beginning to end and verifies its checksums before listing the backup as complete. The backup skips cache folders, earlier backups and WordPress core files.

Schedule a local backup daily, weekly or monthly, choose the hour it runs and set how many backups to keep. Retention keeps the last complete backup. You can download an archive from **Full Backups** to keep a copy away from the server.

## Restore, test a backup or migrate a site

**Restore Drill** verifies the archive, imports the database into temporary tables and extracts the files into a staging folder. Your live site stays in place. The drill tests the import and extraction steps. The final switch and rollback happen only during a real restore.

A full restore asks you to type the destination site's hostname. The plugin takes a safety snapshot of the current site, prepares the tables and files separately, then switches them into place. A confirmed failure in the post-restore health check triggers automatic rollback. If the check cannot run, the plugin keeps the recovery copies and asks you to review the site.

For site migration, upload the archive on the destination site. The restore rewrites site URLs in the prepared tables and preserves serialized data. Choose **Test This Restore First** to see which accounts would be created, which would change roles and which matches need review. When restoring a backup on its original site, you keep the current user accounts by default.

## Update Guard and restore points

Enable Update Guard to create a restore point before a supported plugin or theme update, whether it runs individually, in bulk, automatically or through WP-CLI. If the restore point is incomplete, the guard stops the update. After the update, it loads the site without using the cache and checks for failure. A confirmed failure triggers update rollback. If the guard cannot verify the result, it records **Could not verify** and leaves the decision to you.

**Undo Last Change** reverses the most recent guarded update. Open **Restore Points** to inspect or preview a saved point before restoring it.

## WP-CLI

Use `wp devdback create` to make a backup and `wp devdback list` to list backups. The `wp devdback verify` command returns exit status `1` if verification fails. You can also run a restore drill, start a restore, check its progress and undo the last guarded update. To read the guard status from a script, use `wp devdback update-guard status --format=json`.

## WordPress multisite

Network-activate the plugin for super admins. Each site has its own **Backup & Recovery** screen for its tables and uploads. The Network Admin page shows backup coverage, schedules, storage and sites that need attention. A backup of the main site can include plugin tables shared across the network. The restore screen lists those tables before you confirm.

On a single-network installation, the main site's screen can also back up the whole network on demand or on a schedule. You can restore one site from that archive or move the whole network to another network of the same kind. A whole-network migration replaces the destination network, including its accounts. It requires matching subdomain or subfolder layouts. On installations with multiple networks, back up and restore sites individually.

## Honest about its limits

- **Storage and encryption.** Backups stay on your server. There is no built-in off-site or cloud storage and no backup encryption. A downloaded archive contains the database as stored, including password hashes and any credentials plugins keep there.
- **Update coverage.** Update Guard covers supported plugin and theme updates. It excludes WordPress core updates, this plugin's own updates and single-file plugins without a folder of their own. Update restore points also exclude media uploads.
- **Notifications.** There are no email notifications. Read update outcomes on the Update Guard screen or in the activity log.

## Screenshots

<img src="screenshots/backup-overview.png" alt="Backup overview showing Your Site Is Protected, the number of backups stored, last backup, size, schedule and Backup Confidence checklist">

<img src="screenshots/update-guard.png" alt="Update Guard showing the guard switch, the verdict for the last update and Undo Last Change">

<img src="screenshots/restore-points.png" alt="Restore Points list with Details, Preview and Restore actions for saved points">

<img src="screenshots/full-backups.png" alt="Full Backups showing Create Backup, saved backups with Download, Restore Drill and Restore actions, and the backup upload box">

<img src="screenshots/backup-settings.png" alt="Backup settings for retention, scheduled backups, storage and emergency recovery">

## Requirements

WordPress 6.2 or newer and PHP 7.4 or newer.

## Installation

1. In wp-admin, open **Plugins > Add New**, search for **DevDome Backup & Migration**, then install and activate the plugin. On multisite, use **Network Admin > Plugins > Network Activate**.
2. Open **DevDome > Backup & Recovery**.
3. On the **Update Guard** tab, run the preflight checks and enable protection.
4. On the **Full Backups** tab, create your first backup and download it.

## Part of the DevDome plugin family

The **DevDome Tools** dashboard in wp-admin lists the other DevDome plugins.

## Development

This repository mirrors version 1.0.2 of the WordPress.org release, published on 27 November 2026. For help with the plugin, visit the [WordPress.org support forum](https://wordpress.org/support/plugin/devdome-backup-migration/).

## Licence

GPLv2 or later. See [LICENSE](LICENSE).
