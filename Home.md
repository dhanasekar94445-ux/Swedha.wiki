                                                               MODULE 1

                                                      INTRODUCTION TO INFORMATION SECURITY
 TYPES OF HACKERS:

1.White Hat Hackers:
                   The person who had learnt totally about ethical security. They are professionals. They work legally & use their skill for protection.
2.Bblack Hat Hackers:
                  The person who missuse & steal information, damage system. They do illegal activities.
3.Grey Hat Hackers:
                 They are between white and black hat hackers. But they're not always harmful.
4.Script Kiddies:
                They don't have knowledge because they are beginners. They mainly depend on ready-made tools. 
5.Hactivists:
               perform cyber activities to support social, political & ideological cause. 
               they action are usually based on belief or messages they want to promote.
6.State Sponsored Hackers: 
                          supported by government to perform cyber activities. protect government system.


                                                          CIA TRIAD
CONFIDENTIALITY:SECRET
                      only approves users can use 
    {ipo nambaha friend keta nambi tharo avanga adha missuse panna matanga )

INTEGRITY-CONSISTENCY 
                    student data & staff data can be seen , but cannot be modified or update 
AVAILABILITY -ACCEVIBLE BY EVERYONE. ex- online banking system

                                                     CYBERSECURITY CONCEPTS
THREAT- posibility that may happen 
VULNERABILITY-therinjo apdiye viduvedhu 
RISK-apiiye vitadhu naala vara causes
EXPLOIT- epid seri ponuradhu  
                                                   MALWARE (MALCIOUS SOFT WARE)
VIRUS- they try to implement virus&take our credentaials 
WORM- IT AUTOMATICALLY SPREADS ITSEFE 
                                                  COMMONS GOALS OF MALUEARE 
* steal cenuitive data 
* damage or deleted data
*spy on users 
* take control of system
TROJAN HORSE-trick uses to instal allows remote control like SSN (elamey safe ahh irukum but fake) 
RANSONEWARE-most dangerous.(namba datas eduthutu encryt pani,kaaru kepanga)
SPYWARE-they send through sending advertisements we should instal app by trusted resources
ROOTKIT-points the ligher prenileges (manager)
KEYLOGGER-different app use pani keyboard style vekura appo avanga nambha press pandra  keys edupanga 
BOTNET-distribuited denial of services controlled remotely by an attacker(multiple compute has multiple request )(epo ai ku msg send pana ,avanga reply panuvanga nambalukey theriyama remote access panuvanga)
FILE MALWARE-epo oru file download pana atleast 1kb aacho irukano but 0kb irundha adhu kandipa file malware
                                                  

                                                   ETHICAL HACKING LIFECYCLE
1.INFORMATION GATHERING
2.SCANNING
3.ENUMERATION
4.EXPLOITATION
5.REPORTING & REMEDIATION

INFORMATION GATHERING (RECONNAISSANCE)
collect information about the target before testing
Activities: identify target system 
            collect domain information 
            find IP address
            discover technologies used 
            gather publicly available information 
TYPES:
       PASIVE RECONNAISSANCE -> collection information without directly interacting with the target 
       ACTIVE RECONNAISSANCE -> DIRECTLY INTERACTING WITH THE TARGET SYSTEM 

TOOLS: WHOIS
       google dorking 
       shodan 
EX: finding a company's domain name,IP address & web technologies 

2.SCANNING 
 GOAL: discover system,ports and services 
 ACTIVITIES: find live host,scan open ports 
             identify running services,detect operating systems 
             find posible vulnerabilities 
 ACTIVITIES: find live host,scan open ports 
             identify running services,detect operating systems 
             find posible vulnerabilities 
TOOLS:Nmap,nessus, 
TOOLS:Nmap,nessus,open VAS
EX:scanning a server and finding ports 80 (HTTP)and 22 (SSH)OPEN
 
3.INUMERATION 
 Extra detailed information from discovered services 
ACTIVITIES: Find username,identify network shares,collect service details.

TOOLS:Enum 4 linux 
      Smb client 
      Nmap scripts 
COMMON  ENUMERATION: DNS,SMB,SNMP,USER ENUMERATION
EX: discovering user account available on a server
4.EXPLOITATION (GANINIG ACCESS)
  use identified vulnerabilities to test security 
ACTIVITIES:Exploit vulnerabilities, test weak passwords perform web application testing,gain control access 
TOOLS:Metasploits,burp suite,hydra
EX:Testing an outdated application to check if unauthorized access is possible 
5.REPORTING & REMEDIATION 
GOAL:Document findings & improve security 
ACTIVITIES:Prepare penetration testing report,explain vulnerability,provide risk level, suggest fixes.
REPORT INCLUDES:Vulnerability name,impact,evidence,recommended solution
EX:Reporting an SQL injection vulnerability & suggesting input validation


                                                                       PHISHING

Psychological manipulation-avanga thundi vitu panuradhu ela data vum collect pani use panuradhu 
TYPES: BULK EMAIL:Vera vera name iruko but same msg dha 
       CLONE PHISHING:Nambhala madhuri inoruthavanga /nambhala madhuri pesuvanga
       SPEAR PHISHING:Kuripitta organization mato attack panuradhu
       WHALING:Hire official like CEO,executive avanga properties mela kai vekuradhu 
ALTERNATIVE COMMUNICATION CHANNELS :
VISSHING (VOICE PHISHING) phone pani meraturadhu,otp kekuradhu 
SMISHING (MSG PHISHING) Bank alert,emergency messages 
ANGLER PHISHING : Social media,public vechi issue aakuradhu.
                  social media la scam panuradhu.
WATERING WHOLE ATTACK:Elarko water madhuri spread pani mothama attack panuradhu group target pani,malicious inject panuvanga 
DECEPTIVE DOMANI TECHNIQUES:
TYPOSQUALTING (ULR HIJACKING):Name different aago but same website dha polanu nambiduvo.goggle instead of google.
HOMOGRAPH ATTACK: Latin alphabets vechi fake a domain create panuradhu 


                                                         ADVERSARY IN THE MIDDLE 

SESSION HIJACKING TECHNIQUES : If allows 2factor authentication &destroys.
                               If is the most dangerous phishing.


                                                          TECHNICAL PREVENTION CONTROL

EMAIL AUTHETICATION PROTOCOLS : Email verify pana anupuvanga SPF,DKM,DMARC IMPLEMENTATION 
SECURE EMAIL GATEWAYS:Automatic ahh nala msg matto filtter aago 
F1DO2 HARDWARE AUTHHENTICATION : Physical security key use pana phishing resist panalam.


                                                              USER AWARNESS REQIREMENTS

Verify sender identify,inspect URL carefully,enable security features.

                                            












