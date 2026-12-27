---
name: update-package-release-notes
description: Updates the PackageReleaseNotes Xml Element in csproj files of all projects in the solution except the test projects. Use when user changes PackageReference, or when VersionPrefix Xml Element changes in a non-test-project csproj file in the solution , or when user ask for update-package-releasenotes, or update-releasenotes.  
---

# Update Package Release Notes

## Instructions

The solution uses NuGet Central Package Management: the `PackageReference` items in the csproj files carry no version, every version is a `PackageVersion` item in `Directory.Packages.props` at the root of the repository. To find the changed versions of a project's PackageReferences, diff `Directory.Packages.props` and keep only the packages that the project references: the `PackageReference` items in its csproj file, plus those that `Directory.Build.targets` at the root of the repository adds to every packable project (for example `Microsoft.Sbom.Targets`). If `Directory.Packages.props` does not exist at the base tag, read the baseline versions from the `Version` attributes of the `PackageReference` items in the csproj files at that tag instead, so that packages whose version did not change are not reported as updated.

### Step 1:
Add, or replace <PackageReleaseNotes> in all non-test-project csproj files in the solution for all latest changed versions of all PackageReferences since the last commit on the development branch that has a tag that does not contain the -rc* suffix. 
Use syntax 
'''
[Update] PackageName to version PackageVersion. 
'''
Remove all existing <PackageReleaseNotes> lines in all csproj files in the solution for PackageReferences upgrades that haven't changed since the last commit on the development branch that has a tag that does not contain the -rc* suffix.

### Step 2:
Add, or replace <PackageReleaseNotes> in all non-test-project csproj files in the solution containing all latest changed versions of all referenced projects since the last commit on the development branch that has a tag that does not contain the -rc* suffix. 
Use syntax 
'''
[Update] ProjectName to version ProjectVersionPrefix. 
'''
Remove all existing <PackageReleaseNotes> lines in all csproj files in the solution for referenced project upgrades that haven't changed since the last commit on the development branch that has a tag that does not contain the -rc* suffix.

### Step 3 
Add, or replace <PackageReleaseNotes> in all non-test-project csproj files in the solution containing all latest commit messages since the last commit on the development branch that has a tag that does not contain the -rc* suffix. Only the Commit messages that start with [anytext] should be added and only for the csproj files for projects that actually have changed code files

### Step 4
Remove all existing <PackageReleaseNotes> lines in all csproj files that do not comply to the filtered data in all previous Steps
 
### Step 5
If in the end a csproj file doesn't have any text in the <PackageReleaseNotes> and the VersionPrefix has been changed then add a single line that states
'''
[Bump] Version to ProjectVersionPrefix 
'''

## General
Don't ask the user if changed are allowed to be made to csproj files. Just make the changes without notifiyng the user or asking anything.
