# Open-Source SOC Automation & Incident Response

## Objective

The SOC Automation project aimed to establish a controlled environment for simulating, detecting, and automatically responding to cyber attacks. The primary focus was to build a detection-to-response pipeline that integrates Wazuh (SIEM/XDR), Shuffle (SOAR), and TheHive (Case Management). By automating threat enrichment via the VirusTotal API, this project demonstrates how to reduce Mean Time to Respond (MTTR) and eliminate manual triage steps in a modern Security Operations Center.

### Skills Learned

- SOC Automation & Orchestration: Designing end-to-end pipelines that connect detection engines to incident response platforms.
- API Integration & Engineering: Authenticating and routing structured JSON payloads between security tools and resolving script-level integration errors.
- Threat Enrichment: Leveraging third-party intelligence (VirusTotal) to automatically score and categorize alerts based on malicious reputation.
- Endpoint Telemetry Optimization: Configuring Sysmon to capture high-fidelity logs (process creation, network connections) for deep visibility.
- Incident Lifecycle Management: Documenting timelines, tracking IOCs, and coordinating remediation tasks within a professional case management framework.

### Tools Used

- Endpoint: Windows 10 generates telemetry via Sysmon.
- Detection: Wazuh monitors logs and triggers an alert for malicious activity (e.g., Mimikatz).
- Orchestration: Shuffle SOAR receives the alert, parses the SHA256 hash, and queries VirusTotal.
- Response: TheHive automatically creates an investigation case enriched with the threat intelligence score.

### Project Documentation & Analysis
For a deep dive into the technical methodology, API configuration logic, and step-by-step investigation screenshots, please refer to the full project report below:

<a href="https://docs.google.com/document/d/1GSSS90L9bwujQ0fh4XLCILc6rUBPxdk3IbNLLacZvjU/edit?usp=sharing">
    <img src="https://img.shields.io/badge/View_Full_Report-Click_Here-blue?style=for-the-badge&logo=googledocs&logoColor=white" />
</a>
