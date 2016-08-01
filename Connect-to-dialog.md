###Connect to XDL file with python code

Create dialog `Default.xdl` in dialog project `DialogLib` in My Macros (`Tools - Macros - Organize Dialogs - Dialogs - My Dialogs`)
    
    python3 ./unodit.py -f 'LIBREOFFICE_PATH/4/user/basic/DialogLib/Default.xdl'
                        -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib''
                        -a 'Test_connect'
                        -m 'connect'
               
Available options for parameter `-m`: `'connect'`.

|Parameter|Description|Note|
|---------|------------|----|
|`'connect'`|connect to `xdl` file|write your code in `src/Test_connect.py`|

**Directory structure**

    TestLib/
            src/
                Test_connect.py 
