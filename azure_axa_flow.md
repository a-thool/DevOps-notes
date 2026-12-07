AXA Build Tools Study Guide
How each technology is built in our pipelines, and which tools are involved. Prepared for interview practice.
The common pattern (all pipelines)
Every pipeline follows the same shape: get the version, pull dependencies through JFrog Artifactory, build, test, run SonarQube, publish JFrog build info and scan, publish the artifact.
• SemVer (version.txt) gives the version as X.Y.Z.
• JFrog Artifactory is our private repository for packages and artifacts.
• Xray (Build Scan) checks for vulnerabilities.
• SonarQube checks code quality.
Java (Maven, YAML pipeline)
Tool: Maven, configured by pom.xml, which lists dependencies and plugins.
mvn clean install runs the Maven lifecycle:
1.  clean deletes the old target/ folder.
2.  validate and compile compile the source.
3.  test runs the unit tests (Surefire with JUnit).
4.  package creates the WAR (or JAR).
5.  verify runs the extra checks.
6.  install copies the package into the local .m2 repository.
(deploy would push to a remote repository.)
In our pipeline, the JFrog Maven task runs the build, so the dependencies come from Artifactory. Sonar analysis follows, then the WAR is copied, renamed and published. The pipeline code is in genericPipeline.yml and build.yml.
.NET (classic pipeline)
Tools: NuGet, dotnet CLI, MSBuild.
1.  NuGet restores packages. In our pipeline this goes through JFrog .NET restore.
2.  dotnet build compiles the code into DLLs using the .csproj files.
3.  dotnet test runs the unit tests.
4.  dotnet publish produces the deployable output, which is stored as the artifact drop.
The version is stamped into the assemblies by the "Set Assembly Manifest Data" step.
Angular (classic pipeline)
Tools: Node 20, npm, ESLint, Angular CLI. package.json and package-lock.json define the dependencies.
1.  npm ci does a clean install from the lockfile (JFrog npm ci pulls from Artifactory).
2.  npm test runs the unit tests.
3.  ESLint checks code style.
4.  npm build library builds the library, most likely with ng build and ng-packagr, and the output goes to dist/.
5.  npm publish pushes the package to Artifactory.
Python (upload only)
Python is only used to upload to the library, and nothing is compiled. In general, such a script needs pip install for its dependencies, then runs and uploads through an API call (for example requests to the Artifactory REST API). If it were a real Python package, the build would be python -m build (creates a wheel) and twine upload.
To verify with the team: what the script actually uploads and how it is called.
