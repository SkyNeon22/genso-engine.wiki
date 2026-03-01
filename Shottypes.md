By default, the engine comes with a basic Player class.
<br>
By changing it's variables and functions you can make any shottype.
# Variables
- self.unfocus_speed - (default: 2.73) Speed that player would move when unfocused.
- self.focus_speed - (default: 1.4) Speed that player would move when focused.
- self.lives - (default: 2) Lives, that player would have at the start
- self.life_pieces - (default: 0) Life Pieces, that player would have at the start
- self.piecesforlife - (default: 3) Life Pieces, needed for an extend
- self.max_lives - (default: 8) Max Life Count
- self.bombs - (default: 3) Bombs, that player would have at the start
- self.max_bombs - (default: 8) Max Bomb Count
- self.yinyang - (default: YingYang class) Option class if not using legacy shottype

- self.yin_offset_p_1 - (default:[-1 , -50]) Option position when unfocused if not legacy shottype
- self.yin_offset_p_2 = (default:[20, -30, -20, -30]) Options positions when unfocused if not legacy shottype
- self.yin_offset_p_3 = (default:[28, -30, -35, -30, -2, 30])  Options positions when unfocused if not legacy shottype
- self.yin_offset_p_4 = (default:[28, -30, -35, -30, 28, 30, -35, 30])  Options positions when unfocused if not legacy shottype

- self.focus_yin_offset_p_1 - (default:[-1 , -30]) Option position when focused if not legacy shottype
- self.focus_yin_offset_p_2 - (default:[20, -30, -20, -30]) Options positions when focused if not legacy shottype
- self.focus_yin_offset_p_3 - (default:[28, -30, -35, -30, -2, 30]) Options positions when focused if not legacy shottype
- self.focus_yin_offset_p_4 - (default:[28, -30, -35, -30, 28, 30, -35, 30]) Options positions when focused if not legacy shottype

- self.deathbomb - (default:8) Deathbomb time frame(in ticks(60 ticks - 1 second))
- self.legacy_shots - (default:false) Shottype uses 128 power or 4.0 power systems
- self.shot_type - (default:Projectile) Basic shot class
- self.secondary - (default:Projectile) If legacy, secondary shot
- self.shot_cooldown - (default:0.04) Basic shot cooldown(in ticks different format(to be fixed in 0.1.6)
- self.homing_shot_cooldown - (default:0.9) Option or secondary shot cooldown(in ticks different format(to be fixed in 0.1.6)
- self.right - (default:"assets/img/sprites/characters/Reimu/ReimuRight.png") Right Movement Sprite
- self.left - (default:flip(self.right, 1, 0)) Left Movement Sprite
- self.other - (default:"assets/img/sprites/characters/Reimu/Reimu.png") Idle, Top, Bottom Movement Sprite

- self.center - Sprite's Center
- self.pos - Top left of the Player
- self.hitboxradius - (default:3)
- self.grazeradius - (default:40)
# Functions
- movement() - Movement and Shooting
- bomb() - On Bomb input (pg.K_x)
- draw() - Drawing the player sprite
- if_hit() - When deathbomb failed (literal on_death() type function)
- check_collider() - Overwrite only in specific cases
- update() - Stuff that happens every tick(can overwrite but be careful, copy entire function then edit(to be changed in 0.1.6))