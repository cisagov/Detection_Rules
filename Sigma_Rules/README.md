# Sigma Rules #
This repo provides a collection of Sigma detection rules for SIEM/EDR platforms to identify malicious or suspicious activity and potential threats. Network defenders reviewing this repo should evaluate the rules and modify as needed to align with their organization’s environment and specific hunt objectives. These rules support threat detection, threat hunting, incident response, and related cybersecurity activities. You may use a local Sigma installation or an online converter of your choice to convert the rules. 

## Description ##
CISA began developing Sigma rules in 2023 in response to industry demand. Because validating traditional Sigma rules requires access to customer SIEM environments and this access is often limited or unavailable, CISA developed and adopted a customized Sigma rule template. This template enables CISA to publish SIEM-agnostic rules, maximizing their accessibility, distribution, and use across diverse customer environments. 

This custom Sigma template is unique to CISA and is not used anywhere else in the industry. Modify the rules and queries as needed to align with your organization's environment and specific hunt objectives. You may use a local Sigma installation or an online converter of your choice to convert the rules.  Ensure your EDR/SIEM instance has enough memory to run these AND/OR condition-based queries. 

These rules have been validated using the following Sigma rule conversation tools: 
  - Web based: [sigconverter.io](https://sigconverter.io/)
  - Local based: [sigma-cli](https://github.com/SigmaHQ/sigma-cli)

Do not edit "log source-product:" unless you are editing the rule to meet specific logsources/fields and know your environment.

# Template #
CISA uses the following custom template for Sigma rules: 
## CISA THREAT HUNTING ## 

  ############ README ############### 

## Edit rules and queries as needed for your hunt and based on your environment. 

## Ensure your EDR/SIEM instance has enough memory to run these AND/OR condition-based queries. May take longer to run than conventional Sigma rule query.  

## Do not edit "logsource-product:" unless you are editing this rule to meet specific logsources/fields and know your environment. 

## TLP GREEN + Please use local installation of Sigma to convert this rule. 

## TLP CLEAR may convert rules using online converter of choice. 

                            ################################### 

  

title: #Purpose of Rule (short) 

incident: #identifyingnumber 

tlp: CLEAR 

id: #Each rule must have a unique assigned UUID https://www.uuidgenerator.net/version4  

status: #stable/test/experimental/deprecated 

description: #Longer description here for the purpose of the rule. Note what the rule is catching or identifying - malware samples or threat actor activity (network, command line, etc). In some cases, multiple rules need to be written to identify various types of activities, like network, event, or files. 

references: 

    - #Put references here you used where you got IOCs from, can be MAR or OSINT links. 

author: CISA  

date: 2023-11-21 

modified: 2026-10-08 

tags:  

    - attack.execution 

    - attack.t1129 

    - detection.emerging-threats 

    - cve.xxxx.xxxxx 

    - target.citrix 

    - malware.sliver 

    # Use this section to add MITRE ATT&CK TTPs 

    # Use this section to add malware type, malware name, malware family 

    # Use this section to add Threat Actor name(s) 

logsource: 

    product: cisa 

detection: 

    keywords: 

        - 'list' 

        - 'IOCs' 

        - 'keywords' 

        - 'that will' 

        - 'show up' 

        - 'in logs/raw logs' 

        - 'all keywords listed under section "keyword" use OR operator' 

        - 'certutil -encode p.7z.001 p.7z.001.txt' 

    keywords_1: 

        - 'formatting for "keywords_1"' 

    keywords_2: 

        - 'through' 

    keywords_3: 

        - '"keywrds_4" uses' 

    keywords_4: 

        - 'AND operator'                      

     

    condition: keywords or keywords_1 and keywords_2 and keywords_3 and keywords_4 

  

falsepositives: 

    - Rate of FP low-moderate with some strings. 

        #Edit this section as required. Especially first line to match your case. 

        #Rate: low, low-moderate, moderate, moderate-high, high. 

    - Use this rule in an infected environment/logs. 

    - Analyst may need to make adjustments to the query as required. 

  

level: #low/medium/high/critical 
