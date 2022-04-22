Welcome to the Ink documentation.


### Hotkeys
| Action         	| Hotkey(s)  	| Description                                                      	|
|----------------	|------------	|------------------------------------------------------------------	|
| Escape         	| Esc        	| Return the cursor to Normal Mode                                 	|
| ModeInsert     	| i          	| Change the cursor to Insert Mode                                 	|
| JumpLineStart  	| (          	| Move the cursor to the start of the line                         	|
| JumpLineEnd    	| )          	| Move the cursor to the end of the line                           	|
| NextWordEnding 	| L          	| Move the cursor to the end of the next word                      	|
| PrevWordEnding 	| H          	| Move the cursor to the end of the previous word                  	|
| NextBlankLine  	| J          	| Move the cursor to the next blank line                           	|
| PrevBlankLine  	| K          	| Move the cursor to the previous blank line                       	|
| BufferFirstRow 	| gg         	| Move the cursor to the first line of the buffer                  	|
| BufferLastRow  	| G          	| Move the cursor to the last line of the buffer                   	|
| LineAppend     	| A          	| Move the cursor to the end of the line and enter Insert Mode     	|
| LineDelete     	| D, dd      	| Delete the contents of the current line                          	|
| UndoAction     	| z          	| Undo the previous action                                         	|
| RedoAction     	| Z          	| Redo the previously undone action                                	|
| BufferCycle    	| w          	| Move the cursor focus to the next buffer in the list             	|
| Save           	| Leader + s 	| Save the contents of the buffer                                  	|
| Quit           	| Leader + q 	| Close the current buffer                                         	|
| Replace        	| r          	| Replace the character under the cursor with the next key pressed 	|


### Commands
_Arguments in (parenthesis) are optional_
| Action   	| Command(s)       	| Arguments 	| Description                                           	|
|----------	|------------------	|-----------	|-------------------------------------------------------	|
| Quit     	| quit, q          	|           	| Quit the current buffer                               	|
| Save     	| save, s, w       	| (file)    	| Save the contents of the current buffer               	|
| SaveQuit 	| savequit, sq, wq 	|           	| Save the contents of the current buffer and quit      	|
| Open     	| open, o, e       	| file      	| Open a file in the current buffer                     	|
| Pop      	| pop, p           	| file      	| Open a file in a popup window                         	|
| Goto     	| goto, go         	| row, col  	| Go to a specific row and column in the current buffer 	|
| AddLines 	| addlines, al     	| number    	| Add n number of blank lines to the current buffer     	|