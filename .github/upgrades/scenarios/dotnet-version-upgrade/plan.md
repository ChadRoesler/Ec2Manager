# .NET Version Upgrade Plan

## Overview

**Target**: Upgrade the Ec2Manager solution from .NET 8 to .NET 10 LTS.
**Scope**: One SDK-style ASP.NET Core project, approximately 3,470 lines of code.

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | The solution has one modern .NET project and no project dependency graph to migrate in stages. |
| Unsupported API Handling | Fix Inline | The upgrade is modern-to-modern, and the 26 flagged API findings are concentrated in a small project. |
| Logging Framework | Migrate to Microsoft.Extensions.Logging | Application code already uses ILogger<T>; updating its log4net provider aligns the integration with net10.0 while preserving configured outputs. |

## Tasks

### Selected Strategy
**All-at-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: One SDK-style project targeting net8.0, with no project dependency graph.

### 01-upgrade-ec2manager: Upgrade Ec2Manager to .NET 10

Upgrade the `Ec2Manager` ASP.NET Core project from net8.0 to net10.0. Update `Microsoft.AspNetCore.Authentication.OpenIdConnect` to 10.0.16, `Microsoft.VisualStudio.Web.CodeGeneration.Design` to 10.0.3, `Microsoft.Identity.Web` to 4.18.0, and `Microsoft.Extensions.Logging.Log4Net.AspNetCore` to 10.0.0. Remove the redundant `Microsoft.Extensions.Logging.Debug` reference, which is included by the shared framework. Restore the code-generation tool's vulnerable `NuGet.Packaging` and `NuGet.Protocol` dependencies to patched 6.12.5 versions. Resolve the 26 framework/API compatibility findings inline, including the configuration binder and OpenID Connect usages.

The app already uses `ILogger<T>` and log4net as its configured provider; preserve the existing debug and rolling-file outputs while aligning the provider and its transitive log4net package with net10.0. Verify the installed .NET SDK and repository framework configuration as part of this atomic project upgrade.

**Done when**: Ec2Manager targets net10.0; all package audit findings are cleared; the redundant debug logging reference is removed; existing logging outputs remain configured; and all flagged API incompatibilities compile successfully.

### 02-final-validation: Validate the upgraded solution

Run restore, build, and the available automated tests for the entire solution after the atomic upgrade. Resolve any regressions introduced by the framework, package, API, or logging changes and confirm the final dependency graph is consistent with the target framework.

**Done when**: The full solution restores and builds successfully with no warnings or errors, all available tests pass, and no package vulnerability identified by the assessment remains unresolved.
