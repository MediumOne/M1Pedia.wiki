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
7. Port Bindings
    * **Export services via port binding** - 12 factor apps are self-contained - they do not need an external web server to injected into the execution environment. So they package Tomcat or other networking libraries and open up a port? 
    * "Make JAR not WAR" - Josh Long. 
8. Concurrency
    * **Scale out via the process model** - Applications should be able to scale out processes or threads for parallel execution of work in an on-demand basis. 
    * Scaling out multiple threads is obvious. Are these OS processes? Can one Java app spawn multiples processes?
    * 12 factor apps must also be able to scale out horizontally and handle requests load-balanced to multiple identical running instances of an application.
9. Disposability
    * **Maximize robustness with fast startup and graceful shutdown** - 12 factor apps are designed to be disposable. They can be stopped at any time during process execution and gracefully handle the disposal of processes.
    * Processes of an application should minimize start-up time - they should start within seconds and begin to process incoming requests. This helps to scale out app instances to respond to increased load during high-volume  traffic spike.
10. Dev/Prod Parity
    * **Keep development, staging and production as similar as possible** - The 12-factor app should prevent divergence between development and production. Be mindful of three gaps - 
    * **Time gap**: Develops should expect development changes to be quickly deployed into production.
    * **Personnel gap**: Developers who make a code change are closely involved with its deployment into production and close monitor the behavior after change.
    * **Tools gap**: Each environment should mirror technology and framework choices in order to limit unexpected behavior due to small inconsistencies.
11. Logs
    * **Treat logs as event streams** - What is an event stream? Apps should not attempt to manage storage of their own log files. Collection and archival should instead be handled by the execution environment. Where is the code that takes care of collecting and archiving logs? Is is part of the app source code repo?
12. Admin Processes
    * **Run admin/management tasks as one-off processes** - Sometimes one-off administrative tasks need to be run (like DB migrations). These are called admin processes. They need to be checked-in to source code to maintain consistency between environments.