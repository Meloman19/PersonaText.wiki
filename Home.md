# Fast FAQ:
## How open?
Run program. 
1. Click "File -> Import" for open PM1,BF etc.
2. Click "File -> Open Project" for open PTP project.
3. Drag'n'Drop file to program's window
4. "Open with.."
## How edit?
### First: edit FONT.
1. Open your new|old font. Click "Open OLD|NEW FNT". **OR** Replace FNT TXT file in program folder.
2. Click "Set Char" for setting "char" for each glyph. Each glyph may contain max 3 "char".
### Second: edit Text.
On left side - source text and names. It's not changing. On right side - your text.
### Third
1. Glyph that contain 2 or 3 char input to text like <>.
2. < CHAR > mean that not setting char.
3. < NCHAR > mean that FONT does not contain this char (For example: you used english font for open japanese file)
4. Text contain system commands like {} - just copy to new text.
## How save?
Click "Save as.." for save to new PM1/BF.
Important: Run as administrator or work with files from non-system disk.
## Background image.
Place your PNG to "background" folder. Create xml (copy Persona4Dialog.xml) with same name.
1. textStartX - in pixel, start text from left.
2. textStartY - from up.
3. nameStartX - name from left.
4. nameStartY - name from up.
5. glyphScale - Hm... it's a glyph scale. For example, glyph's height = 32 pixels, but you want larger.
6. ColorText - Hex color for Text
7. ColorName - Hex color for Name