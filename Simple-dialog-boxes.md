####Dialogs

All dialogs are defined in `simple_dialogs.py`. In order to use dialog eg. `SelectBox` in your script `Test_dialogs.py` import it:

    from simple_dialogs import SelectBox

GUI operations are a simple a matter of invoking SelectBox functions with a few parameters
    
    s = SelectBox(message="Select your favorite city", title="My choice", choices=["New York","London", "Paris", "Berlin"])
    print(s)

Generate files with option `'dialogs_create'` and read `Test_dialogs.py` for more information.
 

#####SelectBox 

Usage: SelectBox(message="Select one item", title="SelectBox", choices=['a','b','c'])

Return: a string, or `None`

![SelectBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/SelectBox.png)


#####OptionBox

Usage: OptionBox(message="Select multiple items", title="OptionBox", choices=['a','b','c'])

Return: a tuple of selected items, or empty tuple

![OptionBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/OptionBox.png)

#####TextBox
Usage: TextBox(message="Enter your input", title="TextBox", text="")

Return: a string, or `None`

![TextBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/TextBox.png)

#####NumberBox
Usage: NumberBox(message="Enter a number", title="NumberBox", default_value=0, min_=-10000, max_=10000, decimals=0)

Return: an integer/float or `None`

![NumberBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/NumberBox.png)


#####DateBox
Usage: DateBox(message="Date of birth", title="BirthDay")

Return: the selected date in format YYYYMMDD

![DateBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/DateBox.png)

#####FolderPathBox

Usage: FolderPathBox(title='Get directory path')

Return: the path of a directory or an empty string

![FolderPathBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/FolderPathBox.png)

#####FilePathBox

Usage: FilePathBox(title='Get file path')

Return: the path of a file or an empty string

![FilePathBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/FilePathBox.png)

#####MessageBox

Usage: MessageBox(message="Message", title="MessageBox")

![MessageBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/MessageBox.png)

#####ActionBox

Usage: ActionBox(message="Message", title="ActionBox")

Return: `OK` or `NO` or `Cancel`

![ActionBox](https://github.com/kelsa-pi/unodit/blob/master/resource/simpe_dialogs/ActionBox.png)