# TASK 1: BASICS OF CYBER SECURITY

1. **What is the difference between vulnerability and threat?**

   + A vulnerability in cyber security means that a system has a weakness or defect that could be exploited by an attacker. For example, I bought a raincoat. One day, it started pouring rain, so I put on my raincoat and went outside. However, I found that my raincoat had some holes in it, so I got soaked.
   + As for threats, we can also use the raincoat example above. One day, when I went outside wearing my raincoat in heavy rain, I suddenly came across someone who asked me for money. He threatened to poke a few holes in my raincoat if I didn't give him any money.

2. **What are the requirements to compromise a device?** 

   + First of all, an attacker needs to know where the device is and whether it is connected to the Internet. If a device is located in someone's house and is not connected to the Internet, it would be quite difficult for an attacker to compromise it remotely. However, if Bluetooth is enabled, the attacker might still be able to compromise the device by exploiting certain vulnerabilities.
   + Of course, if the device does not have any communication channels with the outside world, I think it would be extremely difficult to compromise it remotely. However, an attacker might still compromise the device by gaining physical access to it.
   + For a typical device, if an attacker wants to compromise it, I think the attacker needs to consider the following points:
     1. Identifying the target device and its IP address if applicable.
     2. Understanding the technologies used by the device.
     3. Understanding the device's operating environment and security configuration.
     4. Identifying potential vulnerabilities in the device.
     5. Having the necessary technical skills and tools to exploit these vulnerabilities.
     6. And so on.

3. **What does root credential mean?** 

   + Root credentials refer to the authentication information used to access the root account, which has the highest level of privileges in a Unix or Linux system. For example, we can compare the root user to a president or prime minister of a country, who has a high level of authority. Root credentials are like the keys that allow someone to access this privileged account.

4. **What does reconnaissance mean?**

   + Reconnaissance is the process of gathering information about a target system. It is related to scanning, but scanning is only one of the techniques used in reconnaissance.
   + In my opinion, reconnaissance can be used for both defense and offense, just like reconnaissance soldiers gathering information during a war.

5. **What is misconfiguration (security)?**

   + Security misconfiguration means that a system, application or service is configured incorrectly or insecurely. Misconfiguration can sometimes lead to disastrous consequences.
   + For example, if I install a MySQL database on a cloud server and expose port 3306 to the Internet without proper security measures, attackers might compromise my database by using brute-force attacks to crack weak passwords. They could then steal my data and demand money from me.

6. **What is port scanning? Name few tools.**

   + Port scanning is the process of identifying open ports and available network services on a target device or server. For example, we usually install several applications on a cloud server, such as `Redis`, ``Microsoft SQL Server`` and `Redis`. These applications typically use specific ports, such as 3306, 1433 and 6379. A web server may also use ports 80 and 443 for HTTP and HTTPS services. Attackers can use port scanning tools to discover open ports and identify potentially vulnerable services. However, security professionals can also use these tools to assess the security of their own systems and identify unnecessary exposed ports.
   + Some common port scanning tools include `Nmap`, `Masscan` and `Netcat`.

7. **How can we assess any system security?**

   + I think we can assess the security of a system from the following aspects:
     1. **Network security:** Check whether the system exposes unnecessary ports to the Internet, such as port 3389 for RDP and port 22 for SSH. We should also check whether these services are properly secured. For example, we should check whether SSH key-based authentication is used instead of password-based authentication.
     2. **User and permission management:** A system should have appropriate user accounts, and each user should only have the permissions necessary to perform their tasks.
     3. **Security monitoring:** A system should have monitoring software that can alert administrators when abnormal activities are detected, as well as security software that can identify potential threats.
     4. And so on.

8. **What is penetration testing?**

   * In my opinion, penetration testing is an authorized security testing method used to identify and exploit vulnerabilities in a system or web application by simulating real-world attacks.
   * For example, port scanning can be part of penetration testing. As for web applications, penetration testers can test the security of the administration login page and check whether the application is vulnerable to SQL injection.
9. **Why data backup is basic requirement?**

   + Data is very important to a corporation, especially to large corporations such as Apple, Amazon and Microsoft.
   + Many unpredictable events happen around the world every day, such as natural disasters, hardware failures, human errors and cyber attacks. Data is ultimately stored on physical storage devices, which may be damaged or destroyed by these events.
   + If we have regular and reliable data backups, we can recover lost or damaged data when such incidents occur.

