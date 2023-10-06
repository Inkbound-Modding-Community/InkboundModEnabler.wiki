When modding a game, there is a chance that you might need to access private/protected/internal or other members which are inaccessible due to their protection modifier. There are multiple approaches, but the most convenient one is publicizing the assembly which contains said member.

Assembly Publicizing creates a copy of the original assembly and changes all the access modifiers to public. Instead of the original, you can now reference the new assembly, where it's possible to access all members. To make the mono runtime ignore the difference in modifiers, you need to enable "Allow Unsafe Code" in the project properties.

## Setting it up

### 1. Install the Publicizer Package Aze.Publicise.MSBuild.Task

- Either use NuGet Package Manager to search for the package and install it

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/891c06f0-a79f-4318-b425-0ed57685dd76)

- Or just add the following passage to an item group in the .csproj file: 

`<PackageReference Include="Aze.Publicise.MSBuild.Task" Version="1.1.0" 
IncludeAssets="runtime; build; native; contentfiles; analyzers; buildtransitive" PrivateAssets="all" />`

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/8bcc9532-866d-422b-9641-7687d706f5e5)

### 2. Add the task as a BeforeBuild event and add which assemblies you want to publicize.

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/0c39a580-51e7-4e06-8087-031e54b72829)

The $(InkboundInstallDir) in the screenshot is a custom variable that links to my Inkbound Directory. Just providing the absolute path works.

For each assembly you want to publicize add a PubliciseInputAssemblies tag.

The Target should work as is and shouldn't need any change

```
<ItemGroup>
    <PubliciseInputAssemblies Include="$(InkboundInstallDir)\Inkbound_Data\Managed\Assembly-CSharp.dll" />
</ItemGroup>
<Target Name="Publicise" AfterTargets="BeforeBuild;Clean" Inputs="@(PubliciseInputAssemblies)" Outputs="$(SolutionDir)lib\%(PubliciseInputAssemblies.FileName)_public.dll;$(SolutionDir)lib\%(PubliciseInputAssemblies.FileName)_public.hash">
    <MakeDir Directories="$(SolutionDir)lib/" />
    <Publicise InputAssemblies="@(PubliciseInputAssemblies)" OutputPath="$(SolutionDir)lib/" PubliciseCompilerGenerated="true" />`
</Target>
```

### 3. Allow Unsafe Code

- Either you add the AllowUnsafeBlocks property to the .csproj file 

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/5984a949-709c-4bbe-ab83-edbb4df86f04)

- Or you change it in the project properties (this might have to be changed per configuration?)

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/133fd2cc-5d20-4ad7-a15c-a065ea4c15ba)

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/78f985d8-8b8e-4c70-a032-65a6bbc3cec5)

### 4. Remove the old reference and instead reference the new publicized Assembly

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/2c926138-5c32-4129-a94c-10d974b47478)

```
<Reference Include="Assembly-CSharp">
    <HintPath>$(SolutionDir)lib\Assembly-CSharp_public.dll</HintPath>
    <Private>False</Private>
</Reference>
```

If the previously provided target is used, the path should work as is because $(SolutionDir) is automatically provided

### 5. Exclude the lib directory from any git repository. 

The Game Assembly contain quite a big part of the game. Providing it on a public platform like GitHub might lead to problems which can be provided by just adding this to the .gitignore file.
