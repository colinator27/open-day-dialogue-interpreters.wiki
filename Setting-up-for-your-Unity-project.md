### Step by step

- First, you must download the Unity interpreter from this repository.
- It is recommended that you play through the test (example) scene in the Unity editor on a desktop platform to confirm it works. If something goes wrong, let me know.
- It is recommended that you take a look through `Assets -> Scripts -> Example.cs` so you understand the basics of how the system works.
- Now, enter your own project. Copy the scripts from `Assets -> Scripts -> Open Day Dialogue` in the interpreter project to your project.
- You are now ready to use the system in your project.

### Basic classes

- `OpenDayDialogue.Binary`
   - Represents the compiled binary file you load into your game. Load it by supplying a sufficient `System.IO.Stream` to the binary data, with the permission to read. In the example code, a `System.IO.FileStream` is used which accesses the StreamingAssets directory.
- `OpenDayDialogue.Interpreter`
   - Represents a running instance of a `OpenDayDialogue.Binary`. It can run scenes and get definitions from the `OpenDayDialogue.Binary`.
- `OpenDayDialogue.FunctionHandler`
   - A class that gets put into an `OpenDayDialogue.Interpreter` which handles all function calls from within the code. Similar structure as `OpenDayDialogue.CommandHandler`.
- `OpenDayDialogue.CommandHandler`
   - A class that gets put into an `OpenDayDialogue.Interpreter` which handles all command calls from within the code. A good example of usage is `Example.cs` in the example project.
- `OpenDayDialogue.Value`
   - A class which represents a value in the code. Every number, string (but not direct dialogue), etc. is a `Value`. The stack in the interpreter consists of `Value`s.