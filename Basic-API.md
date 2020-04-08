This page details the basic API for hex scripts.

You can use the editor on the page to write a bot script in javascript for either player. After writing your script, press **Apply** to set that script as current. Then press **Compete** at the top of the page to run each script and display the results. Below is some information about what your script should do.

## Return

Your bot script should return a JS object with the shape `{x: number, y: number}` where number is an integer between 0 and 10. This return describes a coordinate/position on the hex board where (0, 0) is the top left and (10,10) is the bottom right.

## Arguments

Each script is provided three arguments: `friendlies`, `enemies` and `state`.

`friendlies` is an array of board positions that you have a checker on.
`enemies` is an array of board positions that your opponent has a checker on.

`state` is an empty object by default and is persistent between turns. The value of `state` at the end of a bots turn is saved and passed back to the bot on its next turn. In order to save values between turns, you can assign properties to this object.

## Built-In Functions

### makePositionList() : {x : number, y : number}[]

This function returns an array of all possible hex positions.

### log(value : string)

This function will save the provided string and what turn it was saved on. These saved 'logs' can be viewed below the bot in the 'logs' display.