TODO:

## Basic Tutorials
### Basic Setup

   1. Declare the Neoforce Control Manager at the top of your game class.

      `private Manager _manager;`

   2. In the class constructor where you declared the Neoforce Control Manager, instantiate the manager object.  

     `_manager = new Manager(this, graphics, "Default");`   
      _Point the manager to the skins directory to use._   
     `_manager.SkinDirectory = @"<PathTo>\Skins";`

   3. Initialize the Neoforce Control Manager in the "Initialize" method of the game class.  

      `base.Initialize();`   
      `_manager.Initialize();`

   4. In the main game "Update" method, update the Neoforce Control Manager   

      `_manager.Update(gameTime);`
   
   5. In the main game "Draw" method, make the call to draw all the controls in the Neoforce Control Manager   

      `_manager.BeginDraw(gameTime);`   
      `// draw other stuff`   
      `_manager.EndDraw();`   
   
* First Window
* Buttons
* Textbox
* Listbox
* Console

## Advanced Tutorials
* Custom Control