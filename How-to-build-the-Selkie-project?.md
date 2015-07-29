# How to build the Selkie project?
## Bamboo
Bamboo is used as a build server with custom scripts:
* to take care of all the version numbers in the Selkie NuGet packages
* to use ReSharper to check for issues 
* to run test for NUnit, XUnit and Specflow
* to calcluate code coverage using OpenCover
* to push NuGet packages to ProGet

## Private NuGet Repository
- ProGet is used as a NuGet repository

## Private Git Server
- Bonobo Git Server

### Bamboo Details

The Bamboo build server contains quite a few build projects. The image below shows all the projects.

![Overview - All Projects](https://github.com/tschroedter/Selkie/blob/master/Images/Bamboo/Overview%20-%20All%20Projects.png)

A typical Selkie project which creates a NuGet package contains the following Bamboo Tasks:
* Checkout Code
* Search For Lost Files
* NuGet – Create Missing Project Folders
* NuGet – Restore Packages
* NuGet – Update Version 
* NuGet – Update Selkie Packages To Latest
* NuGet – Update Dependencies
* Update Assembly Version
* Check For ReSharper Issues
* Clean Debug Build
* Run All Tests
* Test Parser
* Code Coverage 
* Clean Release Build
* Tagging (still a todo)
* Bamboo Deploy

The Selkie Aco project looks like this:

![Selkie Aco](https://github.com/tschroedter/Selkie/blob/master/Images/Bamboo/Selkie%20Aco.png)

#### Task Descriptions 

**Checkout Code**
- Checkout the source code from Bonobo Git server

**Search For Lost Files**
- Make sure all the files in the repository belong to a project. Any file not belonging to a project stops the build.

**NuGet – Create Missing Project Folders**
- Creates missing folders in the NuGet project in the solution: lib\net45 and content.
You can add these folders manually to the NuGet project but half the time I forgot to do it. So, I added this task.

**NuGet – Restore Packages**
- Gets all the NuGet packages from private repository hosted by ProGet.

**NuGet – Update Version**
- Sets the version in the package.nuspec file in the NuGet project in the solution. – Means I don’t have to manually update the NuGet version for this project. I just use the Bamboo version number and copy it into the package.nuspec file.

**NuGet – Update Selkie Packages To Latest**
- Update the used NuGet packages used in the solution to the latest version available on the private/local repository.

**NuGet – Update Dependencies**
- Update the dependencies of the NuGet project to the ones currently used in the solution. This updates the package.nuspec file’s package dependencies with the information from the packages.config file.

**Update Assembly Version**
- Update the assembly version number in all AssemblyInfo.cs files.

**Check For ReSharper Issues**
- Any issue stops the build!

**Clean Debug Build**
- Builds the solution in Debug mode.

**Run All Tests**
- Runs all the NUnit and XUnit tests in the solution. The PowerShell script checks all DLLs and automatically detects if it contains NUnit or XUnit test and run the tests.

**Test Parser**
- Creates a test report.

**Code Coverage**
- A minimum of 90% code coverage is required or the build fails. – OpenCover is doing the checking.

**Clean Release Build**
- Builds the solution in Release mode.

**Bamboo Deploy**
- Deployment of the created NuGet package to the private/local repository.

