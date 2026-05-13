
## Compiling from Source

This section provides instructions for users who wish to build Jpsonic from source. A basic understanding of Java and the Maven build system is assumed.

### Build Commands

Standard compilation is performed using Git and Maven. The process is identical to building any standard Java WAR file:

```bash
mvn clean package
```

#### Optimized Builds for Standalone (Embedded)

To build for specific embedded application servers while skipping tests and static analysis (PMD), use the following profile combinations. 

**For Java 21+:**
```bash
# Tomcat 11 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease21

# Jetty 12 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease21
```

**For Java 24+:**
```bash
# Tomcat 11 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease24

# Jetty 12 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease24
```

**For Java 25+:**
```bash
# Tomcat 11 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease25

# Jetty 12 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease25
```

**For Java 26+:**
```bash
# Tomcat 11 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Ptomcat-embed -Prelease26

# Jetty 12 Embedded
mvn clean package -Dmaven.test.skip=true -Dpmd.skip=true -Pjetty-embed -Prelease26
```
### Deployment & Compatibility Note

The generated `.war` file is universally compatible and can be deployed to any standard Tomcat or Jetty environment. 

The `-Ptomcat-embed` and `-Pjetty-embed` profiles are used exclusively to determine the **internal engine** for Standalone mode (executing the WAR directly via `java -jar`). Even if a WAR is compiled with the Tomcat profile, it can still be deployed as a standard web application on a standalone Jetty server, and vice versa.









## Verification Examples (v114.1.1)

These auxiliary commands are frequently used during development to ensure security and stability.

### CVE (Vulnerability) Scanning

You can perform a dependency vulnerability check using the following command:

```bash
mvn dependency-check:check
```

To significantly increase download speeds for the vulnerability database, we recommend using an NVD API Key:

```bash
-DnvdApiKey=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
```

#### Security Policy & Response Time
*   **Weekly Scans**: Automated scans run weekly against the `master` branch.
*   **Proactive Mitigation**: Similar checks are performed on `hotfix` and `develop` branches. In most cases, vulnerabilities are resolved before they ever reach the `master` branch.
*   **Swift Resolution**: While we cannot guarantee zero-day immunity, our track record shows that most CVEs are addressed within one week of discovery. If you encounter a CVE error immediately after checkout, it is likely due to a minor time lag within our weekly update cycle.
*   **Exclusions**: Known false positives or explicitly handled issues are documented in [cve-suppressed.xml](https://github.com/tesshucom/jpsonic/blob/master/cve-suppressed.xml).

### Checking for Maven Plugin Updates

Jpsonic generally uses the latest stable versions of Maven plugins. However, we may occasionally avoid a specific version if known bugs or regressions are identified. Use the following command to check the status of your plugins:

```bash
mvn versions:display-plugin-updates
```

### Checking for Dependency Updates

We monitor and evaluate library updates from Maven Central regularly. The decision to upgrade a dependency is based on its functional impact and stability.

```bash
mvn versions:display-property-updates
```

#### Our Update Policy
Our release cycle prioritize the overall health and stability of the product:

*   **Security First**: If a dependency update addresses a known security vulnerability, we aim to release a fix as soon as possible—either as a hotfix or, if necessary, an immediate major version increment.
*   **Impact Assessment**: Even for highly anticipated features, we may delay an update if it significantly alters data structures or requires extensive regression testing. 
*   **Calculated Strategy**: Every update is evaluated by working backward from its potential impact on the end-user experience, ensuring that new versions bring improvements without compromising reliability.

### Docker Image Security

We actively monitor our images using tools such as **Docker Scout** and **Snyk**. While internal configurations are not fully public, users can perform similar high-level verifications using tools like Docker Desktop.

#### Vulnerability & Freshness Management
*   **Zero Vulnerability Goal**: As of version 114.1.0, Jpsonic's Alpine-based image achieved **zero vulnerabilities**. While we cannot guarantee this state at all times, we are committed to maintaining this high standard of image quality.
*   **Comprehensive Dependency Management**: Starting with v114.1.1, we have expanded our "Freshness Management Strategy." We now proactively ensure that both project dependencies and Maven plugins are kept up-to-date with the latest publicly available versions to minimize security risks and maximize performance.


## Other information

Github Actions settings exist in [workflows](https://github.com/jpsonic/jpsonic/tree/master/.github/workflows). More specific usage examples can be found here.






