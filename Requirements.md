
## Overview

This page outlines the system requirements and memory configurations for Jpsonic. While Jpsonic maintains the lightweight deployment typical of Subsonic-based servers, initial scan speeds are heavily influenced by your hardware performance and settings. If you are looking for optimal performance, please consider the following recommendations.

### System Requirements

Jpsonic is designed to remain lightweight, with requirements comparable to legacy servers such as Subsonic and Airsonic.

#### Hardware Prerequisites

*   **CPU**: Similar to Subsonic/Airsonic requirements. An Intel Celeron J4025 (2-core, 2.00 GHz) or higher is recommended.
*   **Memory**:
    *   **Standalone**: Minimum 512 MB physical RAM (plus additional memory for JVM child processes).
    *   **Docker**: Minimum 896 MB physical RAM.

#### Platforms & Supported Versions

**1. Standalone**
*   **OS**: Any operating system capable of running Java.
*   **Java**: Java 21 or later (Compatibility confirmed up to Java 26).

**2. Application Server (Servlet Container)**
Requires a Java environment (as above) and a container supporting **Servlet 6.1**. Verified environments include:
*   **Apache Tomcat**: 11.0.x
*   **Jetty**: 12.1.x

**3. Docker**
*   No manual configuration of Java, Application Servers, or FFmpeg is required; the latest versions are always bundled in the image.
*   A [production.synology.yml](https://raw.githubusercontent.com/tesshucom/jpsonic/master/install/docker/production.synology.yml) is provided. While optimized for Synology NAS, it is also compatible with standard Linux environments.

#### Important Notes

Due to the nature of the application, we strongly recommend minimizing or disabling swap usage. Jpsonic's memory footprint is optimized with this in mind.

*   **For Linux**:
    *   Setting **swappiness to 10 or less** is highly recommended. High swap usage significantly impacts scan speeds. Jpsonic has been verified to operate within a swappiness range of 1 to 60.
    *   Alternatively, consider using Docker. The provided `production.synology.yml` specifies `swappiness: 1` by default.

### Memory Requirements

Memory consumption scales with the number of tracks in your library.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/fd410e91-2a8e-4848-b7ea-f83efa2731e0)

When configuring Java, ensure that **Xms** and **Xmx** are set to the same value. Below is a minimal Java command example:

```bash
java -Xms512m -Xmx512m -XX:MaxGCPauseMillis=500 -jar jpsonic.war
```

### Garbage Collector Selection

## Java 27 and later

No explicit garbage collector selection is required. G1 GC is selected by default on all platforms.

```bash
java -Xms512m -Xmx512m -XX:MaxGCPauseMillis=500 -jar jpsonic.war
```

## Java 26 and earlier

The JVM automatically selects a garbage collector based on the available resources. For CPUs equivalent to or faster than the Intel Celeron J4025, G1 GC is recommended.

```bash
java -Xms512m -Xmx512m -XX:+UseG1GC -XX:MaxGCPauseMillis=500 -jar jpsonic.war
```

## Java 26 and earlier on low-performance machines

On low-performance CPUs (below the Intel Celeron J4025), Serial GC may be more efficient in some cases. If you choose Serial GC, carefully monitor CPU utilization and processing times.

```bash
java -Xms512m -Xmx512m -XX:+UseSerialGC -XX:MaxGCPauseMillis=500 -jar jpsonic.war
```

You can verify which GC is currently active through the Jpsonic web interface.

![image](https://github.com/jpsonic/jpsonic/assets/27724847/634ea0f7-11df-4abc-8928-f730a62bfe53)

## Typical Platform Example: Synology Plus Series

Jpsonic is primarily tested on the Synology DS220+ using Docker, ensuring high compatibility with the Synology Plus series. The provided [production.synology.yml](https://githubusercontent.com) is optimized for the DS220+ default configuration but can easily be adapted for general Linux environments with minor adjustments.

<details>
<summary>DS220+ Memory Configuration Example</summary>

The following diagram illustrates the recommended memory allocation for the DS220+:

![243127031-6bda773b-307c-4397-b580-d7f713d332e2](https://github.com/jpsonic/jpsonic/assets/27724847/e6a7b4ac-d535-4892-a31d-29158bd7b66d)

</details>

### Why DS220+?

The DS220+ was chosen as a benchmark for several reasons:

*   **Optimal Cost-Performance**: As an entry-level Plus series model, it offers an excellent balance between performance and price. The total cost (unit, 4TB HDD, and 8GB RAM upgrade) is roughly equivalent to a five-year subscription to a major music streaming service.
*   **Docker Compatibility**: The Plus series is the standard choice for running Docker on Synology. Since the DS220+ is a widely-used model, ensuring Jpsonic runs well here guarantees compatibility across the entire Plus series lineup.
*   **Efficient CPU & GC Selection**: The DS220+ CPU is highly power-efficient, keeping long-term maintenance costs low. Depending on the allocated JVM memory, it sits perfectly between legacy and high-spec environments, typically utilizing G1 GC (or Serial GC if memory is limited).
*   **Library Capacity**: Even accounting for the DSM (OS) footprint, a 4TB HDD can manage approximately 100,000 FLAC tracks (avg. 5 mins each).
    *   **Scan Speed**: As of version 112.2.3, an initial scan of 100,000 tracks takes approximately 8 minutes on this hardware. (Note: Performance may be affected by platform-side caching).
    *   **Scalability**: While 100K tracks is a conservative estimate, standard memory can handle up to 130K tracks depending on the format and metadata. Increasing RAM allows for even larger libraries.

