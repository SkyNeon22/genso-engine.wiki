# SETUP
Required:
- Python 3.12.0 or higher up

Download the code of the engine and extract it into the project folder files.
Open cmd and run:
- If using standalone python install: python -m pip install -r requirements.txt
- If using Python Install Manager:  py -3.12.0(or your python version of choice) -m pip install -r requirements.txt

When modules install without errors the engine is ready to use!

# THE BASICS
Engine is composed of different parts
- core.game # the main systems of the engine
- core.low # unused for now
- core.opengl # camera and scenemanager
- core.shaders # the default shaders
- core.visual # ui, tilesets, shader program, 3d models, light
- gameskele # The game class (AdvancedGameTemplate) (versions lower than 0.1.1: BasicGameClass and AdvancedGameTemplate)
- saving # planned
- sound # music and sounds systems