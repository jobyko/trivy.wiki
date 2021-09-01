## Sample projects to assess Trivy:

         1. Be-Secure/Be-Secure

         2. squidfunk/mkdocs-material


## Security Scan reports.

1. Scanned for Dockerfile

       2021-09-01T06:54:16.220Z	INFO	Detected config files: 1

       Dockerfile (dockerfile)
       =======================
       Tests: 11 (SUCCESSES: 10, FAILURES: 1, EXCEPTIONS: 0)
       Failures: 1 (HIGH: 1)

        +---------------------------+------------+-----------+----------+------------------------------------------+
        |           TYPE            | MISCONF ID |   CHECK   | SEVERITY |                 MESSAGE                  |
        +---------------------------+------------+-----------+----------+------------------------------------------+
        | Dockerfile Security Check |   DS002    | root user |   HIGH   | Specify at least 1 USER                  |
        |                           |            |           |          | command in Dockerfile with               |
        |                           |            |           |          | non-root user as argument                |
        |                           |            |           |          | -->avd.aquasec.com/appshield/ds002       |
        +---------------------------+------------+-----------+----------+------------------------------------------+

2. Scanned for kubernetes config file

         web_deploy.yml (kubernetes)
         ===========================
         Tests: 7 (SUCCESSES: 7, FAILURES: 0, EXCEPTIONS: 0)
         Failures: 0 (HIGH: 0)

3. Scanned for Docker image 
        
        2021-09-01T07:18:01.656Z	INFO	Need to update DB
        2021-09-01T07:18:01.656Z	INFO	Downloading DB...
        23.18 MiB / 23.18 MiB [-----------------------------------------------------------------------------------------------------------------------------------------------------------] 100.00% 1.51 MiB p/s 15s
        2021-09-01T07:18:22.910Z	INFO	Detected OS: alpine
        2021-09-01T07:18:22.910Z	INFO	Detecting Alpine vulnerabilities...
        2021-09-01T07:18:22.932Z	INFO	Number of language-specific files: 0
        2021-09-01T07:18:22.932Z	WARN	This OS version is no longer supported by the distribution: alpine 3.10.7
        2021-09-01T07:18:22.932Z	WARN	The vulnerability detection may be insufficient because security updates are not provided

        alpine:3.10.7 (alpine 3.10.7)
        =============================
        Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 1)

        +------------+------------------+----------+-------------------+---------------+---------------------------------------+
        |  LIBRARY   | VULNERABILITY ID | SEVERITY | INSTALLED VERSION | FIXED VERSION |                 TITLE                 |
        +------------+------------------+----------+-------------------+---------------+---------------------------------------+
        | apk-tools  | CVE-2021-36159   | CRITICAL | 2.10.4-r2         | 2.10.7-r0     | libfetch before 2021-07-26, as        |
        |            |                  |          |                   |               | used in apk-tools, xbps, and          |
        |            |                  |          |                   |               | other products, mishandles...         |
        |            |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-36159 |
        +            +------------------+----------+                   +---------------+---------------------------------------+
        |            | CVE-2021-30139   | HIGH     |                   | 2.10.6-r0     | In Alpine Linux apk-tools             |
        |            |                  |          |                   |               | before 2.12.5, the tarball            |
        |            |                  |          |                   |               | parser allows a buffer...             |
        |            |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-30139 |
        +------------+------------------+          +-------------------+---------------+---------------------------------------+
        | busybox    | CVE-2021-28831   |          | 1.30.1-r4         | 1.30.1-r5     | busybox: invalid free or segmentation |
        |            |                  |          |                   |               | fault via malformed gzip data         |
        |            |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-28831 |
        +------------+                  +          +                   +               +                                       +
        | ssl_client |                  |          |                   |               |                                       |
        |            |                  |          |                   |               |                                       |
        |            |                  |          |                   |               |                                       |
        +------------+------------------+----------+-------------------+---------------+---------------------------------------+