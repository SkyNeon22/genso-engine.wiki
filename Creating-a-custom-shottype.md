# Setup
1.Create a class with desirable name and inherit the Player Class

     class Aya(Player):
           def __init__(self, game, pos=[190, 400], start_power=0.0)
               super.__init__(game, pos, start_power)

2.Now let's look at the stuff that we can change: [[https://github.com/SkyNeon22/genso-engine/wiki/Shottypes]]

<br>
"I want to create a very fast shot type with orbiting options(YinYangs) and all-round shooting, so lets start with speed"
Let's start with changing the speed of the player by changing unfocus_speed and focus_speed:

     self.unfocus_speed = 3.85
     self.focus_speed = 1.82

Now let's go check in game(I'm making a game with this engine, so it's little different than normal setup)


https://github.com/user-attachments/assets/1caa2784-f481-4ba6-80ce-85f8e27a978c

