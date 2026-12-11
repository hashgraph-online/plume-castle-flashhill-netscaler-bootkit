# CVE-2026-56164 detection notes

CISA added CVE-2026-56164 to its Known Exploited Vulnerabilities catalog on July 14, 2026. The HOL post describes exploitation by PLUME CASTLE and warns that patching does not establish that a previously compromised system is clean.

## What to review

- Confirm the fixed build on every SharePoint farm node: Subscription Edition 16.0.19725.20434 or later, 2019 16.0.10417.20175 or later, and 2016 16.0.5561.1001 or later.
- On NetScaler, review `/nsconfig/ns.conf`, archived backups and high-availability sync logs for unexpected Content Switching or authentication policies keyed to headers such as `Sec-Fetch-VpnAuth` or `Sec-Fetch-Vpnmfa`.
- Compare `/flash/boot/loader` and the other files named in the HOL post against a known-good appliance or vendor image. A NetScaler Console IoC scan can help, but a "No Compromise Detected" result does not prove an appliance is clean.
- On SharePoint and StoreFront, review Temporary ASP.NET Files and application roots for unexpected assemblies, including the shapes named in the post, and review `Global.asax`.
- Before restarting a suspect IIS host or recycling its application pools, capture a full memory dump of `w3wp.exe` and `wsmprovhost.exe`, as the post recommends, because COLDSTART lives in memory and a restart destroys evidence.
- If key theft is possible, review whether MachineKey values were rotated twice across all clustered nodes after patching and removing rogue assemblies.

Writeup: https://hol.org/blog/plume-castle-flashhill-netscaler-bootkit