10. **How a malware can get access into a system?**

    + In my opinion, malware can gain access to a system in the following ways:

      1. **Voluntary downloading and installation**:Let's take WhatsApp as an example. When users want to install WhatsApp on their computers, they usually search for the keyword "WhatsApp" in their browsers, visit the official website, download the installation package and install it. However, an attacker might create a fake website that looks exactly like the official WhatsApp website. For example, the legitimate domain is `whatsapp.com`, while the fake domain might be `whatspp.com`. The only difference between these two domain names is that the fake one is missing the letter "a". The fake website might appear prominently in search engine results through search engine optimization (SEO). Many ordinary users may not notice the slight difference between the two domain names. If users visit the fake website, download the malicious installation package and install it, their computers could be compromised or even completely controlled by the attacker. Their personal information could be stolen, or their computers could be used for unauthorized cryptocurrency mining.

      2. **Infection through malicious attachments**

         In our daily lives, communicating and socializing with other people through messaging applications is almost unavoidable. Again, let's take WhatsApp as an example. Someone might send you a ZIP file through WhatsApp. This file could contain a malicious executable file, such as an EXE file, or a malicious Python script. Once you open and execute the malicious program, your computer could be compromised, resulting in consequences similar to those described in the previous example.

------

# TASK 2: CASE STUDIES ANALYSIS

1. **What was the method of attack?**
   + **Network intrusion:** The attackers initially gained unauthorized access to Sony's internal network. According to some news reports, the attackers had already infiltrated the network approximately one year before the incident.
   + **Phishing emails:** The attackers sent phishing emails that might have contained Trojan malware, tricking employees into downloading and executing malicious files.
   + **Destructive malware and extortion:** The attackers used data-wiping malware to destroy data and systems, while issuing threats to put pressure on Sony.

2. **What was the impact of attack?**
   + **System destruction and data theft:** The attackers destroyed computer systems and stole large quantities of personal and commercial data, severely disrupting Sony's business operations.
   + **Financial losses:** The cyberattack caused approximately \$190 million in financial losses to Sony.
   + **Confidential information leakage:** Confidential information related to several unreleased films was leaked, including film scripts and copies of the films themselves.

3. **What vulnerabilities were exploited?**
   + **Lack of cybersecurity awareness:** Both the company and its employees may not have paid enough attention to cybersecurity. As a result, employees may have failed to identify and properly handle phishing emails containing malicious software.
   + **Insufficient data backups:** If data was not backed up regularly and securely, it would have been difficult to recover the data after it was destroyed by data-wiping malware.
   + **Insufficient data encryption:** Sensitive data may not have been properly encrypted, allowing attackers to access confidential business information and publish it on the Internet.

4. **How can we stop such attacks?**
   + **Improving cybersecurity awareness:** Both companies and their employees should pay more attention to cybersecurity. In particular, large companies should strengthen cybersecurity training to help employees identify and respond to potential cyber threats.
   + **Data backup and encryption:** Data should be backed up regularly, and sensitive data should be encrypted before being stored. If possible, backup copies should be stored in multiple geographical locations to reduce the risk of data loss.
   + **Security monitoring and penetration testing:** Companies should install security monitoring and alerting software on their internal devices and conduct regular penetration testing to identify potential security vulnerabilities. For example, Apple offers financial rewards to security researchers who discover and report security vulnerabilities in iOS. Other large companies could adopt similar practices to improve the security of their systems.

 5. **Looking at the bigger picture, how can the information presented here be applied to the automotive sector?**

    + In my opinion, the lessons learned from the Sony cyberattack can be applied to the automotive sector from several perspectives:

      1. **Laws and regulations:** Governments should establish stricter automotive cybersecurity regulations and impose appropriate penalties for violations. Vehicle manufacturers should be required to conduct security assessments, report cybersecurity incidents and provide security updates throughout the vehicle's lifecycle. Ideally, countries should work together to establish unified international automotive cybersecurity standards.

      2. **Secure communication and defense in depth:** Communication between vehicles and manufacturers' systems should be protected by multiple layers of security, including strong encryption, mutual authentication, digital signatures and secure key management. However, encryption alone is not sufficient, as attackers may compromise the systems at either end of the communication channel.

      3. **Independent control of safety-critical systems:** Critical vehicle components, such as the engine, brakes, accelerator and steering system, should not rely entirely on a single software system. Safety-critical systems should be isolated from non-essential systems, such as infotainment systems.

         If a vehicle's connected systems are compromised, independent safety mechanisms should allow the vehicle to maintain essential safety functions, enable safe manual control where possible, or bring the vehicle to a safe stop.

------

#TASK 3: ANSWER BIG QUESTIONS ON AULA

> **I am not yet sure how to log in to Aula.**
