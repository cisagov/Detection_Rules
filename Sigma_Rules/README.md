# Sigma Rules #
This repo provides a collection of Sigma detection rules for SIEM/EDR platforms to identify malicious or suspicious activity and potential threats. Network defenders reviewing this repo should evaluate the rules and modify as needed to align with their organization’s environment and specific hunt objectives. These rules support threat detection, threat hunting, incident response, and related cybersecurity activities. You may use a local Sigma installation or an online converter of your choice to convert the rules. 

## Description ##
CISA began developing Sigma rules in 2023 in response to industry demand. Because validating traditional Sigma rules requires access to customer SIEM environments and this access is often limited or unavailable, CISA developed and adopted a customized Sigma rule template. This template enables CISA to publish SIEM-agnostic rules, maximizing their accessibility, distribution, and use across diverse customer environments. 

This custom Sigma template is unique to CISA and is not used anywhere else in the industry. Modify the rules and queries as needed to align with your organization's environment and specific hunt objectives. You may use a local Sigma installation or an online converter of your choice to convert the rules.  Ensure your EDR/SIEM instance has enough memory to run these AND/OR condition-based queries. 

These rules have been validated using the following Sigma rule conversation tools: 
  - Web based: [sigconverter.io](https://sigconverter.io/)
  - Local based: [sigma-cli](https://github.com/SigmaHQ/sigma-cli)

Do not edit "log source-product:" unless you are editing the rule to meet specific logsources/fields and know your environment.
