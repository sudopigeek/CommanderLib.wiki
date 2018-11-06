### Assuming that you have installed CommanderLib, you can now implement it into your code.  
### Place `using CommanderLibraries_v1;` at the beginning of your file to include it, and replace the version number at the end with the version you have.

### Below is a brief summary of each function:

* TextFormatting.Indent
     
     Returns a string of indented text.  Use it like this:
     `System.Console.WriteLine(TextFormatting.Indent(20) + "Indented text");`
     Replace the number with whatever amount you need.

* TextFormatting.Pause
                  
     Pauses the console and displays the specified text:
     `TextFormatting.Pause("text to be displayed");`
     This function will pause your OS after displaying the text and wait for any key to be pressed before continuing.

* TextFormatting.PasswordMask
                 
     Masks console input with a character of your choice. Use it like so:
       `System.Console.Write("Password: ");`
       `string password = TextFormatting.PasswordMask('*');`
        If you don't want the asterisk, replace it with any character that you want displayed.
       PasswordMask automatically gets user input, so there is no need for Console.Readline().

* FileActions.ReadFile

    Returns a string representing the test in a file:
       `System.Console.WriteLine(FileActions.ReadFile(@"0:\FILE.txt"));`
    This code will print the contents of the file FILE.txt to the console.
             