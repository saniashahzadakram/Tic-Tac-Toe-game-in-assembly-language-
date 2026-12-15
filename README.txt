TIC TAC TOE GAME - 8086 ASSEMBLY LANGUAGE PROJECT
Computer Organization and Assembly Language-Lab (INIS-2204)

Group: Rehan / Hadiya Tabbasum / Sania Shahzad
Roll No: INFT251103046 / INFT251103038 / INFT251103005
Submitted To: Mr.Huzaifa Maqbool 

FOLDER CONTENTS
  Source_Code/tic_tac_toe.asm          - Complete program code
  Report/Tic_Tac_Toe_Project_Report.docx - Project report (editable)
  Report/Tic_Tac_Toe_Project_Report.pdf  - Project report (PDF)
  Report/flowchart.png                 - Program flowchart
  README.txt                           - This file

HOW TO RUN (EMU8086)
  1. Open EMU8086.
  2. File > Open > Source_Code/tic_tac_toe.asm
  3. Click "Emulate", then "Run".
  4. Type a number from 1 to 9 to place your mark (X starts).
  5. After the game press Y to play again or N to exit.

HOW TO RUN (MASM/TASM + DOSBox)
  masm tic_tac_toe.asm;   (or: tasm tic_tac_toe.asm)
  link tic_tac_toe.obj;   (or: tlink tic_tac_toe.obj)
  tic_tac_toe

GAME RULES
  - Two players: X and O take turns.
  - A wrong key or a taken box shows "Invalid move! Try again."
  - Three same marks in a row, column or diagonal win.
  - All 9 boxes filled with no winner = draw.
