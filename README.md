# .NET runtime version in Directory.Build.props

This project reproduces [Renovate issue 18434](https://github.com/renovatebot/renovate/issues/18434).

## Current behavior

`Directory.Build.props` sets `RuntimeFrameworkVersion` to `10.0.14`. From this directory, run `dotnet msbuild Directory.Build.props -getProperty:RuntimeFrameworkVersion` to see the value MSBuild reads.

Run `LOG_LEVEL=debug renovate --platform=local --dry-run=extract`. The NuGet manager does not extract a dependency from this file.

## Expected behavior

The NuGet manager should extract `dotnet-runtime` at `10.0.14` using the `dotnet-version` datasource. Available runtime updates should change the version in `Directory.Build.props`.
