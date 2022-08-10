# Game Engine Software Specifications

**Unity 2020.3.0f1 LTS Version**.

Link Download:
- [Unity Hub](unityhub://2020.3.0f1/c7b5465681fb). if can't click, copy `unityhub://2020.3.0f1/c7b5465681fb` and paste to browser. <br>
  make sure Unity Hub already installed on Desktop.
- [Download (Win)](https://download.unity3d.com/download_unity/c7b5465681fb/UnityDownloadAssistant-2020.3.0f1.exe) 
- [Download (Mac)](https://download.unity3d.com/download_unity/c7b5465681fb/UnityDownloadAssistant-2020.3.0f1.dmg)

---

### For development

**OS**: Windows 7 SP1+, 8, 10, 64-bit versions only; macOS 10.13+. (Server versions of Windows & OS X are not tested.) <br>
**CPU**: SSE2 instruction set support. <br>
**GPU**: Graphics card with DX10 (shader model 4.0) capabilities. <br>

The rest mostly depends on the complexity of your projects.

Additional platform development requirements:
- iOS: Mac computer running minimum macOS 10.13+ and Xcode 9.0 or higher.
- Android: Android SDK and Java Development Kit (JDK); IL2CPP scripting backend requires Android NDK.
- Universal Windows Platform: Windows 10 (64-bit), Visual Studio 2015 with C++ Tools component or later and Windows 10 SDK

---

### For running Unity games

Generally content developed with Unity can run pretty much everywhere. How well it runs is dependent on the complexity of your project. More detailed requirements:
- Desktop:
    - OS: Windows 7 SP1+, macOS 10.13+, Ubuntu 18.04+
    - Graphics card with DX10 (shader model 4.0) capabilities.
    - CPU: SSE2 instruction set support.
- iOS player requires iOS 11.0 or higher.
- Android: OS 4.4 or later; ARMv7 CPU with NEON support; OpenGL ES 2.0 or later.
- WebGL: Any recent desktop version of Firefox, Chrome, Edge or Safari.
- Universal Windows Platform: Windows 10 and a graphics card with DX10 (shader model 4.0) capabilities
- Exported Android Gradle projects require Android Studio 3.4 and later to build

# Plugins & Tooling Specifications
- none

# Engine Project Folder Hierarchy

## Folder Hierarchy Structure

```
Assets
+---Arts
|   \---Animations
|       \---Gameplay
|           \---Player
|               +---Player.controller
|               \---Casting
|                   +---Casting_Fire-Player.anim
|                   +---Casting_Water-Player.anim
|               \---Idle
|                   +---Idle_Left-Player.anim
|                   +---Idle_Right-Player.anim
|           \---Enemy
|               \---Titan
|                   +---Titan.controller
|                   \---Idle
|                       +---Idle_Left-Titan.anim
|                       +---Idle_Right-Titan.anim
|               \---Slime
|                   \---Water
|                       +---Water_Slime.controller
|                       \---Idle
|                           +---Idle_Left-Water_Slime.anim
|                           +---Idle_Right-Water_Slime.anim
|                   \---Fire
|                       +---Fire_Slime.controller
|       \---UI
|   \---Fonts
|   \---Materials
|   \---Models
|   \---Sprites
|       \---Gameplay
|           \---Player
|           \---Enemy
|       \---UI
|   \---Textures
|   \---VFXs
+---Data                # contains ScriptableObjects
|   \---Gameplay
|       \---Player
|           \---Status
|           \---Elements
|       \---Enemy
|   \---UI
+---Editor
+---External            # contains third party plugins
+---Plugins             # contains native scripts.
+---Prefabs
|   \---Gameplay
|       \---Player
|       \---Enemy
|   \---UI
+---Scenes
+---Scripts
|   \---Runtime
|       \---Gameplay
|       \---UI
|   \---Helpers
|   \---Test
+---ScriptTemplates
+---Shaders
+---Sounds
|   \---Musics
|   \---SFXs
+---StreamingAssets
```

## Scene Hierarchy Structure

```
Scene
+---Cameras
|   +---MainCamera
+---Managers
+---Helpers
+---World
|   \---Lights
|   \---Environments
|   \---Player
+---Testing
+---UI
|   \---MainCanvas
|   +---EventSystem
+---DontDestroyOnLoad
|   \---Managers
|   \---Helpers
|   \---UI
|       \---Canvas
```

# Coding Standards & Guidelines

## [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

Coding conventions serve the following purposes:
- They create a consistent look to the code, so that readers can focus on content, not layout.
- They enable readers to understand the code more quickly by making assumptions based on previous experience.
- They facilitate copying, changing, and maintaining the code.
- They demonstrate C# best practices.

---

### Naming conventions

There are several naming conventions to consider when writing C# code.

In the following examples, any of the guidance pertaining to elements marked public is also applicable when working with protected and protected internal elements, all of which are intended to be visible to external callers.

#### Pascal case
Use pascal casing ("PascalCasing") when naming a `class`, or `struct`.

```cs
public class GameManager
{
}
```
```cs
public struct NetworkMessage
{
}
```

When naming an `interface`, use pascal casing in addition to prefixing the name with an `I`. This clearly indicates to consumers that it's an `interface`.

```cs
public interface IWorkerQueue
{
}
```

When naming `public` members of types, such as fields, properties, events, methods, and local functions, use pascal casing.

```cs
public class ExampleManager
{
    /// <summary>
    /// A public field.
    /// </summary>
    public bool IsBoolean;

    /// <summary>
    /// An property
    /// </summary>
    public IWorkerQueue WorkerQueue { get; set; }

    /// <summary>
    /// An event
    /// </summary>
    public event Action OnAttack;

    /// <summary>
    /// Method
    /// </summary>
    public void ExampleMethod()
    {
        // Local function
        void LocalFunction()
        {
        }
    }
}
```

#### Camel case
Use camel casing ("camelCasing") when naming `private` or `internal` fields, and prefix them with `_`.

```cs
public class ExampleManager
{
    private IWorkerQueue _workerQueue;
}
```

When working with `static` fields that are `private` or `internal`, use the `s_` prefix.

```cs
public class ExampleManager
{
    private static IWorkerQueue s_workerQueue;
}
```

When writing method parameters, use camel casing.

```cs
public T ExampleMethod<T>(int exampleValue, bool haveValue)
{
}
```

---

### Comments conventions

Comments should always use C# summaries, type three /// to generate them:

```cs
public class ExampleManager : MonoBehaviour
{
    /// <summary>
    /// This is where we make a comment explaining the usefulness of the Start() method.
    /// </summary>
    private void Start()
    {
        // Code here
    }
}
```

## [C# Coding Style](https://github.com/dotnet/runtime/blob/main/docs/coding-guidelines/coding-style.md)

1. We use [Allman style](http://en.wikipedia.org/wiki/Indent_style#Allman_style) braces, where each brace begins on a new line. A single line statement block can go without braces but the block must be properly indented on its own line and must not be nested in other statement blocks that use braces (See rule 13 for more details). One exception is that a `using` statement is permitted to be nested within another using statement by starting on the following line at the same indentation level, even if the nested `using` contains a controlled block.
2. We use `_camelCase` for internal and private fields and use `readonly` where possible. Prefix internal and private instance fields with `_`, and static fields with `s_`. When used on static fields, `readonly` should come after `static` (e.g. `static readonly` not `readonly static`). Public fields should be used sparingly and should use PascalCasing with no prefix when used.
3. We avoid `this.` unless absolutely necessary.
4. We always specify the visibility, even if it's the default (e.g. `private string _foo` not `string _foo`). Visibility should be the first modifier (e.g. `public abstract` not `abstract public`).
5. Namespace imports should be specified at the top of the file, outside of `namespace` declarations, and should be sorted alphabetically.
6. Avoid more than one empty line at any time. For example, do not have two blank lines between members of a type.
7. We use language keywords instead of BCL types (e.g. `int, string, float` instead of `Int32, String, Single`, etc) for both type references as well as method calls (e.g. `int.Parse` instead of `Int32.Parse`). See issue [Language or BCL types #13976](https://github.com/dotnet/runtime/issues/13976) for examples.
8. We use PascalCasing to name all our constant local variables and fields.
9. We use PascalCasing for all method names, including local functions.
10. We use `nameof(...)` instead of `"..."` whenever possible and relevant.
11. Fields should be specified at the top within type declarations.
12. When including non-ASCII characters in the source code use Unicode escape sequences (\uXXXX) instead of literal characters. Literal non-ASCII characters occasionally get garbled by a tool or editor.
13. When using a single-statement if, we follow these conventions: 
    - Never use single-line form (for example: `if (source == null) throw new ArgumentNullException("source");`)
    - Using braces is always accepted, and required if any block of an `if`/`else if`/.../`else` compound statement uses braces or if a single statement body spans multiple lines.
    - Braces may be omitted only if the body of every block associated with an `if`/`else if`/.../`else` compound statement is placed on a single line.
14. Make all internal and private types static or sealed unless derivation from them is required. As with any implementation detail, they can be changed if/when derivation is required in the future.

## Additional information

### Namespace

All classes and extensions must be in a namespace, where the namespace name is `CompanyName.ProjectName.SceneName`

```cs
namespace GameDeveloperBatam.RunWhite.Gameplay
{
    public class GameManager : MonoBehaviour
    {
    }
} 
```

for certain cases such as testing scripts, add `.Testing` at the end of the namespace

```cs
namespace GameDeveloperBatam.RunWhite.Gameplay.Testing
{
    public class GameManager : MonoBehaviour
    {
    }
} 
```

---

### SOLID

```
Work in process
```


# Project Setup Documentation

## Unity Hub - Installation

1. Open your ~favorite~ browser, copy the following `https://unity3d.com/get-unity/download` and paste it, it will appear as shown below.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183481500-50b60615-5609-41e6-9dbd-54b746885f04.png">
</p>

2. Press `Download Unity Hub` button to download **Unity Hub**.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183482130-2826312b-0b7b-40a8-914d-e5173b32a651.png">
</p>

3. After a successful download, open the file and it will appear as shown below.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183484826-718c5da8-7f7e-44f1-9f80-784672e00cf1.png">
</p>

4. Press `I Agree` to continue.
5. Press the `Install` button to continue the installation.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183486299-79104f56-7ddb-427f-9287-9199c4770fca.png">
</p>

6. Wait until the installation is complete.
7. Once the installation is complete, **Unity Hub** is ready to use.

## Unity Editor - Installation

1. Open your ~favorite~ browser, copy the following `unityhub://2020.3.0f1/c7b5465681fb` and paste it, it will appear as shown below.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183488162-d48c5138-b845-4cb2-9e9b-f6098df28d78.png">
</p>

2. Click `Open Link`, after that it will automatically open **Unity Hub** and the **Unity Hub** display will look like the image below.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183488700-66b9c6c9-085c-40bf-a656-21c8e1fd96e1.png">
</p>

3. Click the `Install` button.

## Github Desktop - Clone Repository

Note: assuming you already have Github Desktop.

1. Open the **Github Desktop** app.
2. Press `File -> Clone Repository` to clone the repository to local.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183492475-17463cd7-5f90-4dea-81f2-d875438d24de.png">
</p>

3. Select the repository to be cloned, then select the location where the repository will be placed.
4. Press the `Clone` button to clone the repository.

## Unity Hub - Open Project

1. Open **Unity Hub**.
2. Press the `down arrow` button.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183496960-68020141-d583-49b7-b1c8-b9ac3640971d.png">
</p>

3. Press the `add project from disk` button to add the project we have cloned using **Github Desktop**.
<p align="center">
  <img src="https://user-images.githubusercontent.com/54227429/183497295-73622432-ce7e-4cbf-b718-c9840b309b74.png">
</p>

4. Find the location of the folder where we put the repository.
5. If you have found it, double-click the folder to add the project or click the folder once, then press the `Add Project` button to add the project.
6. When finished adding the project, the project will appear in the **Projects Unity Hub** and we can click on the project to open the Project.