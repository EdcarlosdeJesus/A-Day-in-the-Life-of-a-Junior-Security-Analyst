
# A Day in the Life of a Junior Security Analyst

## Overview

This project documents a hands-on SOC investigation based on a typical workflow performed by a **Junior Security Analyst (SOC Tier 1)**.

The laboratory simulates the beginning of a security analyst's shift, where incoming alerts are reviewed, suspicious activity is investigated, incidents are escalated, and appropriate containment actions are performed.

The investigation focused on identifying a malicious IP address, analyzing authentication activity, escalating the incident, and blocking the malicious source at the firewall.

---

## Scenario

At the beginning of the shift, the security analyst reviews the available tickets and alerts to determine whether any suspicious activity requires investigation.

During the review, an alert associated with a potentially malicious IP address was identified.

The investigation followed a basic SOC workflow:

```text
Alert
 ↓
Identify Malicious IP
 ↓
Analyze Authentication Activity
 ↓
Declare Minor Incident
 ↓
Escalate to SOC Team Lead
 ↓
Block Malicious IP
 ↓
Containment
```

---

## Investigation

### 1. Alert Review

The first step was reviewing the available security alerts and tickets.

The objective was to identify suspicious authentication activity and determine whether any event required further investigation.

![Alert Review](https://github.com/user-attachments/assets/6a0b30bc-761d-4934-bc85-c033aecf1062)

---

## 2. Malicious IP Identification

During the alert investigation, a malicious source IP address was identified.

### Malicious IP

```text
221.181.185.159
```

![Malicious IP Identification](https://github.com/user-attachments/assets/c782407d-1ff2-4297-a699-bc9506953aa7)

The IP address was associated with suspicious authentication activity.

A security analyst can use threat intelligence and IP reputation services to gather additional context about suspicious addresses.

Common resources include:

- AbuseIPDB
- Cisco Talos Intelligence
- VirusTotal
- Other threat intelligence platforms

---

## 3. Authentication Analysis

The alert contained both failed and successful authentication attempts originating from the malicious IP.

A failed authentication attempt by itself may not necessarily indicate a security incident.

However, the successful authentication from the same suspicious IP significantly increased the risk associated with the event.

The investigation therefore treated the activity as a **minor security incident** requiring escalation.

### Key Observation

```text
Source IP:
221.181.185.159

Activity:
Authentication attempt

Important Finding:
Successful authentication from the malicious IP
```

This demonstrates an important SOC principle:

> A successful authentication from a known malicious or suspicious source requires greater attention than an isolated failed login attempt.

---

## 4. Incident Escalation

After determining that the event required further investigation, the incident was escalated to the appropriate security team.

### Escalated To

```text
SOC Team Lead
```

![Incident Escalation](https://github.com/user-attachments/assets/294b27fd-612f-4317-af58-3552656c8283)

![Event Escalation](https://github.com/user-attachments/assets/fc1a8f6c-8549-4503-a2c2-88f1b6af6207)

Escalation is an important part of a SOC Tier 1 workflow.

A junior analyst should recognize when an alert exceeds the scope of initial triage and requires additional investigation or authorization.

---

## 5. Threat Intelligence

Threat intelligence can provide additional context when investigating suspicious IP addresses.

For this type of investigation, an analyst may check:

- IP reputation
- Geographic information
- Previous abuse reports
- Known malicious activity
- Associated infrastructure
- Historical observations

Examples of publicly available resources include:

**AbuseIPDB**

Used to investigate reports and reputation associated with IP addresses.

**Cisco Talos Intelligence**

Provides reputation and threat intelligence information for IP addresses and other indicators.

Threat intelligence should be used as supporting evidence rather than as the only factor when determining whether an alert is malicious.

---

## 6. Firewall Blocking

After receiving authorization to block the malicious IP address, the containment action was performed at the firewall.

### Blocked IP

```text
221.181.185.159
```

![Firewall Block](https://github.com/user-attachments/assets/8167740a-fabd-45c2-9a95-f9a7522d6cd4)

The firewall rule prevented further communication from the identified malicious source.

This represents the **containment phase** of the incident response process.

---

## Incident Timeline

| Stage | Activity |
|---|---|
| 1 | Security alerts reviewed |
| 2 | Malicious IP identified |
| 3 | Authentication activity analyzed |
| 4 | Successful authentication detected |
| 5 | Minor incident declared |
| 6 | Event escalated to SOC Team Lead |
| 7 | Malicious IP blocking authorized |
| 8 | Firewall block implemented |

---

## Indicators of Compromise

### Malicious IP Address

```text
221.181.185.159
```

### Indicator Type

```text
IPv4 Address
```

### Observed Activity

```text
Suspicious authentication activity
```

### Security Action

```text
Firewall block
```

---

## SOC Workflow Demonstrated

This laboratory demonstrates the following SOC activities:

- Alert monitoring
- Initial alert triage
- Authentication event analysis
- Malicious IP identification
- Threat intelligence lookup
- Incident classification
- Incident escalation
- Firewall containment
- IOC identification
- Basic incident response

---

## Analyst Decision Process

The investigation can be summarized using the following decision flow:

```text
Security Alert
      ↓
Is the source suspicious?
      ↓
     YES
      ↓
Investigate authentication activity
      ↓
Successful authentication detected?
      ↓
     YES
      ↓
Declare minor incident
      ↓
Escalate to SOC Team Lead
      ↓
Obtain authorization
      ↓
Block malicious IP
      ↓
Containment
```

---

## MITRE ATT&CK Considerations

The observed authentication activity may be relevant to techniques involving valid accounts and external remote services, depending on the exact authentication mechanism involved in the laboratory.

The activity should be mapped to MITRE ATT&CK only when the underlying behavior and authentication method are sufficiently confirmed.

Potential areas for further validation include:

| Observed Activity | MITRE ATT&CK |
|---|---|
| Successful authentication from suspicious source | T1078 — Valid Accounts *(to be validated)* |
| External authentication activity | T1133 — External Remote Services *(to be validated)* |

> MITRE ATT&CK mappings should be validated against the exact evidence available in the environment rather than inferred solely from the alert.

---

## Skills Practiced

This laboratory helped reinforce practical skills related to:

- SOC Tier 1 operations
- Security alert triage
- Authentication analysis
- IOC identification
- IP reputation analysis
- Threat intelligence
- Incident escalation
- Firewall rule implementation
- Incident containment
- Basic incident response
- Security event analysis

---

## Key Lessons Learned

One of the main lessons from this laboratory is that **not every alert should immediately be treated as a confirmed incident**.

The analyst must evaluate the available evidence and determine the appropriate response.

In this scenario:

```text
Failed Authentication
        ↓
Potentially suspicious
        ↓
Successful Authentication
        ↓
Higher Risk
        ↓
Escalation
        ↓
Containment
```

The laboratory also demonstrates the importance of knowing when to escalate an event rather than attempting to resolve every situation independently.

For a Junior SOC Analyst, recognizing the limits of their authorization and escalation path is an important operational skill.

---

## Evidence

The following evidence was collected during the investigation:

- Initial security alert
   <img src="https://github.com/user-attachments/assets/6a0b30bc-761d-4934-bc85-c033aecf1062 " width="500"/>
  
- Malicious IP identification
 <img src="https://github.com/user-attachments/assets/c782407d-1ff2-4297-a699-bc9506953aa7" width="500"/>
 
- Authentication activity
<img src="https://github.com/user-attachments/assets/294b27fd-612f-4317-af58-3552656c8283" width="500"/>
<img src="https://github.com/user-attachments/assets/fc1a8f6c-8549-4503-a2c2-88f1b6af6207" width="500"/>

- Firewall blocking action
<img src="https://github.com/user-attachments/assets/8167740a-fabd-45c2-9a95-f9a7522d6cd4" width="500"/>

Screenshots are included throughout the investigation to document the analyst's actions and findings.

---

## Conclusion

This laboratory simulated a basic **SOC Tier 1 incident investigation**, beginning with alert review and ending with containment.

The investigation identified the malicious IP address **221.181.185.159**, confirmed suspicious authentication activity, escalated the incident to the **SOC Team Lead**, and implemented a firewall block to contain the threat.

Although simple, the exercise demonstrates the fundamental workflow expected from a Junior Security Analyst:

**Monitor → Triage → Investigate → Escalate → Contain**

This lab strengthened my practical understanding of **security alert triage, IOC identification, authentication analysis, incident escalation, threat intelligence, and basic incident response procedures**.

---

## Lab Information

**Lab:** A Day in the Life of a Junior Security Analyst  
**Role:** Junior / Associate Security Analyst  
**Focus:** SOC Tier 1  
**Primary Activities:** Alert Triage, Investigation, Escalation and Containment  
**Primary IOC:** `221.181.185.159`


---

And so, we carried out our first lab—simple, yet highly illuminating—covering the basics of a day in the life of a SOC Analyst 1.
 
<img src="https://github.com/user-attachments/assets/453f1952-3826-4aab-abc3-441d6a76874a" width="500"/>



