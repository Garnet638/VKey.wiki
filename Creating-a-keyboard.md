# Creating your first keyboard
So you want to make a keyboard eh? Well here's how!


First, create a .json file that looks like this


    {
      "attributes" : {
        "name" : "",
        "author" : ""
      },
      "rows" : {
      }
    }

The name of the keyboard goes in `name`, and likewise your name goes in `author`

Inside rows, for each row of text you want to create an array like so


    "1" : [
      ["`","~"],
      ["1","!"],
      ["2","@"],
      ["3","#"],
      ["4","$"],
      ["5","%"],
      ["6","^"],
      ["7","&"],
      ["8","*"],
      ["9","("],
      ["0",")"],
      ["-","_"],
      ["=","+"],
      ["{bksp}"]
    ],

That's a sample from `en-us.json`. Let's break it down.


The `"1"` signifies what row of the keyboard it is.

The structure of the keys goes `[LOWERCASE, UPPERCASE, CONTROL, ALT]`, allowing for up to 4 different keys in one space.

## VKey also allows for modifier keys

Alt: `{lalt}` or `{ralt}`

Control: `{lctrl}` or `{rctrl}`

Shift: `{lshift}` or `{rshift}`

Caps Lock: `{capsl}`

Tab: `{tab}`

Backspace: `{bksp}`

Space: `{space}`

Enter: `{enter}`

Windows: `{win}`




## Example keyboard


    {
      "attributes" : {
        "name" : "English (United States)",
        "author" : "Gabriel Ch"
      },
      "rows" : {
        "1" : [
          ["`","~"],
          ["1","!"],
          ["2","@"],
          ["3","#"],
          ["4","$"],
          ["5","%"],
          ["6","^"],
          ["7","&"],
          ["8","*"],
          ["9","("],
          ["0",")"],
          ["-","_"],
          ["=","+"],
          ["{bksp}"]
        ],
        "2" : [
          ["{tab}"],
          ["q","Q"],
          ["w","W"],
          ["e","E"],
          ["r","R"],
          ["t","T"],
          ["y","Y"],
          ["u","U"],
          ["i","I"],
          ["o","O"],
          ["p","P"],
          ["[","{"],
          ["]","}"],
          ["\\","|"]
        ],
        "3" : [
          ["{capsl}"],
          ["a","A"],
          ["s","S"],
          ["d","D"],
          ["f","F"],
          ["g","G"],
          ["h","H"],
          ["j","J"],
          ["k","K"],
          ["l","L"],
          [";",":"],
          ["'","\""],
          ["{enter}"]
        ],
        "4" : [
          ["{lshift}"],
          ["z","Z"],
          ["x","X"],
          ["c","C"],
          ["v","V"],
          ["b","B"],
          ["n","N"],
          ["m","M"],
          [",","<"],
          [".",">"],
          ["/","?"],
          ["{rshift}"]
        ],
        "5" : [
          ["{lctrl}"],
          ["{win}"],
          ["{lalt}"],
          ["{space}"],
          ["{ralt}"],
          ["{rctrl}"]
        ]
      }
    }
