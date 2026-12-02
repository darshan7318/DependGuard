# DependGuard v0.1.0-preview

![DependGuard](assets/logo.svg)

Review dependencies before you trust them.

Free closed-source offline policy reviewer for supported Windows x64 systems. Extract the entire archive and launch DependGuard.Desktop.exe or run `DependGuard.exe scan package.json approval.example.json` (replace the example approval list with independently reviewed entries). No separate .NET installation required. CLI exit codes: 0 no indicators, 1 indicators, 2 error.

Approval JSON is an array of objects with Ecosystem (npm or nuget), Name and Version. Direct package.json dependency sections and literal .csproj PackageReference declarations only. DG001 unapproved name; DG002 non-exact version; DG003 alternate source or alias; DG004 version mismatch; DG005 lifecycle hook. Maximum 1 MiB per input, 2000 declarations, 5000 approvals. Duplicate npm keys rejected. Neither package existence nor vulnerability status nor authenticity is verified. No lockfile, transitive, central version, MSBuild condition or import resolution. Reports contain names and exact versions; non-exact specs redacted. Approval list is not authenticated. Unsigned experimental preview; automated build and startup tests passed, interactive clean-machine testing pending.

Release assets become available at https://github.com/darshan7318/DependGuard/releases after publication. Read LICENSE.txt before use.
