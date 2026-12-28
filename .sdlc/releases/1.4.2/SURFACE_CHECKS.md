# Surface checks: 1.4.2

No surface runner in this repo; sweep by a local gate script, not in the repo (anonymous home and login, admin dashboard, plugins.php and every plugin admin page in the menu; fails on HTTP != 200, PHP fatal/warning/notice/deprecated in the page, or any debug.log line). WordPress 7.2.


## PHP 8.4.28 at b03e15d

- ok 200 anon home
- ok 200 anon login page
- ok 200 admin dashboard
- ok 200 admin plugins.php
- ok 200 admin admin.php?page=fullworks-scanner-code-scan-report
- ok 200 admin admin.php?page=fullworks-scanner-settings
- ok 200 admin options-general.php?page=ffpl-opt-in-FSS
- ok 200 admin tools.php?page=action-scheduler
- debug.log lines: 0

## PHP 7.4.33 at b03e15d

- ok 200 anon home
- ok 200 anon login page
- ok 200 admin dashboard
- ok 200 admin plugins.php
- ok 200 admin admin.php?page=fullworks-scanner-code-scan-report
- ok 200 admin admin.php?page=fullworks-scanner-settings
- ok 200 admin options-general.php?page=ffpl-opt-in-FSS
- ok 200 admin tools.php?page=action-scheduler
- debug.log lines: 0
- MARK84: exit 0
- TESTLOW: exit 0
- SURF84: exit 0
- SURFLOW: exit 0
