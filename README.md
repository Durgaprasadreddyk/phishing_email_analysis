# phishing_email_analysis


## Project Overview

This project demonstrates the investigation of a phishing email collected from a public phishing dataset.

The objective was to analyze the email header, verify email authentication mechanisms, identify phishing indicators, extract Indicators of Compromise (IOCs), and provide a final security assessment following a SOC Analyst workflow.


## Objectives

- Analyze email headers
- Verify SPF, DKIM, and DMARC
- Investigate sender infrastructure
- Analyze embedded URLs
- Extract Indicators of Compromise (IOCs)
- Perform reputation checks using VirusTotal
- Map findings to MITRE ATT&CK
- Produce a final phishing assessment


## Tools Used

- Sublime Text
- VirusTotal
- WHOIS Lookup
- Email Header Analyzer
- GitHub
- pishtool



## Email Summary

Subject    Re: Your chance to receive a FREE Dewalt EXTREME Drill 
From       fkcra@hotprodhau.com 
Reply-To   newsletter@hotprodhau.com 
Return-Path indsl@gyqqo.com 
Sender IP   103.167.154.112 
Classification   Likely Phishing 




## Authentication Results

Check   Result 
SPF     None 
DKIM    Neutral 
DMARC   None 
SCL     5 


## Technical Findings

### Sender Domain

The sender used the domain:

hotprodhau.com

which is unrelated to the DeWalt brand.

---

### Return Path

Return-Path:

gyqqo.com

This differs from the visible sender and is considered suspicious.

---

### URL Analysis

The email contains shortened URLs:

https://t.co/Qi5RlxsmF5

URL shorteners conceal the final destination and are frequently abused in phishing campaigns.

---

### VirusTotal

VirusTotal reported:

• Domain: 0/91 detections
• IP Address: 0/91 detections

Although neither indicator was flagged, reputation alone does not determine legitimacy.

IOC Type	Value
Subject	Re:         Your chance to receive a FREE DeWalt EXTREME Drill
Sender Email	      fkcra@hotprodhau.com
Reply-To	          newsletter@hotprodhau.com
Return-Path	        indsl@gyqqo.com
Sender Domain	      hotprodhau.com
Return-Path Domain	gyqqo.com
Sender IP	          103.167.154.112
Embedded URL	      https://t.co/Qi5RlxsmF5

## MITRE ATT&CK

Phishing (T1566): The overall attack where the hacker sends fake emails to trick targets into taking action.

Spearphishing Link (T1566.002): The specific method used, where the email contains a fake or dangerous web link instead of an attached file.

User Execution - Malicious Link (T1204.001): The step where the victim actually clicks the link, allowing the attack to move forward.

Input Capture - Web Portal (T1056.003): The fake login page the victim lands on to steal their passwords or usernames.

Drive-by Compromise (T1189): A page that automatically downloads and runs harmful code on the victim's computer as soon as the link opens.



## Final Verdict

The analyzed email was classified as **Likely Phishing** based on the following observations:

- Brand impersonation
- Missing SPF
- Missing DMARC
- Suspicious sender infrastructure
- Return-Path mismatch
- Shortened URLs
- Social engineering lure (FREE DeWalt Drill)

Although VirusTotal did not report the IP address or domains as malicious, the combination of technical and behavioral indicators strongly suggests that the email is a phishing attempt.




 for more phishing email sample go for the below repo 
 https://github.com/rf-peixoto/phishing_pot/blob/main/email/sample-10.eml
