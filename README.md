

## Artifact Submitted

**Practices for Secure Software Report** — This report documents the full process of refactoring the Artemis Financial Spring Boot application to implement SHA-256 checksum verification, HTTPS secure communications, self-signed certificate generation, and OWASP dependency-check static testing.

---

## Reflection

**Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?**

Artemis Financial is a consulting firm that develops individualized financial plans for its customers, covering areas such as savings, retirement, investments, and insurance. The company sought to modernize its operations and strengthen the security of its public-facing web application. Specifically, Artemis Financial needed a file verification mechanism added to its software to ensure the integrity of data during transfer. The company asked Global Rain — the software engineering firm I represent — to implement a checksum verification step using a cryptographic hash algorithm and to convert the application's communication protocol from HTTP to HTTPS, thereby protecting sensitive client financial data from interception and tampering.

**What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?**

When identifying security vulnerabilities in the existing codebase, I was thorough in reviewing both the application logic and the dependency chain. I recognized that the original application lacked any encryption, data integrity verification, or secure transport layer, and I addressed each of these gaps systematically. Coding securely is critical because vulnerabilities in software can expose sensitive user data, disrupt business operations, and result in significant legal and financial consequences. For a company like Artemis Financial, which handles private financial information, a single data breach could permanently damage customer trust and expose the firm to regulatory penalties. Secure software development adds measurable value to a company's overall well-being by reducing risk, ensuring compliance with data protection standards, and demonstrating to clients that their information is handled responsibly.

**Which part of the vulnerability assessment was challenging or helpful to you?**

The most challenging aspect of the vulnerability assessment was configuring the SSL/TLS layer correctly. Generating the self-signed certificate using Java Keytool and then properly referencing the PKCS12 keystore within the Spring Boot application properties required careful attention to detail, as a single misconfiguration would prevent the server from starting. On the other hand, running the OWASP dependency-check Maven plugin was particularly helpful. It provided a structured, automated way to scan all third-party libraries in the project for known CVEs (Common Vulnerabilities and Exposures), which would have been extremely time-consuming to verify manually. This tool gave me confidence that the refactored code did not introduce any new security risks through its dependencies.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased the layers of security through several complementary measures. First, I implemented SHA-256 hashing to provide data integrity verification via checksum. Second, I generated a self-signed SSL certificate and configured the application to enforce HTTPS, which encrypts all data in transit and prevents man-in-the-middle attacks. Third, I ran the OWASP dependency-check tool to perform static analysis on the project's dependencies and confirm that no vulnerable libraries were present. In the future, I would continue to use the OWASP Dependency-Check tool alongside other static analysis tools such as SonarQube or SpotBugs to identify code-level vulnerabilities. I would also reference the OWASP Top Ten list as a framework for prioritizing which vulnerability categories to address first, and I would apply the principle of least privilege and input validation as foundational mitigation strategies across any project.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

To verify that the application was both functional and secure, I compiled the refactored code using Maven and confirmed that it built without errors. I then ran the Spring Boot application and tested the `/hash` endpoint by navigating to `https://localhost:8443/hash` in a browser, which confirmed that the HTTPS connection was active and that the SHA-256 checksum was being computed and returned correctly. To check whether the refactoring introduced any new vulnerabilities, I ran the OWASP dependency-check Maven plugin and reviewed the generated report. Because the SHA-256 implementation relied exclusively on the standard Java `MessageDigest` API — a built-in library with no external dependencies — no new vulnerable packages were introduced into the project.

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

Several resources and tools used in this project will be valuable in future work. The Java `MessageDigest` API is a reliable, built-in mechanism for implementing cryptographic hashing without requiring external libraries, making it a practical choice for any project requiring data integrity checks. The Java Keytool utility is a straightforward way to manage certificates and keystores, which is useful whenever SSL/TLS configuration is required. The OWASP Dependency-Check Maven plugin is an essential tool for any Java project, as it automates the process of identifying known vulnerabilities in third-party dependencies. Additionally, the practice of using Spring Boot's `application.properties` file to configure security settings — such as the keystore path, alias, and password — is a clean and maintainable approach that separates configuration from code logic.

**Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?**

From this assignment, I would show future employers the refactored `SslServerApplication.java` file and the completed Practices for Secure Software Report. The Java source code demonstrates my ability to implement cryptographic algorithms using industry-standard APIs, configure a secure HTTPS server, and write clean, well-commented code. The written report demonstrates my ability to analyze a client's security requirements, conduct a structured vulnerability assessment, document technical decisions clearly, and communicate the business value of secure software practices. Together, these artifacts reflect a practical understanding of software security that is directly applicable to roles in software development, application security, and secure systems engineering.

---

## Project Files

| File | Description |
|---|---|
| `SslServerApplication.java` | Refactored Spring Boot application with SHA-256 `/hash` endpoint |
| `application.properties` | Updated to enforce HTTPS on port 8443 using PKCS12 keystore |
| `pom.xml` | Updated with OWASP dependency-check Maven plugin (v9.0.7) |
| `keystore.p12` | PKCS12 keystore containing the self-signed SSL certificate |
| `mykey.cer` | Exported self-signed certificate (CER format) |
| `Practices_for_Secure_Software_Report.docx` | Full project report with screenshots |

# ssecurity
