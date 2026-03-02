# Setup
1.Create a class with desirable name and inherit the Player Class

     class Aya(Player):
           def __init__(self, game, pos=[190, 400], start_power=0.0)
               super.__init__(game, pos, start_power)

2.Now let's look at the stuff that we can change: [[https://github.com/SkyNeon22/genso-engine/wiki/Shottypes]]

<br>
"I want to create a very fast shot type with orbiting options(YinYangs) and all-round shooting, so lets start with speed"
Let's start with changing the speed of the player by changing unfocus_speed and focus_speed:

     self.unfocus_speed = 3.85 # speed, calculated like a projectile
     self.focus_speed = 1.82 # speed, calculated like a projectile

Now let's go check in game(I'm making a game with this engine, it's already has some progress)


https://github.com/user-attachments/assets/1caa2784-f481-4ba6-80ce-85f8e27a978c

The movement work's like intented!
Now lets make Aya shoot a projectile in a cross pattern!
First we need to make a custom player projectile:



    class AyaShot(Projectile):
         def __init__(self, game, pos=[0, 0], team="pl", speed=10, angle=0, size=[30, 16], htradius=6): # setting the team to "pl" to not get hit by our projectile
            super().__init__(game, pos, team, speed, (0, 0, 0), angle, size, htradius, [0, 0])
            self.img = pg.image.load("assets/img/sprites/characters/Aya/AyaShot.png") # loading a shot sprite
            self.damage = 2 # setting damage to 2 


    
        def draw(self):
            self.game.fight_area.blit(pg.transform.rotate(self.img, -degrees(self.angle)), self.pos) # -degrees(self.angle) fixes sprite rotation

now let's set the shot for our shottype in Aya class:

`self.shot_type = AyaShot`

to make Aya shoot in a cross pattern 

we overwrite the movement method in Aya class:

       def movement(self):
           keys = pg.key.get_pressed()
           if self.deathbombc <= -1: # basic stuff for movement
              if keys[pg.K_UP] and self.pos[1] >= -10:
                     self.angle_y = -90
                     self.move_y()
                     self.animstate = "I"
              elif keys[pg.K_DOWN] and self.pos[1] <= 416:
                     self.angle_y = 90
                     self.move_y()
                     self.animstate = "I"
              if keys[pg.K_LEFT] and self.pos[0] >= -10:
                     self.angle_x = -90
                     self.move_x()
                     self.animstate = "L"
              elif keys[pg.K_RIGHT] and self.pos[0] <= 358:
                     self.angle_x = 90
                     self.move_x()
                     self.animstate = "R"
               if keys[pg.K_LSHIFT] or keys[pg.K_RSHIFT]:
                    self.focus = True
              if keys[pg.K_z]:
                   self.shooting = True
                   if self.shooting:
                       if self.cooldown <= 0:
                          self.game.player_proj.append(self.shot_type(self.game, (self.hitbox.x - 6, self.hitbox.y), angle=-90)) # shooting forward our shot
                          self.game.player_proj.append(self.shot_type(self.game, (self.hitbox.x - 6, self.hitbox.y), angle=90))# shooting backward our shot
                          self.game.player_proj.append(self.shot_type(self.game, (self.hitbox.x - 6, self.hitbox.y), angle=180)) # shooting left our shot
                          self.game.player_proj.append(self.shot_type(self.game, (self.hitbox.x - 6, self.hitbox.y), angle=0)) # shooting right our shot
               if len(self.yinyangs) > 0:
                            if self.homing_cooldown <= 0:
                                for yin in self.yinyangs:
                                    yin.shoot()
                                self.homing_cooldown = self.homing_shot_cooldown
                        self.cooldown = self.shot_cooldown
           if keys[pg.K_x]:
            if self.bomb_cooldown <= 0 and self.bombs >= 1: 
                self.bomb()
                self.bomb_used = True
                self.bomb_cooldown = 2.0

Result:

https://github.com/user-attachments/assets/ea924110-61f6-4921-8c5b-3de9fd630aa9

