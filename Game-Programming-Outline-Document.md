# Game Engine Software Specifications

Unity 2020.3.0f1 LTS Release.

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
- none

# Coding Standards & Guidelines

## [C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions){:target="_blank"}

Coding conventions serve the following purposes:
- They create a consistent look to the code, so that readers can focus on content, not layout.
- They enable readers to understand the code more quickly by making assumptions based on previous experience.
- They facilitate copying, changing, and maintaining the code.
- They demonstrate C# best practices.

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
    // A public field.
    public bool IsBoolean;

    // An property
    public IWorkerQueue WorkerQueue { get; set; }

    // An event
    public event Action OnAttack;

    // Method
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

### Coding Style

1. We use <a href="http://en.wikipedia.org/wiki/Indent_style#Allman_style" target="_blank">Allman style</a>


# Project Setup Documentation
- none