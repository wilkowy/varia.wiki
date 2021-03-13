# tvp.pl

## **TCL Validator in Perl**

Allows to find issues with TCL scripts (Eggdrop mostly) due to the lack of good debugger. Crashing Eggdrop or `.set errorInfo` is often not enough help.

_This is still very experimental._

Options:
- `-h` - display header (for batch mode)
- `-gf` - state flag: first file - initialize scan for unused global variables in batch mode (requires `-gu` temp file)
- `-gl` - state flag: last file - finalize scan and show unused global variables
- `-gu <file>` - temporary file
- `-pf` - state flag: first file - initialize scan for unused procedures in batch mode
- `-pl` - state flag: last file - finalize scan and show unused procedures
- `-pu <file>` - temporary file
- `-g <file>` - file with names of global variables (_set_) (_empty lines are ignored, #'s are comments_)
- `-p <file>` - file with names of procedures (_proc_) (_empty lines are ignored, #'s are comments_)
- `-i <file>` - file with names of ignored variables (unknown and unused globals) (_empty lines are ignored, #'s are comments_)
- `-d <0-5>` - debug mode
- - 0 - no debug output
- - 1 - show errors (_default_)
- - 2 - show warnings
- - 3 - show infos
- - 4 - show variable usage
- - 5 - verbose debug output