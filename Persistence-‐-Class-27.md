## PowerShell Empire

- While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.

<br>

1. What is one of the major advantages of PowerShell Empire? 
     - It uses encrypted communication with the command and control server, making it difficult to detect its traffic, especially in large networks.

2. What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
     - APT group Hades: Used Empire in its Olympic Destroyer campaign during the 2018 Winter Olympics in South Korea.
     - FIN7 cybercrime group: Started relying on the Empire framework.
     - Threat actors associated with Trickbot and Dridex botnets: used Empire for network exploitation and lateral movement to deliver Ryuk and BitPaymer ransomware. The use of Empire falls into the "delivery" and "exploitation" steps of the Cyber Kill Chain.

3. What are the four main components needed to pull off an attack using PS Empire?
     - The Empire post-exploitation framework itself.
     - An agent planted on the compromised host, which is controlled by the adversary using Empire.
     - Command and control (C2) communication between the agent and the Empire framework.
     - Various exploit modules that have been added to the framework over time, enhancing its capabilities for different hacking needs.

References

[PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

[Hacking with Empire – PowerShell Post-Exploitation Agent](https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/)