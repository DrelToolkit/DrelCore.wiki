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

* Additional tools for persforming human-guided attacks (like sending a phishing email to test the security awareness of employees)
