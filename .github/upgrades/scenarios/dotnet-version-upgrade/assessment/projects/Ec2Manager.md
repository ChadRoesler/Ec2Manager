# Ec2Manager\Ec2Manager.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** AspNetCore
- **Dependencies**: 0
- **Dependants**: 0
- **Number of Files**: 88
- **Number of Files with Incidents**: 9
- **Lines of Code**: 3470
- **Estimated LOC to modify**: 26+ (at least 0.7% of the project)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["Ec2Manager.csproj"]
        MAIN["<b>📦&nbsp;Ec2Manager.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/Ec2Manager.md"
    end

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 14 | High - Require code changes |
| 🟡 Source Incompatible | 12 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 15183 |  |
| ***Total APIs Analyzed*** | ***15209*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| Microsoft.AspNetCore.Authentication.OpenIdConnect | 8.0.15 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.Extensions.Logging.Debug | 8.0.1 | 10.0.16 | 🟡 Potential | NuGet package upgrade is recommended |
| Microsoft.Identity.Web | 3.8.3 | 4.18.0 | 🔵 Optional | NuGet package contains security vulnerability |
| Microsoft.VisualStudio.Web.CodeGeneration.Design | 8.0.7 | 10.0.3 | 🟡 Potential | NuGet package upgrade is recommended |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

