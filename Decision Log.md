Here, we log the various decisions we have made about the MiniTwit development, deployment, and maintenance.

# Choice of CI/CD platform

- We have chosen GitHub actions
- Since our version control is already facilitated on Github, it makes a lot of sense to locate the CI/CD pipeline in close proximity to the changing code.
- For example, we can implement an automated build-and-test procedure, that is triggered both when a Pull Request and when a new version is released. 
- Currently, we have a build-and-test procedure that is required to pass for a Pull Request to be approved.
- Furthermore, once a pull-request is successfully submitted, a secondary procedure creates a new release, packages it into a Docker image, and deploys it to the VM.

# Choice of Deployment Target and Virtualization

- We have chosen to an Azure VM.
- We are aware that Azure is a PaaS, but we will not take advantage of this, to the best of our ability.
  - We chose Azure since we were not able to successfully create accounts on DigitalOcean, while Azure very quickly granted us student credits.
- An advantage of Docker is that SDK's are provided for many languages.
- Our VM deployment script was relatively easy to write in C# because of this.
  - It should be noted that the deployment script is not currently fully functional, and needs additional work, as of 25th of March, 2024.



# Framework Choice

We chose to base our refactoring on ASP.NET Core Razor pages for the following reasons:

- Multiple group members are familiar with C# and ASP.NET
- All group members are familiar with OOP
- Razor Pages are relatively simple to implement and have a good separation of concerns
- Since we are in the .NET world, we can widely expand our system later in the course; we are not constrained to a small framework, and as such, we won't have to change much to scale up the system.
- ASP.NET comes with EF Core, which allowed us to use the database mostly without writing SQL-code, which made implementing the data layer a quick affair.
- It is scalable performance-wise.
- There is continuous development and improvements to .NET from Microsoft side.
- There are lots of libraries (nuGet packages) to help implement new features.
- It is open-source.
- It uses C# which has a well known syntax, so it is a familiar experience.

# Decisions taken during rewrite from Flask
- We have decided to keep the current database, so we have all the current twits.
- But, we are not going to support logging in to the users that are currently on the database.
	- The DB uses a format specific to Flask that is difficult to parse.
	- Furthermore supporting the current users would require supporting different hashing algorithms, creating a bespoke authentication system and hindering security.
