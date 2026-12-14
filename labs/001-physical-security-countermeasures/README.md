# Lab 001: Physical security countermeasures

![Cover: four physical security controls around a server](images/cover.png)

| | |
| --- | --- |
| **Type** | Guided CompTIA training lab in a simulated office |
| **Focus** | Physical access control, surveillance, deterrence, accountability |
| **Result** | 4 of 4 tasks completed, score 100% |
| **Date** | December 2026 |
| **Video** | [YouTube channel](https://www.youtube.com/@Baktrust_tech) (English, with English and German subtitles) |

## Summary

Firewalls and endpoint protection do not help much if a stranger can walk up to the server. In this lab I added four physical controls to a simulated office: smart card readers, IP cameras, a restricted area sign and a visitor log. Each one covers a gap that the others leave open.

## 1. Objective

Protect the network room of a small office from unauthorised physical access, and make sure that every visit can be traced afterwards.

## 2. Scenario

The office has a reception, work areas and a room with network equipment. At the start, nothing stops a person who enters the building from reaching that room.

![Floor plan: an unauthorised person walks from the entrance to the network room](images/threat-unauthorised-access.png)

*The floor plan is a simplified drawing made for this project. It is not the layout of the training lab.*

## 3. Threats

| Threat | Example | Possible impact |
| --- | --- | --- |
| Unauthorised entry | A stranger walks in through an open door | Theft, sabotage, data loss |
| Tailgating | Someone follows an employee through a secured door | The access control is bypassed |
| Rogue hardware | An unknown device is plugged into the network ([MITRE ATT&CK T1200](https://attack.mitre.org/techniques/T1200/)) | A hidden way into the network |
| Missing records | Nobody knows who was in the building | Incidents cannot be reconstructed |

## 4. Controls

### Control 1: Smart card access control

Two card readers: one at the main entrance and one at the network room.

![Two smart card readers, at the main entrance and at the network room](images/control-1-smart-card-readers.png)

- **Type:** preventive
- **Why it helps:** only people with the right permission get in. A lost card can be blocked without changing a lock.
- **What it does not solve:** tailgating, and shared or stolen cards that nobody has reported.

### Control 2: IP camera surveillance

![Cameras cover the way from the entrance to the network room](images/control-2-ip-cameras.png)

- **Type:** detective, and to some extent deterrent
- **Why it helps:** activity near critical areas becomes visible and can be checked after an incident.
- **What it does not solve:** a camera does not stop anyone. Cameras are also network devices, so they need strong passwords, updates and ideally their own network segment.

### Control 3: Restricted area sign

![A restricted area sign at the network room](images/control-3-restricted-area-sign.png)

- **Type:** directive and deterrent
- **Why it helps:** nobody can say they did not know. Employees also find it easier to speak to a person in the wrong place.
- **What it does not solve:** a sign does not stop someone who has already decided to go in.

### Control 4: Visitor log

![Example of a visitor log with time in, name, reason and time out](images/control-4-visitor-log.png)

*The entries are invented examples.*

- **Type:** detective and administrative
- **Why it helps:** it records who was there, when and why. That makes investigations possible.
- **What it does not solve:** it depends on people filling it in correctly and checking identities.

## 5. Why the combination matters

![Four controls around the protected network room](images/layered-defence.png)

| Question | Card reader | Camera | Sign | Visitor log |
| --- | :---: | :---: | :---: | :---: |
| Does it stop the person? | Yes | No | No | No |
| Does it discourage the person? | Yes | Yes | Yes | Partly |
| Does it record what happened? | Yes | Yes | No | Yes |
| Does it cover visitors without a card? | No | Yes | Yes | Yes |

No single column has a "Yes" in every row. This is the idea of defence in depth: if one control fails, another one still works.

## 6. Result

All four required tasks were completed. The lab was passed with **4 of 4 tasks (100%)**.

## 7. What this means for a SOC analyst

> These are ideas for real environments. They were **not** part of this lab, and I did not build them here.

| Data source | What could be worth an alert |
| --- | --- |
| Card reader | Several denied attempts at the network room in a short time |
| Card reader | Access outside working hours |
| Card reader and login data | A local login by a person whose card was never used that day |
| Camera system | A camera near a critical area goes offline |
| Visitor log | A visitor without a recorded exit at the end of the day |

Physical logs become most useful when they are compared with technical logs on the same timeline. That requires correct clocks on all systems.

## 8. Related standards

This is my own mapping for orientation. It is not a statement of compliance.

| Control | NIST SP 800-53 Rev. 5 | ISO/IEC 27001:2022 Annex A |
| --- | --- | --- |
| Smart card access | PE-2, PE-3 | 7.2 |
| IP cameras | PE-6 | 7.4 |
| Restricted area sign | PE-3 (supporting) | 7.1, 7.3 (supporting) |
| Visitor log | PE-8 | 7.2 |

- **BSI IT-Grundschutz:** modules INF.1 (building), INF.2 (data centre and server room) and INF.5 (room or cabinet for technical infrastructure)
- **CompTIA Security+ SY0-701:** objective 1.2, physical security

## 9. Notes for Germany

Cameras, card readers and visitor logs process personal data. These points are for orientation and are not legal advice:

- The GDPR applies. A company needs a clear purpose, a legal basis, a notice for the people affected and a deletion period. [Section 4 BDSG](https://www.gesetze-im-internet.de/bdsg_2018/__4.html) contains rules for video surveillance of publicly accessible areas. For private companies, the assessment is mainly based on Article 6(1)(f) GDPR.
- If there is a works council, it has a say in technical systems that can monitor employees ([Section 87(1) no. 6 BetrVG](https://www.gesetze-im-internet.de/betrvg/__87.html)).
- A visitor log should not be open on the reception desk where the next visitor can read it.

## 10. Lessons learned

1. Security starts at the door. Physical access can bypass many technical controls.
2. Preventing, deterring and recording are different jobs. One device rarely does all three.
3. The position of a control matters as much as the control itself.
4. Every control creates data, and data needs protection too.

## 11. References

- [NIST SP 800-53 Rev. 5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf), control family PE
- [MITRE ATT&CK T1200, Hardware Additions](https://attack.mitre.org/techniques/T1200/)
- [BSI IT-Grundschutz](https://www.bsi.bund.de/grundschutz)
- [BDSG Section 4](https://www.gesetze-im-internet.de/bdsg_2018/__4.html) and [BetrVG Section 87](https://www.gesetze-im-internet.de/betrvg/__87.html)

---

*This was a guided training lab. All diagrams were made for this project. No CompTIA screens, texts or solution steps are shown. CompTIA and Security+ are trademarks of CompTIA, Inc. This project is not affiliated with or endorsed by CompTIA.*

[Back to all labs](../../README.md)
