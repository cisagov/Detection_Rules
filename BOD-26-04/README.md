# BOD-26-04: Prioritizing Security Updates Based on Risk  

BOD-26-04, Prioritizing Security Updates Based on Risk, requires Federal Civilian Executive Branch (FCEB) agencies to prioritize vulnerability remediation based on risk rather than treating vulnerabilities equally. Known exploited vulnerabilities are a frequent attack vector for malicious cyber actors, including those backed by nation-states that aim to compromise U.S. critical infrastructure to steal sensitive information, disrupt operations, and undermine national security. These vulnerabilities pose significant risk to agencies and the federal enterprise. 

For more information on BOD-26-04, visit https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk 

# Sigma Rules 

The Sigma rules in this repo are intended to help agencies perform forensic triage for the vulnerabilities that meet the remediation threshold in fewer than three days and require forensic triage to assess whether the system or network infrastructure have been impacted or compromised. For additional triage steps visit: https://www.cisa.gov/news-events/directives/bod-26-04-implementation-guidance-prioritizing-security-updates-based-risk.  

These rules do not address all vulnerabilities identified in the KEV, only the more severe vulnerabilities identified as a vulnerable asset being publicly exposed, the CVE is on CISA’s Known Exploited Vulnerabilities (KEV) Catalog, the adversary is able to automate all the steps necessary to exploit the vulnerability, and the adversary gains total control of the vulnerable asset after exploitation of the vulnerability.  
