# Upgrade Ec2Manager to .NET 10

## Changes

- Retargeted `Ec2Manager.csproj` from net8.0 to net10.0.
- Updated `Microsoft.AspNetCore.Authentication.OpenIdConnect` to 10.0.16, `Microsoft.Identity.Web` to 4.18.0, `Microsoft.VisualStudio.Web.CodeGeneration.Design` to 10.0.3, and `Microsoft.Extensions.Logging.Log4Net.AspNetCore` to 10.0.0.
- Removed the explicit `Microsoft.Extensions.Logging.Debug` reference because the ASP.NET Core shared framework provides it.
- Pinned transitive `NuGet.Packaging` and `NuGet.Protocol` to patched 6.12.5 releases after restore exposed vulnerabilities in 6.12.1. The updated log4net provider resolves log4net 3.3.0 instead of vulnerable 2.0.15.
- Left the existing `ILogger<T>` usage, log4net debug/rolling-file configuration, and output-copy behavior intact. The compatibility analyzer's flagged framework/API usages compile with the updated target and packages; no code API rewrites were required.

## Validation

- .NET 10 project build: successful.
- `dotnet list package --include-transitive --vulnerable`: no vulnerable packages reported; restore produced no audit warnings.
- Visual Studio Test Explorer: 0 tests found for `Ec2Manager`; no test project or test source files were found in the repository search.
- The installed .NET SDK supports net10.0. The baseline project build before changes also succeeded.

## Issues and deviations

- Restore revealed additional transitive advisories not present in the generated assessment: log4net 2.0.15 (GHSA-4f7c-pmjv-c25w) and NuGet.Packaging/NuGet.Protocol 6.12.1 (GHSA-g4vj-cjjj-v7hg). The package changes above clear them.
- The assessment suggested updating `Microsoft.Extensions.Logging.Debug`, but restore reported NU1510 because it is included in the shared framework. The redundant direct reference was removed instead of retained at a higher version.
