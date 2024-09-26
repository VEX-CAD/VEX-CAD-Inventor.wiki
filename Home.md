|[Discord](https://discord.gg/BKV3DJm)|[BLRS Wiki](https://wiki.purduesigbots.com/vex-cad/inventor)|[Latest Release](https://github.com/VEX-CAD/VEX-CAD-Inventor/releases/latest)|
|---|---|---|

# VEX CAD Inventor FAQ

Everything under [Global](#global) applies to all versions of the library. Anything after that is [**VERSION SPECIFIC.**](#version-specific)

Feel free to ask us questions in [#help](https://discord.com/channels/703422250212261939/703424254506565712) on the [VEX CAD Discord](https://discord.gg/BKV3DJm) after reading all [Global](#global) and [Version Specific](#version-specific) questions for the version you are using.


## Version Specific

#### [[Library v1.3.0 FAQ|1.3.0]] 
#### [[Library v1.2.0 FAQ|1.2.0]] 
#### [[Library v1.1.1 FAQ|1.1.1]]      
#### [[Library v1.1.0 FAQ|1.1.0]] 
#### [[Library v1.0.0 FAQ|1.0.0]] 


## **Global**


<details>

<summary><b>How do I install the library?</b></summary>

> The recommended file structure is to have a CAD folder anywhere on your computer, and place the [latest release](https://github.com/VEX-CAD/VEX-CAD-Inventor/releases/latest) in this folder. Every new robot you create will be a new folder in the CAD folder. It also is highly recommended to make an Inventor project file to make everything run smoother (instructions below). 
> People have found success using a Git Client like [Github Desktop](https://desktop.github.com) to consistently download the library without missing parts or corrupted files.
> It's important that you don't modify files in the library!  If you do, they will update in every assembly you have with the modified part!  

</details>

<details>

<summary><b>How do I make a new Inventor project file?</b></summary>

> 1. Open **Project Editor 2024**.
> 2. Click the **New** button on the bottom.
> 3. Select **"New Single User Project"**.
> 4. Name the file something that makes sense, like **"VEX CAD"**.
> 5. Set the **"Project (Workspace) Folder**, to a folder on your computer that will hold all of your CAD files, including the library and any robot CADs that you make.
> 6. Click **Finish**.
> 7. Back in the main Project Editior screen, **right-click** on **"Frequently Used Subfolders"** and click **"Add Path"**  
> 8. Rename **"Folder"** to **"VEX Library"** and set the path to the location of your downloaded library in the main folder.
> 9. Click **"Save"** then **"Close"** on the bottom-right.
> 10. Set Inventor to use your new project file by clicking **"Inventor"** on the bottom-left.
</details>


<details>

<summary><b>How do I modify parts?</b></summary>

> It's important that you don't modify files in the library!  If you do, they will update in every assembly you have with the modified part!  

> To modify parts, copy the file you want to modify and paste it in your robots folder, we recommend making a `Modified Parts` in your robot folder.  Modify the part with a sketch and extrude, then place this new part in your assembly!

</details>


<details>

<summary><b>How do I download Autodesk Inventor for free?</b></summary>

> [Follow this link for a free educational license](https://www.autodesk.com/education/free-software/inventor-professional). You may have to confirm your enrollment at a school with a document of some sort.

</details>


<details>

<summary><b>Does this library work on Inventor 2021, 2022, or 2023?  Do I need 2024?</b></summary>

> You will need Inventor 2024 for this library to work correctly. 

</details>


<details>

<summary><b>How do I get dark mode?</b></summary>

> Go to `File`, `Options`, and select `Colors`.  Change your `In Canvas Color Scheme` to `Dark`.  

> If you want a gradient background, select the `Background` dropdown and select `Gradient`.  Then go to `Custom Schemes`, `Backgrounds` and select the colors you want.  

</details>


<details>

<summary><b>None of my parts have texture to them!  They're all a solid color!</b></summary>

> To fix this, you are going to want to place the iw_metal_02 file in your `C:\Users\Public\Documents\Autodesk\Inventor 2021\Textures\surfaces`.  [Download this file here](https://drive.google.com/file/d/1E2VljwfQL6N_EcCzzd7Aj2yOX6xzpiUA/view?usp=sharing). 

</details>


<details>

<summary><b>How do I get rid of all of the little orange circles??  I just wanna render ;9</b></summary>

> Go to the `View` tab in the ribbon.  At the very right, there is a drop down called `Object Visibility`.  Turn off `Construction Surfaces`.

</details>


<details>

<summary><b>How do I use hinges and pneumatic pistons?</b></summary>

In your active assembly, place either your desired assembly (hinge or piston). In the part tree, right-click on the part, and click **flexible**. Then you should be able to move the piston or hinge as desired without breaking the part assembly.


</details>