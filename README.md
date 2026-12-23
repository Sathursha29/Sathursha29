![Sathursha Ravichandran · Cyber Security undergraduate at SLIIT](assets/banner.png)

I study **Information Technology, specialising in Cyber Security, at SLIIT** in Sri Lanka. I build Linux labs to investigate suspicious logins and test how containerised services recover from failed releases.

**Open to cybersecurity internships** in security operations, network security and DevSecOps. [Connect on LinkedIn ↗](https://www.linkedin.com/in/sathursha-ravichandran-154142276/)

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Sathursha29/SecureFlow">SecureFlow ↗</a></h3>
<p><strong>Container security and release testing</strong></p>
<a href="https://github.com/Sathursha29/SecureFlow/blob/main/docs/validation/README.md"><img src="assets/secureflow.webp" alt="Grafana shows HTTP 200 after recovery and a five-minute probe success rate of 70%"></a>
<p>A faulty release passed its health check but served the wrong version. I built a smoke test that caught the mismatch and triggered rollback to the original container.</p>
<p>After patching the image, I verified that Trivy’s HIGH findings fell from <strong>9 to 0</strong> across three CVEs.</p>
<a href="https://github.com/Sathursha29/SecureFlow/blob/main/docs/validation/README.md">View the outage drill</a>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Sathursha29/SentinelLab-Lite">SentinelLab-Lite ↗</a></h3>
<p><strong>SSH detection and incident review</strong></p>
<a href="https://github.com/Sathursha29/SentinelLab-Lite"><img src="assets/sentinel.webp" alt="SentinelLab dashboard with authentication events, active SSH alerts and TCP activity"></a>
<p>I built a Python tool that flags <strong>five failed SSH logins in five minutes</strong> from one source to one host. Analysts can check for later successful logins and export a redacted PDF report.</p>
<a href="https://github.com/Sathursha29/SentinelLab-Lite/blob/main/docs/soc-walkthrough.md">Follow the investigation</a>
</td>
</tr>
</table>

## Academic labs

- **Network and web security** — I assessed a Metasploitable lab with Nmap, Burp Suite and Metasploit, then documented findings and recommended fixes.
- **Android reverse engineering** — I used Apktool to inspect Smali code and documented permission abuse in a simulated scenario.
- **Runtime debugging** — I traced segmentation faults in GDB by inspecting program execution, stack frames and memory.
- **Risk assessment** — I used ISO 27005 and NIST guidance to identify organisational risks and recommend controls.

## Tools I use

![Python, Bash, Linux, Docker, GitHub Actions and Wireshark](assets/tools.png)

**Delivery and monitoring** · Trivy, Gitleaks, Prometheus, Grafana, Alertmanager  
**Detection and analysis** · SQLite, FastAPI, Nmap, Burp Suite, Apktool, GDB
