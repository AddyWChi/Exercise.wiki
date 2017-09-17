## Spec
The request is to print out follow shape in console window.

    _____*_____
    ____***____
    ___*****___
    __*******__
    _*********_
    ***********
    _*********_
    __*******__
    ___*****___
    ____***____
    _____*_____

## Thought
My first thought is to create a method that takes two parameters, width and height.  Then I notice width and height need to be odd number to be able to print a nice diamond shape in console window.  Then complexity of parameter validation check come to mind and my instinct is to avoid complexity.  I ask myself just to get it working before making it smart.

1. How to print out the first star?
2. Since the height is x, I will need a loop to print #1 x times.  
3. But #2 will print a * column. I need a logic to decide when to start printing star and when to print underline.
4. After getting #3 to work, I find out I need a way to shorten the star out put.  That's another logic.

After getting all these figure out, there is the diamond output.

## Project
[PrintDiamond](https://github.com/AddyWChi/Exercise/tree/master/ConsoleApp/PrintDiamond) 

  
