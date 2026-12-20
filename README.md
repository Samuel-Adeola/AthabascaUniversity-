# Information security in AI-enabled manufacturing

A factory receives a digitally signed recipe for the wrong batch. The signature checks out. **What should stop the line from making the wrong product?**

This research review examines how manufacturers can verify who issued an instruction, whether it fits the job and who approved its release. It draws on industrial security guidance, published research and company disclosures. The scenarios illustrate design decisions. They do not represent a live deployment or measured plant performance.

## From a signed recipe to a production decision

```mermaid
flowchart TD
    A["Receive signed recipe"] --> B{"Trusted signer and valid signature?"}
    B -->|No| E["Hold for review"]
    B -->|Yes| C{"Matches approved order, material and machine?"}
    C -->|No| E
    C -->|Yes| D{"Required approval recorded?"}
    D -->|No| E
    D -->|Yes| F["Release recipe and log decision"]
```

*Conceptual workflow for a high-consequence change. AI monitoring can flag unusual activity for investigation. Engineering checks and authorization govern release.*

## What the incidents suggest testing

| Case | Operational problem | Question for a recovery exercise |
| --- | --- | --- |
| [Norsk Hydro](#71-norsk-hydro-2019) | Teams relied on manual procedures during recovery. | Which tasks can operators safely perform offline? |
| [Merck](#72-merck-and-notpetya-2017) | Disruption affected manufacturing, research and sales. | Which shared services could prevent several sites from fulfilling orders? |
| [Clorox](#73-clorox-2023) | Manual order processing reduced throughput. | How long will it take to clear the backlog and verify every order? |

**Worked example.** At 100 incoming orders per hour and manual capacity of 60, a four-hour outage leaves 160 orders waiting. After restoration, capacity of 120 per hour clears only 20 extra orders each hour. The backlog takes another **eight hours** to clear. These numbers are hypothetical.

## Navigate the report

- [1. Introduction](#1-introduction)
- [2. Sector Overview: The Connected Manufacturing Environment](#2-sector-overview-the-connected-manufacturing-environment)
- [3. Assets to Be Secured](#3-assets-to-be-secured)
- [4. Security Goals: Confidentiality, Integrity, Availability, and Accountability](#4-security-goals-confidentiality-integrity-availability-and-accountability)
- [5. Threat Landscape in AI-Enabled Manufacturing](#5-threat-landscape-in-ai-enabled-manufacturing)
- [6. Cryptographic Technologies and Supporting Security Controls](#6-cryptographic-technologies-and-supporting-security-controls)
- [7. Real-World Manufacturing Cyber Incidents](#7-real-world-manufacturing-cyber-incidents)
- [8. Discussion and Recommendations](#8-discussion-and-recommendations)
- [9. Conclusion](#9-conclusion)
- [References](#references)

---

**Defining Information Security for the Manufacturing Sector in the Era of Artificial Intelligence**

## Abstract

When a manufacturer receives a validly signed production recipe for the wrong product, the signature can verify its origin while the plant still produces a defective batch. This distinction between trustworthy communication and correct production decisions guides the report’s definition of information security in artificial intelligence (AI)–enabled manufacturing. Drawing on industrial security guidance, research and disclosures from Norsk Hydro, Merck and Clorox, the report compares controls by the failures they address, the disruption they can introduce and the assurance they provide during recovery. It examines how information technology (IT) and operational technology (OT) teams can combine identity controls, process validation and monitoring. For high-consequence changes, the analysis favours explicit authorization and independent engineering checks. AI monitoring merits wider use where plant trials demonstrate earlier detection at an acceptable cost in false alarms. The incidents also show why recovery exercises should measure the ability to complete valid orders alongside the restoration of individual systems.

## 1. Introduction

Manufacturing has changed considerably as organizations have adopted connected and increasingly intelligent technologies. Production equipment that once operated with limited external connectivity now works alongside enterprise applications, industrial networks, cloud platforms, sensors, robotics, remote-access technologies, and data analytics. This transformation is commonly discussed in terms of Industry 4.0 and the smart factory. Osterrieder, Budde, and Friedli identify several important elements of the smart factory, including cyber-physical systems, data handling, IT infrastructure, the Internet of Things (IoT), cloud manufacturing, digital transformation, and decision-making [1]. These developments offer manufacturers considerable opportunities to improve efficiency and innovation. At the same time, they have changed the nature of the systems and information that must be secured.

One of the most important changes is the growing convergence of information technology and operational technology. IT typically supports activities such as communication, identity management, finance, databases, and enterprise resource planning. OT has a different purpose because it monitors or controls equipment and physical processes. NIST describes OT as programmable systems and devices that interact with the physical environment by detecting or causing changes in physical processes and events [2]. Industrial control systems, programmable logic controllers (PLCs), distributed control systems, and supervisory control and data acquisition (SCADA) systems are examples.

The security implications of this convergence extend beyond creating more network connections. In a manufacturing environment, digital information can directly influence physical activity. Unauthorized access to a corporate database may expose confidential information, but unauthorized changes to an industrial controller, engineering file, or production parameter can affect equipment behavior or product quality. Research by Rahman and Shafae illustrates why cyberattacks in manufacturing need to be understood in relation to physical processes rather than only through conventional network indicators [3]. Consequently, information security in manufacturing is closely connected to reliability, operational resilience, and, in some environments, physical safety.

Artificial intelligence introduces another important consideration. Manufacturers increasingly use AI for machine vision, predictive maintenance, quality inspection, robotics, process optimization, forecasting, and decision support. Its value also extends to cybersecurity, where machine-learning techniques can help security teams interpret large amounts of network, endpoint, identity, and process information [4]. However, introducing AI also creates new security concerns. Training data may be manipulated, models may be attacked or stolen, and an organization may become dependent on automated decisions whose reliability is difficult to assess.

For this reason, AI needs to be considered from more than one security perspective. This report examines AI as an asset that requires protection, an additional attack surface, a capability available to adversaries, and a defensive capability available to manufacturers. Viewed in this broader context, information security in AI-enabled manufacturing involves protecting information, identities, industrial systems, AI assets, communications, and cyber-physical processes against unauthorized disclosure, alteration, disruption, and misuse while maintaining resilience, safety, and accountability. The central question is which decisions a manufacturer can safely automate when the cost of accepting a harmful command and the cost of rejecting a legitimate one are both substantial.

## 2. Sector Overview: The Connected Manufacturing Environment

Manufacturing includes automotive, aerospace, pharmaceuticals, chemicals, electronics, food production, metals, machinery, and consumer goods. Although their processes differ, digital transformation has created several common security concerns.

Today's factories depend on systems that exchange information across business and production environments. Manufacturing execution systems coordinate production activities, while enterprise resource planning systems connect manufacturing with functions such as procurement, finance, inventory, and logistics. Industrial control systems supervise physical processes: PLCs control machinery, engineering workstations configure equipment, and IIoT sensors continuously collect operational information. Cloud computing and remote-access technologies have further extended these connections to vendors, contractors, engineers, and other external parties.

As a result, Industry 4.0 security cannot be reduced to finding and fixing individual technical vulnerabilities. Manufacturing risk develops through relationships among assets, vulnerabilities, threats, business and operational consequences, and the controls used to manage them [5]. NIST's Manufacturing Profile takes a similar risk-based approach by adapting cybersecurity practices to the particular needs of manufacturing systems [6].

Industrial technology also has a long lifespan. Equipment may remain operational for many years, and some systems were designed before cybersecurity became a major engineering requirement. Others have limited processing resources, proprietary protocols, or patching constraints. A routine security change in an office environment may therefore be much harder to implement on a production floor.

Availability and safety also influence how security controls are implemented. NIST notes that OT environments have distinctive performance, reliability, and safety requirements [2]. If an office workstation is compromised, disconnecting or restarting it may be a reasonable response. The same action cannot automatically be applied to industrial equipment. An unplanned shutdown could interrupt production, damage equipment, or create unsafe conditions. Security decisions therefore need to take account of the physical process being protected. Consider a controller awaiting a vendor patch. Prompt installation shortens exposure but may interrupt a validated process. Restricting access until a scheduled outage preserves continuity but leaves the flaw reachable through permitted connections. I would defer installation only if engineers verify the restrictions, assign an owner and set a deadline. If the exposed path cannot be contained, operations should assess a controlled stop against the consequences of continued exposure [2].

AI adds further dependencies. Machine learning used for quality inspection or predictive maintenance relies on trustworthy data, models, software, and infrastructure, all of which become part of the security environment.

At the same time, AI can help security teams understand increasingly complex industrial environments. Research into AI-based cybersecurity identifies capabilities such as discovering patterns in large datasets, classifying attacks, adapting to changing conditions, and supporting predictive analysis [4]. Research on proactive cybersecurity also suggests that predictive techniques may help identify developing threats before they result in serious incidents [7]. These capabilities are valuable, but they should complement rather than replace established controls. In a production environment, an inaccurate automated response can have operational consequences, making human judgment and validation particularly important.

## 3. Assets to Be Secured

An effective security program begins by identifying what must be protected. In manufacturing, this extends beyond conventional information systems because digital assets increasingly influence physical production.

### 3.1 Intellectual Property and Business Information

Intellectual property is one of the most valuable forms of information many manufacturers hold. Product designs, computer-aided design (CAD) files, engineering drawings, formulas, source code, prototypes, research results, manufacturing techniques, and proprietary process knowledge may represent years of investment. If competitors or state-sponsored actors obtain this information, the consequences may continue long after the initial security incident. A stolen design or production process can weaken competitive advantage without requiring an attacker to disrupt a single production line.

Manufacturers also hold customer and employee records, financial data, supplier agreements, credentials, and strategic plans. These assets require classification, encryption, access restrictions, and monitoring.

Behavioral analytics provides an additional way to protect sensitive information. Consider an engineer whose account normally accesses a small number of project files during business hours. If that account suddenly downloads thousands of engineering documents or accesses repositories unrelated to the engineer's responsibilities, the activity may warrant investigation even if the account has valid credentials. This type of analysis can help uncover compromised accounts or insider activity. It does not, however, remove the need for sound authorization and least-privilege practices.

### 3.2 Production Data and Digital Engineering Assets

Production data have a different security significance because their accuracy may directly influence manufacturing outcomes. Machine configurations, process parameters, sensor readings, maintenance information, quality measurements, production schedules, manufacturing instructions, and digital models all contribute to operational decisions.

Toussaint, Krima, and Panetto identify data manipulation as an important Industry 4.0 security concern [8]. This is understandable because inaccurate data can produce incorrect physical outcomes. An attacker who changes a production parameter or quality record may cause an operator or automated system to act on false information. Similarly, unauthorized changes to engineering files could eventually affect a manufactured product's characteristics.

A machining example illustrates the difference between two forms of detection [3]. A fixed limit can identify excessive spindle speed immediately, yet miss a speed that is permissible for one material and inappropriate for another. A physics-based check can evaluate the relationship between speed, feed and load. Its advantage depends on an accurate process model. Where tooling changes frequently, engineers should validate the model after each change and retain independent machine limits.

### 3.3 OT, Identity, Supply-Chain, and AI Assets

Industrial assets such as PLCs, robots, SCADA systems, engineering workstations, IIoT devices, sensors, actuators, and safety systems are particularly important because they interact with physical production. Compromise of these systems can disrupt operations or alter equipment behaviour [3].

Identities are equally important. Administrator accounts, service accounts, device identities, digital certificates, and remote-access credentials can give attackers pathways into sensitive environments. In addition, manufacturers rarely operate independently. Software providers, equipment manufacturers, cloud providers, maintenance contractors, and logistics partners may all connect to critical business or industrial processes. Security therefore extends into the supply chain.

AI creates another category of assets. Training datasets, model parameters, algorithms, inference pipelines, APIs, and model outputs may contain valuable intellectual property or influence important operational decisions. These assets need appropriate access controls, integrity checks, provenance, monitoring, and lifecycle management.

AI therefore creates a security tradeoff: it may strengthen monitoring and detection, but its models and data also become valuable targets. Adoption expands both defensive capability and the asset base that must be secured.

## 4. Security Goals: Confidentiality, Integrity, Availability, and Accountability

Confidentiality, integrity, and availability remain central to manufacturing security, while accountability provides evidence of who or what performed important actions.

### 4.1 Confidentiality

Confidentiality concerns preventing disclosure of information to unauthorized parties. In manufacturing, this includes trade secrets, engineering designs, credentials, customer and employee information, supplier arrangements, and security configurations. Intellectual property loss can be especially damaging because the competitive impact may continue for years after an incident.

Controls such as encryption, identity and access management, data classification, network segmentation, and least privilege provide the foundation for confidentiality. Behavioral analytics can strengthen these controls by drawing attention to activity that is technically permitted but unusual. In other words, having permission to access information does not necessarily mean that every use of that permission is legitimate.

### 4.2 Integrity

Integrity is particularly important when information affects physical production. Unauthorized changes to PLC logic, firmware, robot instructions, design files, sensor values, or quality records could influence equipment operation or the characteristics of a finished product.

Several established security mechanisms support integrity. Cryptographic hashes can help identify changes to files, while digital signatures and code signing can provide assurance about the origin and authenticity of software or firmware. Configuration management, access controls, authenticated communications, and change-management processes are also important.

AI-assisted anomaly detection may add another layer by examining relationships among operational variables. An attacker may be able to make a manipulated value look individually plausible, but reproducing all of the relationships that normally exist across a physical process can be more difficult.

However, an important limitation remains. The AI system itself must be trustworthy. Anthi et al. demonstrated that adversarial examples can reduce the effectiveness of machine-learning cybersecurity defenses used in industrial control environments [9]. Protecting integrity therefore includes the training data, models, and inputs used by AI-based defenses, not just conventional production information.

### 4.3 Availability

Availability has an immediate connection to revenue and production. A manufacturer may have functioning machinery but still be unable to operate effectively if its ERP system, manufacturing execution system, identity services, industrial network, or other supporting technology is unavailable. Availability should therefore be considered in terms of maintaining business and production capabilities rather than simply keeping individual computers running.

Ransomware makes this requirement particularly visible. Manufacturers often have limited tolerance for extended downtime, which can increase the operational pressure created by an attack. ENISA's 2025 threat analysis identifies cybercrime as the main threat category affecting manufacturing in its observed dataset and documents ransomware-related business-continuity disruption [10].

Resilience requires segmentation, redundancy, protected backups, recovery procedures, and tested manual alternatives so critical activities can continue or be restored after compromise.

Machine-learning analysis may contribute by detecting unusual equipment or network behavior before a developing attack produces a wider outage. However, automated containment requires caution. Isolating a critical industrial device because an algorithm incorrectly classifies its behavior could itself disrupt production. The response to a security alert therefore needs to reflect operational context.

### 4.4 Accountability

Accountability allows an organization to establish who or what performed a security-relevant action. A manufacturer should be able to determine who accessed an engineering workstation, changed a production configuration, modified PLC logic, approved software, or initiated remote maintenance.

Authentication, privileged-access management, logging, timestamps, digital signatures, and protected audit records all contribute to accountability. AI-assisted event correlation may make these records more useful by connecting information from identity systems, endpoints, networks, cloud platforms, and OT environments.

AI also raises new accountability questions. If an automated system recommends or initiates an action, responsibility does not disappear simply because an algorithm was involved. Organizations still need to know who approved the model, what information influenced the decision, and who is responsible for the resulting action. NIST's AI Risk Management Framework emphasizes characteristics such as accountability, transparency, security, and resilience in trustworthy AI [11]. For manufacturing organizations, this means that significant AI-assisted security decisions should remain auditable and subject to clear human responsibility.

## 5. Threat Landscape in AI-Enabled Manufacturing

Manufacturing presents an attractive target because it combines valuable intellectual property, complex supply chains, legacy industrial systems, and potentially high financial losses when production is interrupted. Rahman, Wuest, and Shafae show that attacks against manufacturing can range from information theft and espionage to attempts to sabotage physical products and assets [12].

Threat actors include financially motivated criminals, nation-state or state-aligned groups, insiders, hacktivists, and compromised third parties. Their goals range from ransom and information theft to strategic intelligence, persistent access, disruption, and publicity.

Attackers have several possible entry points. Phishing, stolen passwords, exposed remote-access services, unpatched vulnerabilities, malware, removable media, insecure configurations, compromised suppliers, and weaknesses in industrial protocols can all provide access. IT/OT convergence makes these risks more difficult to contain. An attacker does not necessarily have to compromise a PLC to interrupt manufacturing. Disruption of identity services, ERP, scheduling, logistics, or other business systems may be enough to affect production.

### 5.1 AI-Enabled Threats

AI can increase the speed, scale, and sophistication of some attack activities, although its actual value depends on the attacker, the target, and the stage of the attack. Generative AI can help create convincing phishing messages, translate social-engineering content, summarize stolen information, or assist with reconnaissance. Analytical tools may also reduce the effort involved in parts of vulnerability analysis.

A different set of threats is directed at AI systems themselves. Attackers may attempt to poison training data, evade models, create adversarial inputs, or steal valuable models. The findings of Anthi et al. are important in this respect because they show that machine-learning security mechanisms can themselves be deliberately manipulated [9]. Manufacturers should therefore avoid treating an AI-generated security assessment as unquestionable simply because it was produced by an advanced model.

### 5.2 AI as a Defensive Capability

AI is useful to defenders because manufacturers collect more telemetry from endpoints, identities, networks, cloud applications, industrial controllers, and sensors than analysts can reasonably examine manually.

Machine-learning techniques can assist with network anomaly detection, user and entity behavior analytics, malware classification, alert correlation, vulnerability prioritization, threat-intelligence analysis, and detection of unusual physical-process behavior [4, 7]. Used appropriately, these capabilities can help analysts focus on events that deserve closer investigation.

A useful comparison is an unauthorized recipe change during a product changeover. An explicit rule can reject writes from an unapproved workstation and give the operator a precise reason. A learned detector may recognize unusual timing or a sequence of changes from an approved workstation that the rule permits. Yet legitimate changeovers also produce unfamiliar patterns, and research on industrial machine learning identifies risks to the detector itself [4, 9].

The plant should run both approaches on the same recorded shifts, including maintenance and changeovers. At a fixed limit on false alerts per shift, compare missed high-consequence events and time to detection. If the model only duplicates existing alerts, its maintenance cost is difficult to justify. If it consistently identifies additional events early enough for intervention, use it to prioritize review. Independent safety systems should retain their established protective functions [2, 11].

## 6. Cryptographic Technologies and Supporting Security Controls

Cryptography supports confidentiality, integrity, authentication, and accountability, but manufacturing deployments must accommodate legacy equipment, resource-constrained devices, performance requirements, and long system lifecycles.

### 6.1 Encryption

Symmetric encryption is efficient for protecting large amounts of information because it uses the same secret key for encryption and decryption. The Advanced Encryption Standard (AES), for example, can be used to protect engineering files, databases, backups, and other sensitive information. Encryption at rest helps reduce the consequences of unauthorized access to stored information, while encryption in transit protects information as it moves across networks.

Encryption is not sufficient by itself. A compromised authorized account or application may legitimately decrypt protected information, so access control, endpoint protection, identity security, and monitoring remain necessary.

### 6.2 Public-Key Cryptography, PKI, and TLS

Public-key cryptography supports functions such as authentication, digital signatures, and secure key establishment. Public-key infrastructure (PKI) combines certificates, certificate authorities, policies, and key-management processes to establish trust between users, applications, servers, and devices.

This capability becomes increasingly useful as manufacturers deploy larger numbers of connected IIoT devices. Digital certificates can help verify machine identities, and mutual authentication can reduce the likelihood that an unauthorized system will successfully impersonate legitimate industrial equipment.

Consider a gateway that retrieves recipes from a central service. In a certificate-based TLS 1.3 session with server authentication, the gateway verifies the service’s identity. The service still needs a way to identify the gateway. Mutual TLS adds client certificate authentication, allowing the service to distinguish individual gateways when each holds a unique credential [18].

For a managed fleet with reliable certificate renewal, I would use mutual TLS and map each gateway identity to its permitted production lines. For legacy devices behind a shared gateway, the service can authenticate the gateway but cannot infer which downstream device originated a request. The plant must control and monitor that local connection separately. Before deployment, engineers should test certificate expiry and replacement during a simulated service interruption. A failed renewal could otherwise interrupt an entire line [2, 18].

### 6.3 Hashing, Digital Signatures, and Code Signing

A digest can reveal whether a firmware package differs from a trusted reference. If the package and reference arrive through the same untrusted channel, the comparison offers little assurance of origin. A digital signature permits verification against a separately trusted signing key, at the cost of maintaining that trust and managing key replacement.

Even a valid signature leaves a production decision unresolved. A supplier may have signed several firmware versions, including one withdrawn for a safety defect. The plant should check the signed version against the approved release for that controller and record who authorized deployment. Likewise, a signed recipe must match the work order, material and machine before release. These checks address errors that successful signature verification alone cannot identify [2, 6].

### 6.4 Key Management and Cryptographic Agility

The effectiveness of cryptography depends heavily on how keys are managed. Strong algorithms offer little protection when private or secret keys are exposed, reused indefinitely, or poorly controlled. Keys need secure generation, storage, distribution, rotation, revocation, and eventual destruction.

Long-lived industrial equipment complicates this lifecycle and can leave organizations with embedded keys, outdated certificates, and algorithms that are difficult to replace.

This long equipment lifecycle also makes post-quantum planning relevant. Cruz-Piris et al. examined post-quantum cryptography in IoT and Industrial IoT environments and found that migration is technically feasible while also presenting performance and power-consumption considerations for constrained devices [13]. This does not mean that manufacturers need to replace all existing cryptography immediately. A more practical priority is crypto-agility: understanding where cryptography is used and designing systems so that algorithms and keys can be replaced when necessary without rebuilding the entire industrial environment.

AI-assisted monitoring may eventually help identify unusual key or certificate usage across large environments, but cryptographic lifecycle decisions should remain governed, predictable, and auditable.

## 7. Real-World Manufacturing Cyber Incidents

Real incidents show that manufacturing cybersecurity cannot be measured only by stolen records or infected computers; digital failures can disrupt production, ordering, sales, logistics, and distribution.

### 7.1 Norsk Hydro, 2019

Norwegian aluminum producer Norsk Hydro experienced a major cyberattack on March 19, 2019. Its Extruded Solutions business experienced particularly significant operational difficulties, and parts of the organization relied on manual procedures while systems were being recovered. Hydro estimated the financial impact at approximately NOK 650–750 million [14].

One of the clearest lessons from the incident is the importance of resilience. Preventing attacks remains important, but organizations also need to know how they will continue operating when preventive controls fail. Backups, network segmentation, coordinated recovery, and workable manual procedures can determine how effectively a manufacturer responds to prolonged digital disruption.

### 7.2 Merck and NotPetya, 2017

Merck was affected by the global NotPetya attack on June 27, 2017. The company's regulatory disclosure reported disruption across worldwide operations, including manufacturing, research, and sales [15].

The financial consequences were substantial. Merck reported that the attack reduced 2017 sales by approximately US$260 million because the company was unable to fulfill certain orders. It also reported approximately US$285 million in manufacturing-related and remediation expenses, net of specified insurance recoveries [15].

The incident demonstrates the risks created by shared digital dependencies. Manufacturing sites may be geographically separate while still relying on common identity systems, applications, network services, or other technologies. A problem affecting those shared services can therefore spread far beyond the system where the original compromise occurred.

### 7.3 Clorox, 2023

Clorox identified unauthorized activity affecting some of its IT systems in August 2023 and took systems offline as part of its containment response. The company later reported damage to portions of its IT infrastructure and significant disruption to business operations [16].

During the disruption, manual ordering and processing procedures operated at a reduced rate. Product availability was affected, and manufacturing operations also experienced disruption while systems were being restored [16].

The Clorox incident illustrates an important point about modern manufacturing: attackers do not necessarily have to compromise industrial controllers to interfere with production. Enterprise systems supporting ordering, planning, scheduling, logistics, and distribution can be essential dependencies of the manufacturing process.

### 7.4 Lessons from the Incidents

Hydro and Clorox both used manual procedures, but their experiences raise different questions. Hydro’s experience prompts a plant-level test of which operations can continue safely without normal systems [14]. Clorox’s reduced processing rate raises a capacity question [16]. A workaround may function correctly and still allow an unmanageable backlog to accumulate. Merck’s separate disclosures of lost sales and expenses show why restoration costs alone understate business disruption [15].

These disclosures document consequences, with limited evidence about the relative effectiveness of specific controls. Ranking the firms by reported losses would conflate different currencies, accounting categories and operating conditions. The cases support testing continuity across business and production systems. They cannot establish how much loss an AI detector would have prevented.

## 8. Discussion and Recommendations

A manufacturer with limited funds must decide which failure to address first. The following priorities assume a connected plant that exchanges orders and recipes with enterprise systems. The ranking changes with the plant’s exposure, existing controls and ability to operate safely during an outage [2, 6, 17].

### 8.1 Choosing how to separate production systems

For a cell that needs only periodic engineering updates, physical isolation can reduce remote exposure. It also shifts responsibility to staff who transfer files and verify versions. For a line that receives orders continuously, isolation may encourage frequent manual transfers and transcription errors. I would instead route approved exchanges through a controlled intermediary, restrict each flow to its business purpose and test whether the line can continue safely if the intermediary fails [2].

Segmentation still permits some traffic. A valid order message containing the wrong recipe can travel along an approved path. Where this is the dominant risk, independent checks at the point of release deserve funding before further network subdivision. Where unrestricted remote access can reach multiple cells, restricting that access takes priority because a single compromised identity could affect several lines.

### 8.2 Choosing between redundancy and recovery

A standby service is attractive when equipment failure is the main concern because it can shorten interruption. If both copies accept the same corrupt update, rapid failover may simply reproduce the error. A protected historical copy provides a way to recover an earlier state, but restoration takes time and may omit recent orders. For a plant with untested backups, I would first demonstrate a clean restore and reconcile outstanding orders. If that exercise exceeds the tolerable outage, add redundancy and retest both failure scenarios [2, 14–16].

### 8.3 Measuring whether the investment works

Suppose a plant receives 100 orders per hour and manual processing handles 60. A four-hour outage creates a backlog of 160 orders. If restored systems process 120 orders per hour while demand remains unchanged, clearing the backlog takes another eight hours. These illustrative figures explain why measuring only the four-hour outage would misrepresent customer impact. Operations should track time to clear the backlog and verify order accuracy before declaring recovery complete.

Security managers can use the NIST Cybersecurity Framework to assign responsibility for these outcomes [17]. The AI Risk Management Framework adds questions about model validity and changes in operating conditions [11]. For example, after a tooling change, the production engineer should confirm that the detector still recognizes relevant anomalies, while the security lead compares its performance with the existing rules. If false alerts crowd out urgent investigations, the team should narrow the model’s role pending revalidation.

## 9. Conclusion

Information security in AI-enabled manufacturing means protecting the information and authority used to make production decisions while preserving the ability to operate and recover safely. A signed recipe for the wrong batch illustrates why this definition matters. Authentication establishes who supplied the recipe, engineering checks establish whether it fits the job, and an approval record makes the release decision traceable.

The strongest investment depends on the failure that remains plausible after existing controls operate as intended. A plant with uncontrolled remote access should first limit reach into production. A segmented plant that cannot restore trustworthy orders should prioritize recovery exercises. Where these foundations are effective, AI monitoring earns its place by detecting additional consequential events in time for operators to act. The practical test is whether the manufacturer can produce the correct product, explain the decisions behind it and resume dependable delivery after disruption.

## References

**[1]** Philipp Osterrieder, Lukas Budde, and Thomas Friedli. 2020. The smart factory as a key construct of Industry 4.0: A systematic literature review. International Journal of Production Economics 221 (2020), 107476. https://doi.org/10.1016/j.ijpe.2019.08.011

**[2]** Keith Stouffer, Michael Pease, CheeYee Tang, Timothy Zimmerman, Victoria Pillitteri, Suzanne Lightman, Adam Hahn, Stephanie Saravia, Aslam Sherule, and Michael Thompson. 2023. Guide to Operational Technology (OT) Security. NIST Special Publication 800-82 Revision 3. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.SP.800-82r3

**[3]** Md Habibor Rahman and Mohammed Shafae. 2022. Physics-based detection of cyber-attacks in manufacturing systems: A machining case study. Journal of Manufacturing Systems 64 (2022), 676–683. https://doi.org/10.1016/j.jmsy.2022.04.012

**[4]** Marianna Lezzi, Pierluigi Montefusco, Mariangela Lazoi, and Angelo Corallo. 2025. AI-based cybersecurity for a sustainable digital industry: Systematic literature review and future research directions. Journal of Industrial Information Integration 48 (2025), 100980. https://doi.org/10.1016/j.jii.2025.100980

**[5]** Marianna Lezzi, Mariangela Lazoi, and Angelo Corallo. 2018. Cybersecurity for Industry 4.0 in the current literature: A reference framework. Computers in Industry 103 (2018), 97–110. https://doi.org/10.1016/j.compind.2018.09.004

**[6]** Keith Stouffer, Timothy Zimmerman, CheeYee Tang, Michael Pease, Joshua Lubell, Jeffrey Cichonski, and John McCarthy. 2020. Cybersecurity Framework Version 1.1 Manufacturing Profile. NIST Interagency/Internal Report 8183 Revision 1. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.IR.8183r1

**[7]** Adel Alqudhaibi, Majed Albarrak, Abdulmosen Aloseel, Amr Munshi, Thamer Alsharif, Sandeep Jagtap, and Konstantinos Salonitis. 2026. Proactive cybersecurity in Industry 4.0: A survey of cybersecurity threat prediction approaches in manufacturing systems. International Journal of Information Security 25 (2026), Article 14. https://doi.org/10.1007/s10207-025-01188-9

**[8]** Marion Toussaint, Sylvère Krima, and Hervé Panetto. 2024. Industry 4.0 data security: A cybersecurity frameworks review. Journal of Industrial Information Integration 39 (2024), 100604. https://doi.org/10.1016/j.jii.2024.100604

**[9]** Eirini Anthi, Lowri Williams, Matilda Rhode, Pete Burnap, and Adam Wedgbury. 2021. Adversarial attacks on machine learning cybersecurity defences in Industrial Control Systems. Journal of Information Security and Applications 58 (2021), 102717. https://doi.org/10.1016/j.jisa.2020.102717

**[10]** European Union Agency for Cybersecurity. 2025. ENISA Threat Landscape 2025. ENISA, European Union.

**[11]** Elham Tabassi. 2023. Artificial Intelligence Risk Management Framework (AI RMF 1.0). NIST AI 100-1. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.AI.100-1

**[12]** Md Habibor Rahman, Thorsten Wuest, and Mohammed Shafae. 2023. Manufacturing cybersecurity threat attributes and countermeasures: Review, meta-taxonomy, and use cases of cyberattack taxonomies. Journal of Manufacturing Systems 68 (2023), 196–208. https://doi.org/10.1016/j.jmsy.2023.03.009

**[13]** Luis Cruz-Piris, Andrés Marín-López, Manuel Álvarez-Campana, Mario Sanz, José Ignacio Moreno, and David Arroyo. 2025. Measuring the impact of post quantum cryptography in Industrial IoT scenarios. Internet of Things 34 (2025), 101793. https://doi.org/10.1016/j.iot.2025.101793

**[14]** Norsk Hydro ASA. 2020. Annual Report 2019. Norsk Hydro ASA, Oslo, Norway.

**[15]** Merck & Co., Inc. 2018. Annual Report on Form 10-K for the Fiscal Year Ended December 31, 2017. Merck & Co., Inc., Kenilworth, NJ. Filed with the U.S. Securities and Exchange Commission.

**[16]** The Clorox Company. 2023. Current Report on Form 8-K. September 18, 2023. The Clorox Company, Oakland, CA. Filed with the U.S. Securities and Exchange Commission. https://www.sec.gov/Archives/edgar/data/21076/000120677423001133/clx4242401-8k.htm

**[17]** Cherilyn Pascoe, Stephen Quinn, and Karen Scarfone. 2024. The NIST Cybersecurity Framework (CSF) 2.0. NIST Cybersecurity White Paper 29. National Institute of Standards and Technology, Gaithersburg, MD. https://doi.org/10.6028/NIST.CSWP.29

**[18]** Eric Rescorla. 2018. The Transport Layer Security (TLS) Protocol Version 1.3. RFC 8446. Internet Engineering Task Force. https://doi.org/10.17487/RFC8446
