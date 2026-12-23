![Sathursha Ravichandran · Cyber Security undergraduate at SLIIT](profile-banner-v2.png)

I'm a **Cyber Security undergraduate at SLIIT, Sri Lanka**. I build tools to investigate suspicious SSH logins and test how containerised services recover from failed releases.

**Open to internships** in security operations, network security and DevSecOps. [Connect on LinkedIn](https://www.linkedin.com/in/sathursha-ravichandran-154142276/)

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Sathursha29/SecureFlow">SecureFlow</a></h3>
<p>Container security and rollback</p>
<a href="https://github.com/Sathursha29/SecureFlow"><img width="100%" src="profile-secureflow-v2.webp" alt="Grafana snapshot with HTTP 200, four scrape targets and 100% probe success over five minutes"></a>
<p>A faulty release passed its health check but served the wrong version. My smoke test caught the mismatch and triggered rollback to the original container.</p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/Sathursha29/SentinelLab-Lite">SentinelLab-Lite</a></h3>
<p>SSH detection and incident review</p>
<a href="https://github.com/Sathursha29/SentinelLab-Lite"><img width="100%" src="profile-sentinel-v2.webp" alt="Linux security dashboard with authentication failures, SSH alerts and TCP activity"></a>
<p>I built a Python tool that groups failed SSH logins by source and host. Analysts can review later successful logins and export a redacted incident report.</p>
</td>
</tr>
<tr>
<td valign="top">
<p><strong>9 → 0 HIGH findings</strong><br>I patched the affected packages and rescanned the image with Trivy.</p>
<a href="https://github.com/Sathursha29/SecureFlow/blob/main/docs/validation/README.md">View the 90-second outage drill</a>
</td>
<td valign="top">
<p><strong>5 failures in 5 minutes</strong><br>This rule opens a case for review when one source repeatedly fails to log in to one host.</p>
<a href="https://github.com/Sathursha29/SentinelLab-Lite/blob/main/docs/soc-walkthrough.md">Follow an investigation</a>
</td>
</tr>
</table>

## Academic labs

- **Network and web security** — I assessed a Metasploitable lab with Nmap, Burp Suite and Metasploit, then documented findings and recommended fixes.
- **Android reverse engineering** — I used Apktool to inspect Smali code and documented permission abuse in a simulated scenario.
- **Runtime debugging** — I traced segmentation faults in GDB by inspecting program execution, stack frames and memory.
- **Risk assessment** — I used ISO 27005 and NIST guidance to identify organisational risks and recommend controls.

## Tools I use

![Python, Bash, Linux, Docker, GitHub Actions and Wireshark](profile-tools-v2.png)

**Delivery and monitoring** · Trivy, Gitleaks, Prometheus, Grafana, Alertmanager  
**Detection and analysis** · SQLite, FastAPI, Nmap, Burp Suite, Apktool, GDB
