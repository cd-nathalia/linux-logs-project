# linux-logs-project

Purpose
-------
This repository contains shell scripts and configuration to collect, filter, rotate, archive, and summarize Linux system logs. The code is intended to be run on POSIX-compatible systems (Linux) and to be integrated with system scheduling (cron or systemd timers) for automated log processing.

What the code does
------------------
- Collects logs from standard system locations (for example, /var/log) and from specified application log paths.
- Filters and extracts relevant events (by timestamp, level, or custom patterns) for downstream reporting.
- Rotates and archives older logs to prevent disk growth and retain a defined retention window.
- Generates compact summaries and simple reports (counts, top sources, error samples) suitable for daily or weekly review.
- Supports configurable retention, archive destination (local or network mount), and filtering rules via a configuration file.

Design principles
-----------------
- Shell-first: implemented using portable POSIX shell and common GNU utilities (awk, sed, tar, gzip, find).
- Minimal external dependencies: designed to run on standard Linux distributions without installing additional packages.
- Declarative configuration: behavior is determined by a single config file to simplify automation and auditing.

Prerequisites
-------------
- Linux (POSIX-compliant shell environment)
- Standard utilities: sh/bash, awk, sed, tar, gzip, find, mkdir, logger, rsync (optional for remote archive)
- Proper permissions to read log files and write archives in the configured destination

Installation
------------
1. Clone the repository on the host where logs will be processed:

   git clone https://github.com/cd-nathalia/linux-logs-project.git

2. Make the main scripts executable if they are not already:

   chmod +x scripts/*.sh

3. Copy or edit the configuration file `conf/logs.conf` to match your environment (paths, retention, archive target).

Configuration
-------------
The repository expects a single configuration file (example path: `conf/logs.conf`) that defines the following variables:

- LOG_PATHS: space-separated list of absolute paths to monitor/collect (files or directories)
- ARCHIVE_DIR: destination directory for rotated/archived logs
- RETENTION_DAYS: number of days to keep rotated archives
- FILTER_RULES: file or inline patterns (grep/awk) used to extract relevant events
- REPORT_DIR: where to write generated summaries and reports
- TEMP_DIR: working directory for intermediate files

Example (conf/logs.conf):

LOG_PATHS="/var/log/syslog /var/log/nginx/*.log /opt/myapp/logs/*.log"
ARCHIVE_DIR="/var/log/archives"
RETENTION_DAYS=30
FILTER_RULES="conf/filter.rules"
REPORT_DIR="reports"
TEMP_DIR="/tmp/linux-logs-project"

Usage
-----
Basic manual runs:

- Collect and filter logs:

  ./scripts/collect.sh conf/logs.conf

- Rotate and archive logs:

  ./scripts/rotate_archive.sh conf/logs.conf

- Generate report:

  ./scripts/report.sh conf/logs.conf

Automation (cron example):

- Daily summary at 03:00:

  0 3 * * * /path/to/linux-logs-project/scripts/collect.sh /path/to/linux-logs-project/conf/logs.conf >> /var/log/linux-logs-project/cron.log 2>&1

- Weekly archive and retention cleanup on Sundays at 04:00:

  0 4 * * 0 /path/to/linux-logs-project/scripts/rotate_archive.sh /path/to/linux-logs-project/conf/logs.conf >> /var/log/linux-logs-project/cron.log 2>&1

File locations and expected layout
---------------------------------
- scripts/          : shell scripts (collecting, filtering, rotating, reporting)
- conf/             : configuration examples and filter rules
- reports/          : output reports and summaries
- docs/             : operational notes and runbook (optional)

Security and permissions
------------------------
- Ensure that the account running the scripts has only the required permissions to read logs and write archives.
- Do not run the scripts as root unless necessary; prefer a least-privilege account with access to required log files.
- Protect the archive destination and report directories from unauthorized access.

Troubleshooting
---------------
- "Permission denied" reading logs: verify the process user has read access to log files or use a privileged helper (systemd/tmpfiles) if unavoidable.
- No reports generated: confirm LOG_PATHS and REPORT_DIR are set correctly and that collect.sh completes without errors.
- Disk usage high after archiving: verify RETENTION_DAYS and ARCHIVE_DIR, and run rotate_archive.sh manually to observe cleanup behavior.

Extending and customizing
-------------------------
- Add or modify filter rules in `conf/filter.rules` to tune which events are extracted.
- Replace or extend the report generator to emit JSON, CSV, or integrate with monitoring/alerting systems.
- Integrate with systemd timers instead of cron for better service supervision.

Testing
-------
- A simple functional test: point LOG_PATHS at a controlled test directory, run `scripts/collect.sh` and `scripts/report.sh`, and validate report output in `reports/`.
- Unit-test scripts by invoking them with small, synthetic log files and comparing output against expected results.

Contributing
------------
- Open an issue to propose changes or report bugs.
- Submit PRs with clear descriptions, a short rationale, and tests where applicable.

License
-------
- This repository does not include an attached license file by default. Add a LICENSE file to declare terms.

Maintainer
----------
- Repository owner: cd-nathalia

Notes
-----
- This README describes the intended behavior and layout. Adjust paths and settings to match your environment before deploying to production.
