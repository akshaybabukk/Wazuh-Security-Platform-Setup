# Wazuh-Security-Platform-Setup

The Wazuh security platform setup project involves configuring and managing a robust security
infrastructure with a focus on deploying the Wazuh server on both Ubuntu and Windows
environments, ensuring effective monitoring and threat detection within the organization's systems.

<h3>System Preparation</h3>
Use two virtual machines (VMware or VirtualBox):
<ul>
   <li>Ubuntu 22.04 LTS (Server)</li>
<li>Windows 10 (Client)</li>
</ul>

Configure network as Host-Only or Internal Network so both systems communicate.

<h3>Step-by-Step Installation</h3>
<p>Start with your Ubuntu VM.

Run the all-in-one Wazuh installer:

bash
curl -sO https://packages.wazuh.com/4.12/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
<p>Access the Wazuh dashboard at,</p>
<p>https://<YOUR_VM_IP>:5601
(Replace <YOUR_VM_IP> with your VM’s IP)

Default credentials appear at the end of installation. Retrieve later with:
<p>
bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
Add agents, configure alerting, and start monitoring your environment!
</p>
<h4>Steps to Install Agent on Windows</h4>
<ul><li>Download the Agent Installer</li>

<li>Visit the official website of the SIEM or monitoring tool (e.g., Wazuh).</li>

<li>Download the Windows agent installer executable (often .msi or .exe).</li>
</ul>

<h4>Run the Installer with Administrator Privileges</h4>
<ul>
<li>Right-click the downloaded installer file and select Run as administrator to ensure proper permissions.</li>
</ul>
<h4>Follow the Installation Wizard</h4>
<ul><p>
<li>Accept the license agreement.</li>

<li>Choose the installation path or go with the default.</li>

<li>When prompted, enter the server/manager IP address or hostname where the central monitoring system or manager is set up.</li></p>
</ul>
<h4>Provide Registration or Authentication Details</h4>
<ul><p>
<li>Some agents may require a registration key or token—obtain this from your SIEM manager.</li>
<li>Enter the key or token as part of the setup</li></p></ul>
<h3>Key Takeaways</h3>
<p>Wazuh’s installation process is straightforward and well documented.</p>

<p>The intuitive dashboard provides a quick start for learning advanced SOC skills.</p>

<p>Highly recommend for anyone looking to level up in cybersecurity and security operations!</p>

<h3>Resources:</h3>

<p>Official Guide: documentation.wazuh.com/current/installation-guide/index.html
