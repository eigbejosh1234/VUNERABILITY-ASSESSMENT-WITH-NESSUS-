# VUNERABILITY-ASSESSMENT-WITH-NESSUS-
This project demonstrates how to perform a comprehensive vulnerability assessment using Nessus, one of the leading vulnerability scanners in cybersecurity. It covers the full process of identifying, analyzing, and reporting security flaws in networked systems — including scans against intentionally vulnerable machines such as Metasploitable2.
After a successful nessus scan of my targeted ip, i discovered series of vunerabilies which i could love to analyse five (5) of them only for educational purpose.

**1ST Vunerability Discovered is UnrealIRCd Backdoor Detection**
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/5df1ffb4-688e-4f7c-b72a-7d2536a79309" />

**REASON IT WAS EXPLOITABLE**
The remote IRC server is a version of UnrealIRCd with a backdoor that allows an attacker to execute arbitrary code on the affected host.

**Remediation**
Re-download the software, verify it using the published MD5 / SHA1 checksums, and re-install it.


**2ND VULNERABILITY DISCOVERED IS "Canonical Ubuntu Linux SEoL (8.04.x)"**
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/f4a58fe4-20ff-48ed-b682-13a12993811e" />

**REASON IT WAS EXPLOITABLE**
According to its version, Canonical Ubuntu Linux is 8.04.x. It is, therefore, no longer maintained by its vendor or provider.
Lack of support implies that no new security patches for the product will be released by the vendor. As a result, it may contain security vulnerabilities.

**Remediation**
Upgrade to a version of Canonical Ubuntu Linux that is currently supported.


**3RD VULNERABILITY DISCOVERED IS "VNC Server 'password' Password**
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/d770e75d-d16f-4122-ae08-b35a44594557" />

**REASON IT WAS EXPLOITABLE**
The VNC server running on the remote host is secured with a weak password. Nessus was able to login using VNC authentication and a password of 'password'. A remote, unauthenticated attacker could exploit this to take control of the system.

**Remediation**
Secure the VNC service with a strong password.


**4RD VULNERABILITY DISCOVERED IS "Apache Tomcat Default Files**
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/713ba4cb-bd31-41b0-89fa-35893bc2c10a" />

**REASON IT WAS EXPLOITABLE**
The default error page, default index page, example JSPs and/or example servlets are installed on the remote Apache Tomcat server. These files should be removed as they may help an attacker uncover information about the remote Tomcat install or host itself.

**Remediation**
Delete the default index page and remove the example JSP and servlets. Follow the Tomcat or OWASP instructions to replace or modify the default error page.


**5RD VULNERABILITY DISCOVERED IS "rsh Service Detection**
<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/8908c263-fd0c-4d1f-9f42-396d8460fd44" />

**REASON IT WAS EXPLOITABLE**
The rsh service is running on the remote host. This service is vulnerable since data is passed between the rsh client and server in cleartext. A man-in-the-middle attacker can exploit this to sniff logins and passwords. Also, it may allow poorly authenticated logins without passwords. If the host is vulnerable to TCP sequence number guessing (from any network) or IP spoofing (including ARP hijacking on a local network) then it may be possible to bypass authentication.
Finally, rsh is an easy way to turn file-write access into full logins through the .rhosts or rhosts.equiv files.

**Remediation**
Comment out the 'rsh' line in /etc/inetd.conf and restart the inetd process. Alternatively, disable this service and use SSH instead.



**Verify at least two findings using Netcat (banner grabs / simple non-destructive checks).**
To verify findkings using  Netcat (Banner grabs, you need to first update your kali VM and then download Netcat on you kali VM.
TO update your kali VM, run: sudo apt update

And to download Netcat on your kali VM run: sudo apt install netcat-openbsd

**For the 2 Netcat verifications/Banner grab: command(s) and transcripts/screenshots.**
 **1ST BANNER GRAB/VERIFY**
 nc -v 192.168.2.5 6697
 <img width="960" height="62" alt="image" src="https://github.com/user-attachments/assets/bd88112a-0eea-48ca-9289-1dfec98514e4" />

 **2ND BANNER GRAB/VERIY**
 nc -v 192.168.2.5 514
 <img width="960" height="49" alt="image" src="https://github.com/user-attachments/assets/48429132-6b6f-44bb-8706-6eeaf8ecc0d5" />

**TRANSCRIPT/ INTERPRETATION OF THE NETCAT BANNER GRAB** 
A service listening on TCP 6697(IRC over  TLS in many setups)
A service listenjng on TCP 514 (historicallyt rsh / remote shell/tcp shell)

**CONFIRMATION**
I confirm that the target 192.168.2.5 is listening on TCP port 6697(irc) and TCP port 514 (remote shell/rsh), as verified that returned service banners/prompts for those ports

**FULL CONFIRMATION REPORT**
On 2025-octber-27 22:35:54(local time), I connected from the kali host to the target 192.168.2.5 using Netcat in verbose mode to perform non-destructive bNNER GRABS. cONNECTIONS TO tcp PORT 6697 AND 514 RETURNED AN irc-style sewrver greeting and a shell/login prompt respectively, confirming that an IRC service and a remote shell service are listening on those ports.
No authentication, exploitation, or destructive actions were performed during verification. This was purely observational reconnaissance
