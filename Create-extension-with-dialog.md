###Convert XDL file to python code and create extension

Use parameter `-f` to set the path to **any** local directory with `xdl` file.

    python3 ./unodit.py -f 'LIBREOFFICE_PATH/4/user/basic/DialogLib/Default.xdl'
                        -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                        -a 'Test_convert'
                        -m 'script_convert'

Available options for parameter -m: `'script_convert'` , `'script_files'` , `'script_oxt'` , `'script_all'`

|Parameter|Description|Note|
|---------|------------|----|
|`'script_convert'`|convert `xdl` file|write your code in `src/Test_convert.py`|
|`'script_files'`|create script extension files|change `description.txt`, `title.txt` and `license.txt`|
|`'script_oxt'`|create script extension      |extension file `Test_convert_Devel.oxt`|
|`'script_all'`|all in one - testing|convert `xdl` file + create script extension files + script extension|

**Directory structure and parameters**

    TestLib/
            src/
                Test_convert.py           script_convert
                pythonpath/
                    Test_convert_UI.py   ---------------       
            META-INF/
                manifest.xml
            description/
                description.txt           script_files
                title.txt
            registration/
                license.txt
            Addons.xcu
            description.xml              --------------
            Test_convert_Devel.oxt        script_oxt
            