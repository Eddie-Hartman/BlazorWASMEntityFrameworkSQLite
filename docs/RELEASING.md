# Release the NuGet package

Pull requests to `main` build the package without publishing it.
Only a `v<version>` tag on a commit already in `main` can publish. The tag must
match the package version in the library project.

## One-time setup

1. In this GitHub repository, go to **Settings → Environments** and create
   an environment named `nuget`. Under **Environment secrets**, add
   `NUGET_USER` with your NuGet.org profile username (not your email).
   Restrict deployment to tags matching `v*` if you configure environment rules.
2. Sign in to [NuGet.org Trusted Publishing](https://www.nuget.org/account/trustedpublishing)
   as an account that can publish the package and add a GitHub Actions policy:
   - Repository Owner: `Eddie-Hartman`
   - Repository: `BlazorWASMEntityFrameworkSQLite`
   - Workflow File: `nuget.yml`
   - Environment: `nuget`
   - Package Owner: the account or organization that owns the package

No long-lived API key is needed. The workflow obtains a short-lived key using
[NuGet Trusted Publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing).

## Publish

1. Set an unused version in the [library project](../BlazorWASMEntityFrameworkSQLite/BlazorWASMEntityFrameworkSQLite.csproj) and merge that change to `main`.
2. Pull `main`, tag the merged commit `v<version>` using the same version, and push just that tag.
3. Check the **NuGet package** run in GitHub Actions, then verify the version on NuGet.org.

If the pack job fails on the tag, check that the tag matches the project version
and points to a commit on `main`. If Trusted Publishing fails, check the profile
username, workflow filename, and environment in the policy before rerunning.
