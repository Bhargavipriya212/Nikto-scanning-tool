#  Nikto

Nikto is an open source web server scanner that performs vulnerability scanning against web servers for multiple items, including dangerous files and programs.


Here are the primary uses of Nikto:

Vulnerability Scanning:Nikto is a tool that scans web servers for vulnerabilities, misconfigurations, and outdated software. It also provides identification of default files and potential security risks that could be exploited by hackers.


* Custom Scanning: It allows users to customize their scanning by selecting target URLs, ports, and other parameters of the scan.


*  Output Options: Nikto provides various output formats, including plain text, XML, and CSV.That making that easy post-attack analysis.


* Extensibility: Nikto can easily be extended by the user to particular needs of users with custom plugins and scripts.

* Core Features


* Web Server Scanning

* Vulnerability Detection

* Identification of Misconfigurations

* Support for Multiple Web Servers

* Detection of Common Vulnerabilities

* Comprehensive Plugin System

* Configurable Scan Options

*  Output in Various Formats:

* SSL/TLS Support

# Data sources

* Vulnerability Databases

* Web Server Fingerprints

* Configuration Files

# Security Plugins

Public Exploits and Threat Reports

1. Start Nikto

This command initiates a basic scan against a specified target URL.

nikto -h <target_url>

2. Specify Port

This command allows users to define a custom port for the scan.Specification by the port provides to user can target services running on non-default ports.

nikto -h <target_url> -p <port>

3. Use SSL

This command turns on SSL scanning of the given URL. It allows the testing of HTTPS services and ensures all secure connections are covered.

nikto -h <target_url> -ssl

4. Save Output

This command specifies an output file for logging the scan results. By saving the output, users can review their findings for post-attack report analysis.

nikto -h <target_url> -o <output_file>

5. Use Plugins

This command allows the user to specify target-specific plugins to be used during scanning. By using plugins, the user enhances the functionality of the Nikto and increases its efficiency.

nikto -h <target_url> -Plugins <plugin_name>

6. Disable Certain Checks

This command allows the user to turn off unsuccesful outputs for evaluation so they can focus on the important and success parts of the attack-related output so users can focus on vulnerabilities.

nikto -h <target_url> -no404

7. Update Nikto Database

This command updates Nikto’s vulnerability database to ensure the latest version of Nikto.

nikto -update

8. Help and Usage Information

This command provides help and usage information for Nikto, listing available options and commands.

nikto -H
