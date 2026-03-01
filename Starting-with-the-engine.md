# SETUP
Required:
- Python 3.12.0 or higher

Download the code of the engine and extract it into the project folder files.
Open cmd and run:
- If using standalone python install: python -m pip install -r requirements.txt
- If using Python Install Manager:  py -3.12.0(or your python version of choice) -m pip install -r requirements.txt
// Note: this engine is only tested with python 3.12.0

When modules install without errors the engine is ready to use!
# CREATING A PROJECT
1. Create a folder
2. Extract the engine files
<img width="1120" height="612" alt="Знімок екрана 2026-02-16 164752" src="https://github.com/user-attachments/assets/3a2dac14-3cf8-4db3-a3fa-c80213f34dcd" />
3. Delete LICENSE and README (they are useless)
<img width="947" height="418" alt="Знімок екрана 2026-02-16 164915" src="https://github.com/user-attachments/assets/01eb166e-1608-4cbc-9131-6ec42e5ccdb0" />
4. Done!

# CREATING A GAME
1. Open The Project in your IDE (Mine is VSCode)
<img width="1920" height="1041" alt="Знімок екрана 2026-02-16 165146" src="https://github.com/user-attachments/assets/ecae681f-1228-4e84-b9a6-0cc224d0eda6" />
2. Create a file where is the main code would be
<br>
<img width="462" height="308" alt="Знімок екрана 2026-02-16 165305" src="https://github.com/user-attachments/assets/61d8d4c2-56d0-4087-b50d-69aca0e12432" />
<br>
3. The game setup file should be like this
<br>


    from core import *
    from core.game_skele import *


    class Game(AdvancedGameClass):
        def __init__(self, window_caption="Game Caption", win_size=...):
            super().__init__(window_caption, win_size)
            self.scene_manager.add_scene("test", Scene(self, self.scene_manager)) # fixing an error (to be fixed in 0.1.6)
            self.scene_manager.change_scene("test") # fixing an error (to be fixed in 0.1.6)


    if __name__ == "__main__":
        game = Game()
        game.run()

4.You also have a devtest.py in your project folder, save it for later
<br>
5.Now you can proceed to other tutorials and pages!