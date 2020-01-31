1. Create a new repository if needed. Initiate it with a .gitignore file for VisualStudio and a License file for Apache version 2.0. If not goto step 7
2. Clone the repository to your local machine git the command `git clone <url-to-repository>`
3. Create a new .NET Standard Class Library project in the right programming language and place it the folder of your cloned repository. 
4. Make sure that there is no extra folders for the project files and the solution files.
5. Under properties for the project set the target frame work to .NET Standard 2.0 or lower if possible.
6. If it is a Visual Basic project make sure to blank out the Root namespace under the project properties.
7. Copy the files from the PxWeb repository into your new project.
8. Make a initial commit with all the added files.
9. Correct any errors without breaking the comparability and document this changes in the wiki page [Conversion to netstandard fixes](Conversion-to--netstandard-fixes.md) and commit your fixes one at a time.
10. in the netstandard branch of PxWeb replace the references to the old assemblies with the reference to your newly created and try to run it and see if it works.
11. Set the version to 1.0.0.0
12. Add the following row the the proj-file.
`<TargetFrameworks>netstandard2.0;net461</TargetFrameworks>
<AllowedOutputExtensionsInPackageBuildOutputFolder>$(AllowedOutputExtensionsInPackageBuildOutputFolder);.pdb</AllowedOutputExtensionsInPackageBuildOutputFolder>`
13. Create a nuget package and deply it
14. in the netstandard branch of PxWeb replace the references to the assembly so that it refrence the newly created nuget package.
