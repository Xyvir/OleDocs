---
layout : default
title: How to turn function into block
parent: Users
---

| How to turn function into block ||
|-|-|
| #1 ||
| In this guide we will learn how to convert a function block diagram into it's own individual function block in Quartus II. This process will work virtually identically for verilog files as well. See the open "Block1.bdf*" above; the asterisks means our file is not currently saved. We will need to save it to disk, so go to File > Save. |![](How_to_turn_function_into_block-img/01-How_to_turn_function_into_block.png)|
| #2 ||
| In quartus, Left Click on  menu item Save. |![](How_to_turn_function_into_block-img/02-How_to_turn_function_into_block.png)|
| #3 ||
| In quartus, Name your file (here named Block2.bdf for example) then Left Click on  button Save |![](How_to_turn_function_into_block-img/03-How_to_turn_function_into_block.png)|
| #4 ||
| Now that our desired function block diagram file is saved, we will need to make it our top-level entity. Right click on your new file in Project Navigator. |![](How_to_turn_function_into_block-img/04-How_to_turn_function_into_block.png)|
| #5 ||
| In quartus, Left Click on  menu item Set as Top-Level Entity |![](How_to_turn_function_into_block-img/05-How_to_turn_function_into_block.png)|
| #6 ||
| Now we will need to compile our function block diagram. Click on Processing. |![](How_to_turn_function_into_block-img/06-How_to_turn_function_into_block.png)|
| #7 ||
| In quartus, Left Click on  menu item Start Compilation |![](How_to_turn_function_into_block-img/07-How_to_turn_function_into_block.png)|
| #8 ||
| If your block is correct, Compilation will be succesfull. |![](How_to_turn_function_into_block-img/08-How_to_turn_function_into_block.png)|
| #9 ||
| Now that our funciton block diagram is compiled, we will need to convert it into a usable symbol (block.) Double-click on the block diagram again to bring it's window into focus. |![](How_to_turn_function_into_block-img/09-How_to_turn_function_into_block.png)|
| #10 ||
| Once it's in focus, Left Click on  menu item File |![](How_to_turn_function_into_block-img/10-How_to_turn_function_into_block.png)|
| #11 ||
| In quartus, select Create/Update menu item. |![](How_to_turn_function_into_block-img/11-How_to_turn_function_into_block.png)|
| #12 ||
| In quartus, Left Click on  menu item Create Symbol Files for Current File |![](How_to_turn_function_into_block-img/12-How_to_turn_function_into_block.png)|
| #13 ||
| In quartus, Left Click on  button Save. It will automatically name based on your block diagram file name, which is fine in most cases. |![](How_to_turn_function_into_block-img/13-How_to_turn_function_into_block.png)|
| #14 ||
| In quartus, Left Click on  button OK. Now we will look on how to insert the newly-created block symbol file. |![](How_to_turn_function_into_block-img/14-How_to_turn_function_into_block.png)|
| #15 ||
| In our example Block 1 is our Top-Level design. We double-click on it to open it. |![](How_to_turn_function_into_block-img/15-How_to_turn_function_into_block.png)|
| #16 ||
| Now in our Block1 diagram view, right click to insert a new symbol. |![](How_to_turn_function_into_block-img/16-How_to_turn_function_into_block.png)|
| #17 ||
| In quartus, Left Click on  menu item Insert |![](How_to_turn_function_into_block-img/17-How_to_turn_function_into_block.png)|
| #18 ||
| In quartus, Left Click on  menu item Symbol... |![](How_to_turn_function_into_block-img/18-How_to_turn_function_into_block.png)|
| #19 ||
| Expand the 'Project' folder at the top of the insert symbol dialog. |![](How_to_turn_function_into_block-img/19-How_to_turn_function_into_block.png)|
| #20 ||
| This will show us a list of all our custom blocks. Double click on the 'block2' symbol file we created earlier. |![](How_to_turn_function_into_block-img/20-How_to_turn_function_into_block.png)|
| #21 ||
| In quartus, Left Click on  button OK |![](How_to_turn_function_into_block-img/21-How_to_turn_function_into_block.png)|
| #22 ||
| Now we can place the symbol block where we want. IMPORTANT NOTE: If you ever make changes to the underlying logic of your original block, you will need to re-do this entire procedure to update the symbol file with the new logic, then re-insert all new symbol files. Unfortunately, there isn't a way to back-propogate changes to the underlying logic. |![](How_to_turn_function_into_block-img/22-How_to_turn_function_into_block.png)|
| #23 ||
| If you are not happy with the pin-out placement of your custom function block, these can be manually adjusted. To do this, Right click on your symbol and ... |![](How_to_turn_function_into_block-img/23-How_to_turn_function_into_block.png)|
| #24 ||
| In quartus, Left Click on  menu item Edit Selected Symbol |![](How_to_turn_function_into_block-img/24-How_to_turn_function_into_block.png)|
| #25 ||
| You can drag the pins to re-arrange them to your desired configuration. |![](How_to_turn_function_into_block-img/25-How_to_turn_function_into_block.png)|
| #26 ||
| We slightly lowered the O pin to be in the center. |![](How_to_turn_function_into_block-img/26-How_to_turn_function_into_block.png)|
| #27 ||
| Click the 'Save' icon to make sure your new pin arrangment of the symbol file is saved. |![](How_to_turn_function_into_block-img/27-How_to_turn_function_into_block.png)|
| #28 ||
| Now we can go back to our original top-level diagram and insert our adjusted block, and remove the old one. |![](How_to_turn_function_into_block-img/28-How_to_turn_function_into_block.png)|
| #29 ||
| You have succesfully turned your individual block diagram design into it's own custom symbol block! |![](How_to_turn_function_into_block-img/29-How_to_turn_function_into_block.png)|


