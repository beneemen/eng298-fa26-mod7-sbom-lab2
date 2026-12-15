

Review and record:
Total number of packages detected,
2102 vulnerability matches
Number of vulnerabilities by severity (Critical, High, Medium, Low),
by severity: 178 critical, 1280 high, 1063 medium, 125 low, 973 negligible (2209 unknown)

In your reflection.md file, which you will create in the deliverables folder, select one CVE, locate it in the NVD Database, and summarize its cause or impact in a few sentences.


stdlib
go1.19.2
 *1.19.8, 1.20.3
 go-module
GO-2023-1703
Critical
1.8% (79th)
1.7

Essentially allows for an attacker to use prompt injection because Go didn't properly recognize backticks in JavaScript. This allows for attackers to inject their own JavaScript into the code by abusing this vulnerability and ending the string with their own backtick. This is definitely a critical issue as it compromises integrity.


If packages are listed, choose at least three (3), record their current and target versions in the reflection.md file and continue with the next step (4. Apply system updates).

NOTE: If no packages are listed (only “Listing… Done”), record that your system is already fully up-to-date in the reflection.md file and jump to Part 4: Post-Update Analysis.

apt-transport-https/oldstable-security 2.6.2 all [upgradable from: 2.6.1]
libc-bin/oldstable-security 2.36-9+deb12u15 amd64 [upgradable from: 2.36-9+deb12u14]
libc-dev-bin/oldstable-security 2.36-9+deb12u15 amd64 [upgradable from: 2.36-9+deb12u14]

All 3 of these pages were updated









In your reflection.md file, answer the following in 2–3 sentences each:

What would complete mediation require when a process tries to open a protected file? How could patching help preserve that protection?

Complete mediation would require that that process be authorized each time it tries to open the protected file.  To help this process, patching allows for the OS to patch any bugs that can let attackers bypass authorization.


Why is generating a new SBOM after patching essential to assurance?

A new SBOM is essential to assurance because it allows you to track versions of software and known vulnerabilities that have been patched for you to update to. It also provides better documentation and a clearer understanding of your attack surface.

What risks persist when organizations delay system updates?

When you delay system updates, attackers can identify your system's flaws and exploit them easily using publicly available vulnerability information. The longer you wait, the longer you leave yourself open to vulnerabilities.

How does this exercise embody the secure design lifecycle principle?

This exercise demonstrates that security is not a one-time setup, but a continuous process integrated throughout the entire system lifecycle. It starts with establishing visibility through SBOMs, conducting vulnerability assessments on top of the SBOM, applying updates following the scan, and performing reverification by generating a fresh SBOM and conducting a follow-up vulnerability scan.
