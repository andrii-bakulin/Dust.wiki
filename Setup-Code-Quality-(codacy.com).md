## Code Quality by codacy.com

### Disable patterns

- Require to disable next code patterns in tool `Sonar C# 8.12`:
  - Control structures should use curly braces (`SonarCSharp_S121`)
  - Sections of code should not be commented out (`SonarCSharp_S125`)
  - "out" and "ref" parameters should not be used (`SonarCSharp_S3874`)
  - Unused assignments should be removed (`SonarCSharp_S1854`)
  - Parameters should be passed in the correct order (`SonarCSharp_S2234`)
  - Redundant modifiers should not be used (`SonarCSharp_S2333`)


### Ignore files & folders:

- Assets/DustDependency/*
- Assets/Dust/CHANGELOG.md
- Assets/Dust/LICENSE.md
