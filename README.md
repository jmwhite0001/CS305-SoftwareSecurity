# CS 305 Software Security Portfolio

**Author:** Justin White

**Portfolio artifact:** [Artemis Financial Practices for Secure Software Report](JWhite_Project2.docx)

**Client and software requirements**

Artemis Financial was the client for this project. The company needed stronger protection for its financial-services application, including secure communications and a way to verify data integrity. My work focused on configuring HTTPS and adding an endpoint that calculated a SHA-256 checksum.

**Identifying vulnerabilities and the value of secure coding**

One thing I did well was distinguish between vulnerabilities already present in the application and findings introduced by my changes. I compared dependency reports before and after refactoring and kept the unresolved findings visible instead of treating a successful build as proof that everything was secure. Secure coding helps protect sensitive financial information and reduces opportunities for data theft or tampering. For a company like Artemis Financial, that supports customer trust and reliable service while reducing the potential cost of security incidents.

**Challenging and helpful parts of the assessment**

Getting the Maven configuration working was challenging because mismatched tags in the POM prevented the project from building correctly. Interpreting the dependency reports also required looking beyond the total number of findings. Comparing dependency names and vulnerability identifiers helped me determine whether the refactor changed the reported issues.

**Layers of security and future assessments**

I added HTTPS using TLS and configured AES-256-GCM cipher suites to protect communications. I also added a SHA-256 checksum for checking data integrity, limited the demonstration endpoint to a fixed sample, and configured error responses to omit stack traces. In future assessments, I would combine dependency scanning, manual code review, and vulnerability advisories. I would prioritize mitigation based on severity, whether the affected feature is actually used, and how exposed it is to users.

**Checking functionality and security after refactoring**

I ran Maven verification, and four tests completed without failures or errors. I independently recalculated the endpoint’s checksum in PowerShell, confirmed that it matched the Java result, and verified the HTTPS connection in the browser. A plaintext HTTP request to port 8443 returned HTTP 400 instead of the expected endpoint response. Comparing the baseline and final dependency reports showed no newly reported dependency/CVE pairs, although 14 previously flagged dependencies remained unresolved.

**Useful resources, tools, and practices**

I used Eclipse, Maven, Java Keytool, OWASP Dependency-Check, PowerShell, and the browser’s connection information. Java’s existing cryptographic APIs allowed me to calculate the checksum without creating my own hashing algorithm. Practices I would reuse include specifying UTF-8 encoding, preserving the complete hexadecimal digest, supplying passwords through environment variables, and checking results independently. The vulnerability assessment process also helped me consider code quality and application behavior alongside cryptography.

**Evidence I could show employers**

I would show employers the completed secure software report and its screenshots of the HTTPS connection, checksum verification, dependency scan, and testing results. These provide concrete examples of configuring secure communications, checking data integrity, and validating changes through more than one method. I would also explain the unresolved dependency findings and the additional maintenance needed before deployment. That shows I can document both the improvements I made and the limits of the completed work.
