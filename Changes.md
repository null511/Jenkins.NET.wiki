## 0.3.0
- Updated Wiki.
- Add generics support for Job classes.
  + Currently includes Workflow, FreeStyle, and OrganizationFolder Jobs.
- Add generics support for Build classes.
  + Currently includes Workflow and FreeStyle Builds.
- Add support for getting Jenkins node description. `JenkinsClient.Get()`
- Fix authentication bug on job deletion caused by redirect to primary view not including authorization header.
- Add support for getting Job configuration; useful for cloning Jobs.

## 0.2.3
- Add support for getting existing Jobs.
      
## 0.2.2
- Add support for creating new Jobs.
- Expose underlying XML Node on all Jenkins class models.

## 0.2.1
- Add CSRF crumb support.
