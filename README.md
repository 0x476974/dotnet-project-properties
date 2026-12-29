# How do I set up my .NET projects?

I mainly work with four types of .NET projects:

1. Class Library
2. Console Application
3. WPF Application
4. Console Application for Tests

Before getting started, let's look at the common [versioning](https://github.com/0x476974/standard-version-style/tree/main/csharp-project "versioning") practices for .NET projects.

## 1. Class Library
```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<PqEdition>1</PqEdition>
		<PqModification>1</PqModification>
		<PqProjectUrl>https://pxoqxo.github.io/</PqProjectUrl>
		<PqRepositoryUrl>https://github.com/pxoqxo</PqRepositoryUrl>
	</PropertyGroup>

	<PropertyGroup>
		<TargetFramework>net8.0</TargetFramework>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<Version>$(PqEdition).$(PqModification).0.0</Version>
		<PackageVersion>$(PqEdition).$(PqModification).0.0</PackageVersion>
		<FileVersion>$(PqEdition).$(PqModification).0.0</FileVersion>
		<AssemblyVersion>$(PqEdition).$(PqModification).0.0</AssemblyVersion>
		<InformationalVersion>$(PqEdition).$(PqModification).0.0</InformationalVersion>
		<IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
		<Authors>pxoqxo</Authors>
		<Company>pxoqxo</Company>
		<PackageProjectUrl>$(PqProjectUrl)</PackageProjectUrl>
		<RepositoryUrl>$(PqRepositoryUrl)</RepositoryUrl>
		<RepositoryType>git</RepositoryType>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DebugType>portable</DebugType>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DebugType>none</DebugType>
	</PropertyGroup>

</Project>

```

My class libraries are always cross-platform.

If a library is platform-specific or cross-platform but requires OS-specific API calls, I will still generate a single portable library.

Here is how I currently handle OS-specific code across multiple operating systems within a portable library.

```csharp
using System.Runtime.Versioning;

[assembly: SupportedOSPlatform("windows")]
[assembly: SupportedOSPlatform("linux")]
```

OR

```csharp
if (OperatingSystem.IsWindows())
{
    // Windows logic
}
else if (OperatingSystem.IsLinux())
{
    // Linux logic
}
else if (OperatingSystem.IsMacOS())
{
    // macOS logic
}
```

OR

```csharp
#if WINDOWS
    // Windows-specific API calls
#elif ANDROID
    // Android-specific API calls
#elif IOS || MACCATALYST
    // Apple-specific API calls
#elif LINUX
    // Linux-specific logic (if custom-defined in .csproj)
#else
    // Fallback cross-platform code
#endif
```

## 2. Console Application
```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<PqEdition>1</PqEdition>
		<PqModification>1</PqModification>
		<PqNamespace>_2faConsole</PqNamespace>
		<PqMassBuild>false</PqMassBuild>
	</PropertyGroup>

	<PropertyGroup>
		<OutputType>Exe</OutputType>
		<TargetFramework>net8.0</TargetFramework>
		<RootNamespace>Pxoqxo.X.$(PqNamespace)</RootNamespace>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<Version>$(PqEdition).$(PqModification).0.0</Version>
		<PackageVersion>$(PqEdition).$(PqModification).0.0</PackageVersion>
		<FileVersion>$(PqEdition).$(PqModification).0.0</FileVersion>
		<AssemblyVersion>$(PqEdition).$(PqModification).0.0</AssemblyVersion>
		<InformationalVersion>$(PqEdition).$(PqModification).0.0</InformationalVersion>
		<IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
		<ApplicationIcon>Assets\Images\favicon.ico</ApplicationIcon>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DebugType>portable</DebugType>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DebugType>none</DebugType>
	</PropertyGroup>
	
	<Target Name="MassBuild" Condition="'$(PqMassBuild)'!='true' And '$(Configuration)'=='Release'" AfterTargets="Build">
		<Exec Command="dotnet build -c Release -r win-x86     -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r win-x64     -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r win-arm64   -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r osx-x64     -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r osx-arm64   -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r linux-x64   -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r linux-arm   -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r linux-arm64 -p:PqMassBuild=true" />
	</Target>
	
	<ItemGroup>
		<None Remove="Assets\Images\favicon.ico" />
	</ItemGroup>

	<ItemGroup>
		<Resource Include="Assets\Images\favicon.ico" />
	</ItemGroup>

</Project>

```

## 3. WPF Application
```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<PqEdition>1</PqEdition>
		<PqModification>1</PqModification>
		<PqNamespace>GuidOrUuidGenerator</PqNamespace>
		<PqMassBuild>false</PqMassBuild>
	</PropertyGroup>

	<PropertyGroup>
		<UseWPF>true</UseWPF>
		<OutputType>WinExe</OutputType>
		<TargetFramework>net8.0-windows</TargetFramework>
		<RootNamespace>Pxoqxo.X.$(PqNamespace)</RootNamespace>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<Version>$(PqEdition).$(PqModification).0.0</Version>
		<PackageVersion>$(PqEdition).$(PqModification).0.0</PackageVersion>
		<FileVersion>$(PqEdition).$(PqModification).0.0</FileVersion>
		<AssemblyVersion>$(PqEdition).$(PqModification).0.0</AssemblyVersion>
		<InformationalVersion>$(PqEdition).$(PqModification).0.0</InformationalVersion>
		<IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
		<ApplicationIcon>Assets\Images\favicon.ico</ApplicationIcon>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DebugType>portable</DebugType>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DebugType>none</DebugType>
	</PropertyGroup>
	
	<Target Name="MassBuild" Condition="'$(PqMassBuild)'!='true' And '$(Configuration)'=='Release'" AfterTargets="Build">
		<Exec Command="dotnet build -c Release -r win-x86     -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r win-x64     -p:PqMassBuild=true" />
		<Exec Command="dotnet build -c Release -r win-arm64   -p:PqMassBuild=true" />
	</Target>
	
	<ItemGroup>
		<None Remove="Assets\Images\favicon.ico" />
	</ItemGroup>

	<ItemGroup>
		<Resource Include="Assets\Images\favicon.ico" />
	</ItemGroup>

</Project>

```

## 4. Console Application for Tests

These test projects are currently used to test class libraries.

```xml
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<PqEdition>1</PqEdition>
		<PqModification>1</PqModification>
	</PropertyGroup>

	<PropertyGroup>
		<OutputType>Exe</OutputType>
		<TargetFramework>net8.0</TargetFramework>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<Version>$(PqEdition).$(PqModification).0.0</Version>
		<PackageVersion>$(PqEdition).$(PqModification).0.0</PackageVersion>
		<FileVersion>$(PqEdition).$(PqModification).0.0</FileVersion>
		<AssemblyVersion>$(PqEdition).$(PqModification).0.0</AssemblyVersion>
		<InformationalVersion>$(PqEdition).$(PqModification).0.0</InformationalVersion>
		<IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DebugType>portable</DebugType>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DebugType>none</DebugType>
	</PropertyGroup>
	
	<ItemGroup>
		<ProjectReference Include="..\Pxoqxo.UnitTest\Pxoqxo.UnitTest.csproj" />
	</ItemGroup>
	
	<ItemGroup>
		<PackageReference Include="Pxoqxo.UnitTest" Version="1.0.0" />
	</ItemGroup>

</Project>

```
