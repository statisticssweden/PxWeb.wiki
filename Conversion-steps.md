1. Create a new repository if needed. Initiate it with a .gitignore file for VisualStudio and a License file for Apache version 2.0. If not goto step 7
2. Clone the repository to your local machine git the command `git clone <url-to-repository>`
3. Create a new .NET Standard Class Library project in the right programming language and place it the folder of your cloned repository. 
4. Make sure that there is no extra folders for the project files and the solution files.
5. Under properties for the project set the target frame work to .NET Standard 2.0 or lower if possible.
6. If it is a Visual Basic project make sure to blank out the Root namespace under the project properties.
7. Copy the files from the PxWeb repository into your new project. Except bin, obj, My Project (VB)/Properties (C#) or project-file.
8. Get references to the new nugets and Log4Net (latest version).
9. Make an initial commit with all the added files.
10. Correct any errors without breaking the comparability and document this changes in the wiki page [Conversion to netstandard fixes](Conversion-to--netstandard-fixes.md) and commit your fixes one at a time.
11. In the netstandard branch of PxWeb replace the references to the old assemblies with the reference to your newly created and try to run it and see if it works. (Not mandatory)
12. In properties for the project under "Package":
- Check "Generate nuget package on build"
- Set Package version to 1.0.0-beta
- Add Description 
- Set Licensing file by browsing to the LICENCE file ("License file for Apache version 2.0")
- Set Project URL to the URL of the project site in Github (e.g. https://github.com/statisticssweden/PCAxis.Menu) 
- Set Repository URL to same as Project URL followed by ".git" (e.g. https://github.com/statisticssweden/PCAxis.Menu.git) 
- Set Repository type to "git"
- Set Tags to "PX"
- Set Assembly version to 1.0.0.0.
13. In properties for the project under "Signing" check "Sign the assembly" and choose file in "Choose strong name key file"
14. Add the following row to the PropertyGroup section of the project-file.
`<TargetFrameworks>netstandard2.0;net461</TargetFrameworks>
<AllowedOutputExtensionsInPackageBuildOutputFolder>$(AllowedOutputExtensionsInPackageBuildOutputFolder);.pdb</AllowedOutputExtensionsInPackageBuildOutputFolder>`
15. Create a nuget package and deploy it. Build in release and the .nupkg-file is created in the bin catalogue for release.
16. Go to nuget.org, login and upload the .nupkg-file, set PC-Axis as the owner.
17. In the netstandard branch of PxWeb replace the references to the assembly so that it refrence the newly created nuget package.
18. Add a MSTest Test Project (.NET Core) to the solution. Give the project the same name as the repository project followed by .UnitTest (For example PCAxis.Core.UnitTest). Select the same programming language as the project it shall test.
19. Add a simple unit test
