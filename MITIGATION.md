# CVE-2026-56164 mitigation

1. Apply the July 2026 SharePoint security update to every farm node. The fixed builds are Subscription Edition 16.0.19725.20434 or later, 2019 16.0.10417.20175 or later, and 2016 16.0.5561.1001 or later. A single unpatched node keeps the affected path open for the farm.
2. If ASP.NET key theft is suspected, patch and remove rogue assemblies, then rotate ASP.NET MachineKey values twice across every clustered node. The post says this invalidates forged VIEWSTATE payloads and authentication tokens made with stolen keys.
3. Treat a suspect NetScaler as compromised even if it has been upgraded or fully reset. Preserve evidence, then rebuild it from trusted media or use the platform-specific remediation described in the post. Halt high-availability sync during the rebuild.
4. Review appliance configuration backups before restoring them, since the policies described in the post can return with a restored backup.

Writeup: https://hol.org/blog/plume-castle-flashhill-netscaler-bootkit