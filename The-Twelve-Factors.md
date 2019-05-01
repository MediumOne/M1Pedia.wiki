### About
Notes on [The Twelve Factors](https://12factor.net/)

### Notes
1. Codebase
    * **One codebase tracked in revision control, many deploys.** - Do not re-build source to deploy in different environments (QA build vs prod build vs Customer X build). You build only once to deploy anywhere.
2. Dependencies
    * **Explicitly declare and isolate dependencies** - All dependencies must be declared explicitly and downloaded from an artifact repository. Don't rely on "implicit system-wide dependencies". 
3. Config
    * **Store config in the environment** - Application code should be strictly separated from configuration. Application settings like connection strings, credentials or hostnames of web services should be stored environment variables. Any divergence in your application from environment to environment should be stored in the environment and not with the application.
4. Backing Services
    * **Treat backing services as attached resources** - Example of backing services are databases, API-driven RESTful web services, mail server or FTP server. Don't code specifically for these? "A deployment of a 12-factor app should be able to swap out an embedded SQL database in testing environment with an external MySQL databased hosted in staging env without making changes to the application code."
5. Build, Release, Run
    * **Strictly separate build and run stages**
    * **Build stage** - compiles source code and bundles it into a package called "a build"
    * **Release stage** - Adds configuration to the build to create a release package. Release package is stored in a folder that the release management tool can pickup. The folder also contains previous release to which it can rollback.
    * **Run stage** - Runs the application in the execution environment for a selected release.
6. Processes
    * Execute the app as one or more stateless processes - 12 factor apps are stateless in a "share-nothing architecture". The only persistence is though a backing service. They don't store state on a local filesystem in the execution environment. Litmus test for statelessness: execution environment can be torn down and recreated without any loss of data.
    * Are these "execution environment" containers? Is that how containers came about?
