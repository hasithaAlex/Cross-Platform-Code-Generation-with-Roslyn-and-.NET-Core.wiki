**Welcome to the Cross-Platform-Code-Generation-with-Roslyn-and-.NET-Core wiki!**

* .NET Core no longer support the project.json file format, but instead support the more common .csproj file format with MSBuild.

**Scaffolding a .NET Core Application in C#**
With .NET Core, you can create Console applications and Web applications. For Web applications, Microsoft is making more templates available, besides the ASP.NET Core template, as .NET Core goes forward on its roadmap. Because Visual Studio Code is a lightweight editor, it doesn’t provide project templates as Visual Studio does. 

**Adding the Roslyn NuGet Packages**
As you might know, the Roslyn APIs can be consumed by installing some NuGet packages from the Microsoft.CodeAnalysis hierarchy. Before installing these packages, it’s important to clarify how the Roslyn APIs fit into the .NET Core system. If you’ve ever worked with Roslyn on the .NET Framework, you might be used to taking advantage of the full set of Roslyn APIs. .NET Core relies on .NET Standard libraries, which means that only the Roslyn libraries that support .NET Standard can be consumed in .NET Core. At the time of this writing, most of the Roslyn APIs are already available to .NET Core, including (but not limited to) the Compiler APIs  (with the Emit and Diagnostic APIs) and the Workspaces APIs. Only a few APIs are not yet portable, but Microsoft is investing hugely in Roslyn and .NET Core, so it’s reasonable to expect full .NET Standard compatibility in future releases. A real-world example of a cross-platform application that runs on .NET Core is OmniSharp (bit.ly/2mpcZeF), which leverages the Roslyn APIs to empower most of the code editor features, such as completion lists and syntax highlighting.

<pre>
-ItemGroup-
  ...
  -PackageReference Include="Microsoft.CodeAnalysis.CSharp"
    Version="2.0.0 " /-
  -PackageReference Include="System.Runtime.Loader" Version="4.3.0" /-
-/ItemGroup-
</pre>

Note that adding a reference to the Microsoft.CodeAnalysis.C­Sharp package allows you to access the C# compiler’s APIs, and that the System.Runtime.Loader package is required for Reflection and will be used later in the article.

**Code Analysis: Parsing Source Text and Generating Syntax Nodes**
The first example is about code analysis, and demonstrates how to parse source code text and generate new syntax nodes. For instance, imagine you have the following simple business object and you want to generate a View Model class based on it:

<pre>
namespace Models
{
  public class Item
  {
    public string ItemName { get; set }
  }
}
<pre>