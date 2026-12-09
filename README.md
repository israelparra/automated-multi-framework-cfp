# AMF-CFP — Automated Multi-Framework COSMIC Function Points

Measures the **functional size of Java applications in COSMIC Function Points (CFP, ISO/IEC 19761)** by statically analyzing compiled **bytecode**. You don't need to read the source or bring in a certified measurer: point the tool at a project and get a JSON report.

Supports **Spring Boot**, **Jakarta EE** and **Quarkus**, and measures whole **microservice architectures** service by service.

![AMF-CFP measuring spring-petclinic-microservices: 4 services, 41 CFP in total](docs/demo.gif)

▶ **[Watch the full demo on YouTube](https://www.youtube.com/watch?v=aOQMl-zEzC4)** (5 min, Spanish)

---

## Results

| | |
|---|---|
| **Accuracy** | **96.9%** against expert manual measurement |
| **Exact match** | **14 of 20** benchmark applications |
| **Validation** | 30 software practitioners |
| **Published** | CONISOFT 2026, forthcoming in the IEEE Computer Society proceedings |

Built as the research artifact of an M.S. in Engineering Sciences thesis at the Instituto Tecnológico de Sonora (2024–2026).

## What it measures

COSMIC counts the **data movements** of every functional process. Each one is worth exactly 1 CFP:

| Movement | Meaning | Detected from |
|---|---|---|
| **Entry (E)** | Data enters from a user | REST endpoints (`@GetMapping`, `@PostMapping`, JAX-RS `@Path`…) |
| **Exit (X)** | Data leaves to a user | Endpoint responses |
| **Read (R)** | Data read from storage | JPA, Spring Data, Panache, JDBC calls |
| **Write (W)** | Data written to storage | `save`, `persist`, `delete`, update queries |

`Total CFP = Entries + Exits + Reads + Writes`

## How it works

For each project found under the given path, the tool:

1. **Scans** the folder and **detects the framework** (Spring Boot, Jakarta EE or Quarkus).
2. **Builds** the project with its own build tool (Maven or Gradle), or reuses an existing JAR/WAR.
3. **Prepares the artifact** by extracting and indexing every class file.
4. **Analyzes the bytecode** with ASM 9.6 and Java Reflection. It finds controllers, services and repositories, walks the call graph recursively (with cycle detection) and classifies each data movement.
5. **Exports a JSON report** with the CFP of each service and the system total.

Framework boundaries and persistence heuristics live in JSON files under `config/`, so you can add support for a new framework without changing code.

### Architecture

The tool is split into 10 decoupled subsystems, built with the Strategy, Adapter and Factory patterns:

| # | Subsystem | Interface | Responsibility |
|---|---|---|---|
| 01 | Orchestrator | CLI entry point | Runs the pipeline and builds the report |
| 02 | Project Scanner | `IProjectScanner` | Finds projects, JARs and WARs |
| 03 | Framework Detector | `IFrameworkDetector` | Identifies Spring Boot / Jakarta EE / Quarkus |
| 04 | Build & Compilation | `IBuildExecutor` | Compiles sources when needed |
| 05 | Artifact Preparation | `IArtifactPreparator` | Extracts and indexes class files |
| 06 | COSMIC Core Engine | `ICosmicAnalyzer` | Traverses the call graph and counts movements |
| 07 | Framework Abstraction Layer | `IFrameworkStrategy` | Framework-specific strategies |
| 08 | Lambda Annotation Module | `@CosmicLambda` | Movements hidden inside lambdas |
| 09 | Configuration | `IConfigurationLoader` | Loads JSON boundary rules |
| 10 | Persistence Heuristic Engine | `IPersistenceHeuristicEngine` | Classifies persistence calls as Read or Write |

```
.
├── pom.xml                  # Analyzer
├── config/
│   ├── common/              # Boundaries shared by all frameworks
│   └── frameworks/          # Spring Boot and Jakarta EE boundaries
├── src/main/java/com/emir/analyzer/
│   ├── orchestrator/        # Entry point (SpringJarAnalyzer)
│   ├── scanner/  detector/  build/  artifact/
│   ├── framework/           # Framework adapters and strategies
│   ├── engine/              # COSMIC counting engine
│   ├── heuristics/          # Persistence heuristics
│   └── config/  annotations/  utils/
└── cosmic-annotations/      # Library with the @CosmicLambda annotation
```

| Framework | How it is analyzed |
|---|---|
| **Spring Boot** | Spring Boot adapter: `@RestController`, Spring Data, Feign, RestTemplate, WebClient |
| **Jakarta EE** | Jakarta EE adapter: JAX-RS, CDI, EJB, JPA |
| **Quarkus** | Detected automatically and analyzed with the Jakarta EE adapter (JAX-RS, CDI, Panache, REST Client). The console shows `Framework: Jakarta EE`. |

**Known limitation:** static analysis can't see data movements inside Java lambdas. For those cases, annotate the method with `@CosmicLambda` (from `cosmic-annotations`) to declare them explicitly.

## Requirements

- Java 17 or later (**Java 17 recommended**)
- Maven 3.9+

> The tool compiles the measured project with the active JDK. Older projects (for example, Java 11 with old Lombok versions) don't compile on Java 21, and their services are left out of the count. Java 17 handles both old and recent projects (Spring Boot 3/4, Quarkus 3).
>
> PowerShell, for the current window only:
> ```powershell
> $env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
> $env:Path = "$env:JAVA_HOME\bin;$env:Path"
> ```

## Build

`cosmic-annotations` isn't on Maven Central, so install it locally first:

```bash
mvn -f cosmic-annotations/pom.xml install
mvn package
```

This produces `target/spring-analyzer-2.0-REFACTORED.jar`.

## Usage

Run it **from the repository root**, because the `config/` files are loaded relative to the working directory:

```bash
java -jar target/spring-analyzer-2.0-REFACTORED.jar -p /path/to/projects -o /path/to/output
```

| Option | Description |
|---|---|
| `-p`, `--project` | A project, or a root folder with several projects |
| `-o`, `--output`  | Folder where reports are written |
| `-c`, `--config`  | Custom boundary file (optional) |
| `-s`, `--scan`    | Packages to scan (optional) |

The report is saved as `<project-name>.json`. Example for [spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices):

```json
{
  "projectName" : "spring-petclinic-microservices-main",
  "totalCFP" : 41,
  "microservices" : [ {
    "name" : "spring-petclinic-customers-service",
    "totalCFP" : 27,
    "movements" : { "entries" : 8, "exits" : 6, "reads" : 9, "writes" : 4 },
    "cfpByClass" : {
      "org.springframework.samples.petclinic.customers.web.PetResource" : 15,
      "org.springframework.samples.petclinic.customers.web.OwnerResource" : 12
    }
  }, {
    "name" : "spring-petclinic-vets-service",
    "totalCFP" : 3,
    "movements" : { "entries" : 1, "exits" : 1, "reads" : 1, "writes" : 0 }
  } ]
}
```
_Excerpt. The full report also includes genai-service (2 CFP) and visits-service (9 CFP)._

### From IntelliJ IDEA

1. **File → New → Project from Version Control**, then paste this repository's URL.
2. **File → Project Structure → Project → SDK:** choose **JDK 17**.
3. Run `mvn -f cosmic-annotations/pom.xml install` once in the terminal, then **Reload All Maven Projects**.
4. Open `src/main/java/com/emir/analyzer/orchestrator/SpringJarAnalyzer.java` and run it once. With no arguments it prints the help.
5. In **Run → Edit Configurations → SpringJarAnalyzer**:
   - **Program arguments:** `-p "C:\path\to\project" -o "C:\path\to\output"`
   - **Working directory:** the repository root (the default). Any other folder won't find `config/`.
6. Run it again.

## Publications

- **Automated COSMIC functional size measurement via static analysis of bytecode.** CONISOFT 2026, the 14th International Conference on Software Engineering Research and Innovation, Zacatecas, México. Forthcoming in the IEEE Computer Society proceedings.
- **Understanding and implementing the COSMIC method: an empirical study.** AVIIES 2025, the 15th Symposium on Engineering Research Advances in Sonora.

## Author

**Israel Parra Cámara**, Backend Software Engineer
[GitHub](https://github.com/israelparra) · [LinkedIn](https://www.linkedin.com/in/israelparracamara)
