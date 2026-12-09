# Web Shell attack investigation

## Project Overview

This project involves investigating a cyberattack involving
a web shell implanted on a web server. The investigation
was conducted and completed within the TryHackMe
Infinity Shell lab environment.

# Objectives
Identify suspicious files within the web server directory.
Investigate evidence of an implanted web shell.
Analyse web server logs to identify malicious activity.
Identify commands executed by the attacker.
Extract relevant Indicators of Compromise (IOCs).
Reconstruct the attack timeline.
Recommend appropriate detection and mitigation strategies.

# Lab environment

Item                         Details
Platform                     TryHackMe
Room                         Infinity Shell
OS                           Linux

# Methodology

1. Web Server Directory Analysis
2. The investigation begins by examining web server root directory to identify website files and potential malicious scripts.
3. ls -la /var/www/html/
4. The CMSSite-master directory is examined to understand the website structure and find out suspicious files.
5. ![Web Application Directory Enumeration](screenshots/web-directory-enumeration.png)
6. 
7. 2. Web Shell Identification
Investigated server-side scripts and file modifications to identify potential web shells.

3. Log Analysis
Examine web server logs to identify suspicious potential command execution.
