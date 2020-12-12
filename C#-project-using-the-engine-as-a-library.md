# NOTE: This is a WIP

A NuGet Package is in the works, while it doesn't arrive, here is how you can use Atomic as a library in C#:

**NOTE: Make sure you're building for the same architecture explicitly. AnyCPU won't work without some code intelligence (more details below).**

Visual Studio 2017 is used for this example.

# Building the Dependencies
- Clone Atomic, Cmake it or use the build scripts, and open the project/solution
- Build the following projects:
  - AtomicNETNative
    - This will generate the native library that contains the Atomic Engine (AtomicNETNative.dll)
  - GenerateAtomicNET
    - This will generate a C# project named AtomicNET that contains the bindings to the native library
- Open the AtomicNET solution and build the AtomicNET.Desktop project.
  - It will output a managed binary named AtomicNET.dll along with a XML file with the same name, containing the code documentation. It may not be on the same folder, in which case you'll want to copy it there so when you reference the managed library your editor will find the docs.

# Using the Libraries
- Create a new C# "Console App" project (to help debug, you can change this later on the project properties)
- Add a reference to the AtomicNET.dll:
  - ![17-08-25-26](https://user-images.githubusercontent.com/8399299/29719004-f6b8201a-898a-11e7-9c90-2130cc0b29cf.png)
  - ![17-08-25-28](https://user-images.githubusercontent.com/8399299/29719046-13e07656-898b-11e7-85ed-e945683feb9f.png)
  - ![17-08-25-30](https://user-images.githubusercontent.com/8399299/29719068-2636ab86-898b-11e7-9c85-deae76d925db.png)
- Link the Existing AtomicNETNative.dll and if you're using DirectX, the Direct3D Compiler:
  - ![17-08-25-31](https://user-images.githubusercontent.com/8399299/29719160-7610fcf6-898b-11e7-8824-5ea162183391.png)
  - ![17-08-25-32](https://user-images.githubusercontent.com/8399299/29719166-7800dedc-898b-11e7-8272-0a1643bd84e4.png)
  - ![17-08-25-33](https://user-images.githubusercontent.com/8399299/29719167-7b46d894-898b-11e7-81d0-35b78ffede9a.png)
    - **don't forget to add as link (as shown above)**
- Configure the linked dependencies to be copied to the output folder:
  - ![17-08-25-34](https://user-images.githubusercontent.com/8399299/29719286-dc848b1a-898b-11e7-9f1c-a72762842964.png)
  - ![17-08-25-36](https://user-images.githubusercontent.com/8399299/29719292-de74d9ca-898b-11e7-85db-96e3f04be7c1.png)
- Configure the command line arguments; Atomic needs to know where to look for resources, in your final distributable version you can either pass them in a launcher/shortcut or set them up in code, to easily run from the IDE, you can add them to the arguments to be passed when it runs the output:
  - ![17-08-25-37](https://user-images.githubusercontent.com/8399299/29719323-fa20afdc-898b-11e7-815b-e4769d0a1b93.png)
  - ![17-08-25-38](https://user-images.githubusercontent.com/8399299/29719329-fd2b5998-898b-11e7-9a96-b1954e967569.png)
  - Copy the folders "CoreData" and "PlayerData" from the Resources folder on the root of your local Atomic repository to the directory configured as --resourcePrefix, and create an empty "Cache" folder in the directory passed in --project, here's an example:
    - ![17-08-25-40](https://user-images.githubusercontent.com/8399299/29719537-e9e687da-898c-11e7-92e1-47e86b4ae5d4.png)
    - Alternatively, you can specify only the --project path and put the Resources folder containing the engine assets in it.

**IMPORTANT: Make sure you tick "enable native code debugging" in VS2015 otherwise the application will crash with no apparent reason while debugging!

**You should now be able to run this simple code:**
```C#
using AtomicEngine;

class Game : AppDelegate
{
}

namespace AtomicPlayer
{
    class Program
    {
        static void Main(string[] args)
        {
            Application.Run<Game>(args);
        }
    }
}

```

# Dealing with different architectures
TODO