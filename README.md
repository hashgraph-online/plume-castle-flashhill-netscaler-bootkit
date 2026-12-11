# CVE-2026-56164: Microsoft SharePoint missing-authentication flaw

**Product:** SharePoint Server Subscription Edition, 2019 and 2016
**Fix:** Apply the July 2026 security update: Subscription Edition build 16.0.19725.20434 or later, 2019 build 16.0.10417.20175 or later, 2016 build 16.0.5561.1001 or later
**Full writeup:** [FLASHHILL NetScaler bootkit and SharePoint CVE-2026-56164 key theft](https://hol.org/blog/plume-castle-flashhill-netscaler-bootkit) on hol.org

This is a defensive companion to the HOL writeup. It covers exposure checks, remediation and post-incident review. It contains no exploit code.

## Summary

CVE-2026-56164 is a missing-authentication vulnerability affecting SharePoint Server Subscription Edition, 2019 and 2016. PLUME CASTLE exploited it as a zero-day in May 2026 to return to previously compromised SharePoint servers, including servers that had recently been patched. Microsoft fixed the flaw in the July 2026 security update, and CISA added it to the Known Exploited Vulnerabilities catalog on July 14, 2026.

The post also describes stolen ASP.NET cryptographic keys used to regain access after patching, and FLASHHILL, a NetScaler bootkit that survives firmware upgrades and configuration resets. Patching alone does not establish that a previously compromised environment is clean.

## Are you exposed?

Check every SharePoint farm node against the fixed builds:

- Subscription Edition: 16.0.19725.20434 or later
- 2019: 16.0.10417.20175 or later
- 2016: 16.0.5561.1001 or later

The post warns that a single unpatched node keeps the affected path open for the whole farm. Review whether SharePoint or StoreFront systems may have had stolen ASP.NET keys, and whether associated NetScaler appliances may have been compromised.

For NetScaler, read `/nsconfig/ns.conf`, archived backups and high-availability sync logs for unexpected Content Switching or authentication policies keyed to headers such as `Sec-Fetch-VpnAuth` or `Sec-Fetch-Vpnmfa`. Compare `/flash/boot/loader` and other named files against a known-good appliance or vendor image. A NetScaler Console IoC scan can help, but a result of "No Compromise Detected" does not prove the appliance is clean.

## Fix

Apply the July 2026 SharePoint security update to every farm node. If key theft is suspected, the post says to patch, remove rogue assemblies, then rotate ASP.NET MachineKey values twice across every clustered node.

A suspect NetScaler must be rebuilt, not cleaned in place. Preserve evidence first. The post describes redeploying virtual appliances from trusted media, factory-resetting SDX hosts, and involving NetScaler Support for physical MPX hardware. Halt high-availability sync during the rebuild, and review configuration backups before restoring them.

See [MITIGATION.md](MITIGATION.md) and [DETECTION.md](DETECTION.md).

## HOL Guard

HOL Guard is free and open source. It watches what AI coding tools and local processes do on the machine where the work happens. For this response, risky agent steps such as changing SharePoint update levels, rotating keys, modifying appliance configuration, or running rebuild and deployment actions can be held for your approval instead of running silently.

- Install: https://hol.org/guard/install (macOS 13 or later on Apple silicon, Windows x64, Linux x86_64, plus a one-command terminal install)
- After install, `hol-guard doctor` confirms the daemon is running and the intercept layer is active.

## Sources

- HOL: https://hol.org/blog/plume-castle-flashhill-netscaler-bootkit
- Microsoft Security Response Center, CVE-2026-56164: https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2026-56164
- CISA Known Exploited Vulnerabilities catalog: https://www.cisa.gov/known-exploited-vulnerabilities-catalog