# Release the NuGet package

Pull requests and changes to the library on `main` build and inspect the package.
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

Update the library project version, merge it to `main`, and tag that merged commit
`v<version>` using the same version. Push the tag to GitHub, then verify the NuGet
workflow and the package listing. A normal PR or merge does not publish a package.
