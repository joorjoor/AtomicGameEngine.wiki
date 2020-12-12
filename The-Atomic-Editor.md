Back to [Getting Started](Getting-Started)

![](images/repo/Getting_Started/the-atomic-editor/header.png)
### Introduction

The Atomic Editor is one of the core features of the Atomic Game Engine, and is a visual interface that can be used to edit your project and to get a visual view of what you're working on. The editor is included with all installations of the Atomic Game Engine, and is typically where you spend most of your time.

When opening the editor, it will look something like this: (*example projects* will only be displayed if they are installed)
<br/>
<br/>
![](images/repo/Getting_Started/the-atomic-editor/introduction.png)

---
### Creating a new project
<img align="left" src="images/repo/Getting_Started/the-atomic-editor/createProject1.png" width="300">
**To create a new project**, click on New Project in the top of the editor, or navigate to `File > New Project`.

Now, you will be prompted to choose a project type.<br/>
Project types include:

&nbsp;• 2D    | Configures a standard 2D project for you.<br/>
&nbsp;• 3D    | Configures a standard 3D project for you.<br/>
&nbsp;• Empty | Creates an empty project for you to configure yourself.<br/>
<br/><br/>
<img align="left" src="images/repo/Getting_Started/the-atomic-editor/createProject2.png" width="311">
As soon as you choose a project type, you will be prompted with a new window. Here, you can set a project name, your App ID (if you have one), choose what platforms you need to build for, what project directory you want to work in, and what scripting language you mainly want to use.<br/>

Choosing a project language doesn't mean that you can't use other languages in your project. For example, you can create a C# project and use .NET features while also implementing JavaScript in other aspects of your project.

---

### Opening a project
When opening a new project, (either via `File > Open Project`, choosing a recently opened project, or accessing it via [ProjectName].atomic), the Atomic Editor will prepare it for you - it should look something like this:
<br/><br/>
<img src="images/repo/Getting_Started/the-atomic-editor/openProject.png">
<br/><br/>
There are *four* main sections here:<br/><br/>
<img align="left" src="images/repo/Getting_Started/the-atomic-editor/projectSection.png">**Project section**<br>
The project section displays the project root folder and all of its contents. This is where you navigate all your files and folders.

By clicking the `Create` button, you get the option to create several kinds of items for your project:<br/>
• A folder<br/>
• Component<br/>
• Script<br/>
• Material<br/>
• Scene<br/>
You can also search all your resources by using the search bar on the right.
<br/><br/><br/><br/>
<img align="left" src="images/repo/Getting_Started/the-atomic-editor/hierarchy.png">**Hierarchy**<br>
The hierarchy is where all the nodes in your scene are displayed. In the picture shown to the left, no nodes are shown because a scene has not been loaded by the editor. As soon as we enter a scene, the nodes will be displayed here.<br/>

By clicking the Create button (and a scene is loaded), you will get the option to create a new empty node or a light.<br/>

The hierarchy is also the place where you configure parents.<br/><br/><br/>

<img align="left" src="images/repo/Getting_Started/the-atomic-editor/3dview.png" width="310">**3D view**<br/>When you open a scene in the Project section (scenes are usually stored within the Scenes folder, and has the .scene extension), it will be shown in the 3D view.
 
 You can fly around the 3D view by holding down the right mouse button and tapping `W A S D` on the keyboard (usual first person controls).
 
 Select a node by left clicking it. The [3D gizmo](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/The-3D-Gizmo) will appear, and you can use it to manipulate the nodes position, rotation and scaling values.<br/><br/><br/>

<img align="left" src="images/repo/Getting_Started/the-atomic-editor/inspector.png">**Inspector**<br/>
The inspector shows all the components that the selected node contains. You can read much more about components [here](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/components## ).

In the inspector, the most important values of the attached components are displayed and can be modified.

Usually, when working with components, you do so with scripting.



