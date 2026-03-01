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
