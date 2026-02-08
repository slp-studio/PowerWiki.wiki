# Python ASCII Art Engine Development Guide (PowerAscii Engine)
## 1. What is ASCII art?
ASCII art is a method of representing image components by replacing them with characters.

Since our ancestors' computers were all terminals, not GUIs, they needed a way to display images. This is how ASCII art was born. Even today, it's often referred to as "romantic imagery."

## 2. Requirements for Engine Development

Language: Python

Editor: VS Code

Library: tkinter (installed by default when downloading Python)

(Note: My engine may appear inefficient because it doesn't use any other libraries, but the code is very concise.)

## 3. Core Development Process

* Main Code:

<img width="448" height="466" alt="image" src="https://github.com/user-attachments/assets/729027c2-e021-4303-89e4-2e448df2497d" />

Create a main.py file (the main engine) and an index.py file (the file that calculates the division value). Then, import tkinter as tk (not Tk).

* Image loading:

<img width="896" height="899" alt="Screenshot 2026-02-08 211640" src="https://github.com/user-attachments/assets/5c588380-be1b-4f18-aca5-0bf258e384f0" />

img = tk.PhotoImage(file = "duck.png") Add the desired image to the file and insert the "duck.png" section. I'll use the duck image.

* Image processing:

r, g, b = img.get(x, y)
brightness = (r + g + b) // 3

Set the grayscale processing as shown in the code, first converting the image to grayscale and then converting it to ASCII art.

* Finding the Divider:

<img width="643" height="415" alt="image" src="https://github.com/user-attachments/assets/77f0b54c-451f-467f-b4ef-741dd06d6d9a" />

You need to write code in the index.py file to find the optimal value. Load the code from the main.py file, enter index = int(brightness * (len(chars) - 1) / 255), and print(index) to find the divisor.

* Character Mapping:

Map each character to a predefined string (char) based on the brightness of the pixel.

String used: char="@\$#SY%&*+:;., "` (15 characters total, excluding spaces)

Dark areas are represented by multiple strokes (@), and light areas are represented by periods (.) or spaces.

## 4. VS Code Usage Tips (Run)
Zoom Out (Ctrl + -): If the result is too large, try zooming out. The text will be pixelated, so the image will be much clearer!

Disable Word Wrap (Alt + Z): If horizontal lines are cut off when saving to a .txt file, use this shortcut to check the overall configuration.

## 5. Troubleshooting and Improvements (PowerWiki Reference)
Execution Permissions Error: If execution is blocked in the Windows Terminal, see the Set-ExecutionPolicy tip in PowerWiki.

## 6. Source Code

* main.py code

```python
import tkinter as tk

root = tk.Tk()
root.withdraw()

img = tk.PhotoImage(file = "duck.png")

chars = "@$#S%Y&*+:;.,`- "

for y in range(0, img.height(), 10):
    line = ""
    for x in range(0, img.width(), 5):

        r, g, b = img.get(x, y)
        brightness = (r + g + b) // 3

        char_index = brightness // 14
        if char_index > 15: char_index = 15

        line += chars[char_index]
    print(line)
```

* index.py code
```python
import tkinter as tk

root = tk.Tk()
root.withdraw()

img = tk.PhotoImage(file = "duck.png")

chars = "@$#S%Y&*+:;.,`- "

for y in range(0, img.height(), 10):
    line = ""
    for x in range(0, img.width(), 5):

        r, g, b = img.get(x, y)
        brightness = (r + g + b) // 3

        index = int(brightness  * (len(chars) - 1) / 255)
    print(index)
```
powerwiki.official-page

* Duck ASCII art result
```


                                                                 -*%%%Y&YY$
                                                           Y%S########$$$$##%#%%%Y,
                                                       :SSS#$#######SSSSSSSS#######S%%+
                                                      S%&&%***###SS%%%Y%%%SSS###$$$#####S
                                                    +##%##&&&S##SS%YYYY%%SSSS###$$$$$$$$##S
                                                    S#&*&;;;Y##SS%%YYYY%%SS##S#$$$$$$$$$$$##
                                                   ##SS%+:::###SS%%YYY%%SSS##SS$$$$$$$$$$$$##
                                                  `#$$$$$$$$###SS%%YY%%%SS####S$$$$$$$$$$$$$$S
                                                  S$$$$$$$#$$$$#S%%%%%%SSSS##$%$$$$$$$$$$$$$$#
                                        $@@@@@@@$$$SSSSSSS########$$#$$@$$##$$#$$$$$$$$$$$$$$#
                                    %@@@@@@@@@@@@@@@@@*#$%#############$$$$##$$$$$$$$$$$$$$$$#,
                                   #@@@@@@@@@@@@@@@@@####$$@@@@@@@@$$$@@@@@@$S%Y&***+*S@@@$$$$
                                    -@@@@@@@@@@@@@@@@@@@@@@@$$$$$$$$$$$@@@@@@@@@@@@@@@@@@@@$@@
                                        @@@@@@@@@@@@@@@@@@@@@$$$$$$$$$$@@@+&Y%#$$@@@@@@@&&S@@
                                        @@YYYYYYYYYY@@+:@@@@$$$$$$$$$$$@@@++*+**&&YYYYY&&&&Y@@
                                         @@YYYYYYYY@@;;..@@$$$$$$$$@@$@@@******&&&&&YYY&&&&Y`@
                                         @@%&YYYY&Y.;:.::;@@@$$@$@@@@@@@$&&&&&&&&YYYYY&&&&&Y
                                          @@@@$$S,.;*&+:..:S@@@@@@@@@@@@YYYYYYYYYYYYY&&&&&&&
                                              ;......,.;+*&#%&YYY%YYY%%%%%Y%Y%%%%YYY&&&*&&&&
                                            ;..,,,``,:&#S%S%&**YY%%%%%SSSSSS%%%%YYY&&&****&&
                                           *&+*&&**&&YSS#$$#%YYYY%SSSSSSSSSS%YY&&***********
                                                          ,&&+:S###$$$#SS%YY&&&*********+***`
                                                                 #%Y%%%%Y&***+++++++++++++**&
                                                                 -&****++:::::::::::::::++***
                                                                  **+++::;;;;;;;;;:::::::++++:
                                                                 .*++:;;;;.;;.;..;;;::::::::+*.
                                                                 &&+::;;.....;;;;;;;;;;:;:::+++*
                                                                 &*+::;;;;.;.;.;;;;;;;;;;:::::::+::
                                                                **+::;;;;...;...;;;;;;;;:::;:::::::++++
                                                                *+::::;;;.;.;.;;..;;;;;;;;;;;;::::::::++++++:
                                                               **+::::;;;;;;....;.;.;;;;;;;;;;;;::::::+:++++++++:++::.
                                                               **++::;;;;;;;....;;;;;;.;.;;;;;;;:::::::::+++++++:::::::::++:;
                                                              **++:::;;;;;;;;..;;;;;;;;;;;;;;;;;::;;:::::::+++:::::::::++++++++++
                                                              *+++::::;;;;;;;;;;;;.;;;;;;;;;;;;;;;;;;;;;;::++:::::::+::++++++++++++*+
                                                             *&*++::::;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;::::::::::++*+*+++++**
                                                             Y**++::::;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;....;;;;;;;::::::::::++++++**+++++**
                                                             Y**+++:::::;;;;;;;;;;;;:;;;;;;;;:;;;;;;;;;;;..;;;;;;:;::::::::+++++++++***+*****:
                                                             Y***+++++::;;;;;;;;;;;;;;;;:::::;;;;;;;;;;;;.;;;;;;;;;:::::::+:++++++++++**********
                                                             Y&&**+++::::;;;;;;;;;;:;:::::;::::;;;;.;;;;..;;;;;;;;;::::::::::++++++++++***********
                                                             %Y&&&*++::::::;;;;;;:::::::::::::::;;;.;;;;;;;;;;;;;::::::++::::::++++++*&*************
                                                             %%Y&&&**+++::::::;;::::::::::::::::;;;;;;;;;;;;;;::::::::::++:++++++++*&****************,
                                                              %YYY&&**++++++:::::::::::::::::::::;;;;;;;;;;;;::::::::::::++++++++++*******************&
                                                              %%%%Y&&***+*++++::+:::+::::::+:::::::::::;:::;;;:::::::::::::+++*+++*+*+*****************&
                                                               SS%YY&&&&***++++::::::+:+:+:::::::::::+++::::::::::::::::::::+++++*+++++++**************&&`
                                                               :%%%%YY&&&***++++++++++++++++++::+:+++++++++::::::::+:++++::::+:+++++++*+*+**************&&:
                                                                %SS%%%Y&&&****+++++*++++++++++++:+++++**&&**++:::++++++++++::++++++++++**+*+*+***********&&+
                                                                 #SS%%YY&&&****+*++++**++++++++++++++**&&&YY&*+++++*+++++++++++++++++++*+*************+***&&.
                                                                  SS%%%YY&&&&****++++*+*+*++***+++++****&&&Y%%Y&*+++++**++++++++++++++++**+&*++**++**++*****&-
                                                                   SS%%%%YY&&&&&***************************&Y%SSS&************+++++*++++*+***+++++*+********&&
                                                                    #SSS%%YYY&&&&&&***&****************************YY&***********++++++++*+*&***************&&Y
                                                                     S#SS%%%YYYY&&&&&&&*&&***************************+%&******++*++++++*******************&&&&YY
                                                                      .##SSS%%%YYY&&&&&&&&&&***&**********************+++Y%&****+++******&%+***********&*&&&&&YYY
                                                                        $###SS%%%%YYYYY&&&&&&&&&*&&&*&&&&*&**********+++*++*++*%%YYYY%%&++***&*******&&&&&&&YYYY%Y
                                                                         `$###SSS%%%%YYYYYY&&&&&&&&&&**&&&*&***********++++++++++++***********&*****&&&&&&YYYYY%%%%
                                                                           +$$##SSSS%%%%YYYYYYY&Y&&&&&&&&*&&***********++++++++++***++*******&&&&&&&&&YYYYYY%%%%%%%%
                                                                             :$$####SSS%%%%%%YYYY&Y&&YYY&&&&&&&**********++*+++*++*******&&&&&&&&&&&&YYY%%%%%%%%%%%YY
                                                                               -$$$$##SSSS%%%%%%%YYYYYYYYYYYY&&&&***************+********&&&&&&&&&&YY%%%%%%SSSSS%%%%%%
                                                                                  $$$$$####SSSS%%%%%%%Y%%YYYYYY&&&&*&&***&*******&&***&&&&&Y&Y&YYYY%%%%SSSSSSSSSSSS%%Y%
                                                                                    *$$$$$$####SSSSS%%%%%%%%YYYYYYY&&&&&&&&&&&&&*&&&&&&&&YYYY%Y%%%S%SSSSS####SSSSSSSSS%
                                                                                       @$$$$$$$$###SSSSSS%S%%%%%%%%%%%YYYYYYYYYYYY%Y%YYYY%%%%%%%SSSSS###############S##
                                                                                          $$$$$$$$$$######SSSSSSS%%%%%%%%YY%YY%%Y%%%%%%%%SSSSSS#######$$$$$$$$$$$$$$$$
                                                                                             $$$$$$$$$$$$$$$#####SSSSSSS%%%Y%Y%%%S%SSSSSS####$#$$$$$$$$$$$$$$%+`
                                                                                                `$$$$$$$$$$$$$$$$$####SS%%%%Y%Y%%%SS###$$$$$$$$$$$$$$$Y
                                                                                                  $SS####$$$$$$$$$$$$$$$#SS%%YY&&%%#$$$$$$$$$$$@$,
                                                                                                   Y*++*&%#&###$$$$$$$$$$$S%Y***&&&$$$$$$$$;
                                                                                                    +;;;++:         -&#$@@#++:+*&*:
                                                                                                    Y*.,.,;-               &+:::+&
                                                                                                    Y+;...:+               Y:;::+*
                                                                                                    ::;;;:+,               &;;::+&
                                                                                                    +;;;;:*                &;;::+-
                                                                                                    +;.;:+*                *;::+*
                                                                                                    +..;:+;                +;::+*
                                                                                                    +;;;:+                *:;::+*
                                                                                                    *;;:++                :;;:+*.
                                                                                                    *.;++&                :;;:+*
                                                                                                    *;.:*%               ;+:;:+Y
                                                                                                    *.;;:&               &+;;:::
                                                                                                    +..;:&               *+;;:+
                                                                                                    ;..;:&,              ;;..;*
                                                                                                   ;,,.;+ *             .,,,;:&
                                                                                                  :;.,.;&             ;:.,`,;*
                                                                                               -;;::;;;:-           .:;..;;;:Y
                                                                            `;+:;;;;;;..::::;:::*:;;;;;,..;;:;.;;;;;::+::::*%
                                                                       .,;:;......;;...;.YY%Y%S*,.;;;...;;:::::::::.;++*&SS
                                                                                       `.`       `%%Y&**+:;;;;;;:*S#S.

```