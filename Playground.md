# Web playground

This page is a guide on how to use the [web playground](https://goputer.oscarcp.net).

---

## Components

![](assets/web_playground.png)

1. **File selector** - Create, rename, and delete files.
2. **File editor/viewer** - View and edit files. What is shown here depends on the type of file that is selected- text, image (PNG/JPG), or a general binary format. 
3. **Video output**
4. **Control buttons** - Left to right as follows:
   
   - Compile - Used to compile code before running it.
   - Run
   - Reset - Stops whatever code is running and also clears the screen, and resets the state.
   - Download - Download the compiled binary executable.
   - Upload - Upload a compiled binary executable.
   - Share - Download a zip archive of all the code. Uploading a zip archive can be done by dragging and dropping it onto the code editor.
5. **Screenshot/recording** - Screenshot the video output or record it as a MP4 file. 
6. **Hardware** - Left hand section is the "lights" (`io00-i07`), right hand section is the "switches" (`io08-io15`).
7. **Notifications** - Status messages and any errors encountered while compiling code.
8. **Examples** - Short snippets of code.
9. **Status view** - Top to bottom as follows:
    
    - Program counter - Address of instruction currently being executed.
    - Current instruction - Decoded representation of the instruction currently being executed. This may not be equivalent to the textual form of the instruction when it was originally compiled.
    - Register/buffer peeking - View the contents of a register/buffer in various formats. The box can be expanded by clicking on it.