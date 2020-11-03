# Drel roadmap

## Preliminary list of features

* Pluggable architecture allowing for easy addition of new rules for vulnerability checking

* Predefined set of rules for checking various types of known vulnerabilities such as:

   - broken authentication by means of brute force attacks

   - broken authorization by trying to leverage unprivliged operations 
   
   - sensitive data leakage by nondeterministic checking for sensitive data (such user accounts, password, configuration etc.) exposed by the application
   
   - exposure of application internals via checking for unexpected errors and stacktraces that reveal internal information
 
   - checking for insufficient transport layer protection by checking for non-TLS APIs exposed by the application

   - weak spam filtering by trying to send different types of spam

   - unauthorized access exposure by checking for different mechanism to connect to a target machine (telnet, SSH, RDP ...)

   - weak security configuration by trying to trigger DoS/DDoS attacks to APIs of the application

   - weak protection of the leveraged framework (like Spring or Java EE) or particular application server (like Tomcat) whereby certain default ports and URL are exposed by the framework/application server 

    - predefined set of specific high-risk vulnerabilities 
   
* Additional tools for performing human-guided attacks such as:

   - sending a phishing email to test the security awareness of employees
    
   - installing an agent that gains control of a target VM (from which further attacks can be triggered), can be combined with the phishing tool

   - identity hiding tool that can be used to anonymise the attacking instance while performing any of the vulnerability checks

* Integration with some of the currently most popular free and commercial tools for penetration testing and application security analysis such as:

   - NMap

   - Metasplot

   - John the Ripper
 
   - THC Hydra

   - Aircrack-Ng	

   - OWASP Zed

   - Maltego

   - Cain and Abel

* Local configuration scan of the target machine where the toolkit is running (scans for OS security leaks, application security misconfiguration, etc.)

* Compliance checking of Oracle secure coding guidelines (as a static scan of the application's codebase): https://www.oracle.com/java/technologies/javase/seccodeguide.html 


