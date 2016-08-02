Connect to dialog file `.xdl` with python code

##Usage

- Prepare
    - create project directory in `LIBREOFFICE_PATH/4/user/Scripts/python/`
    - create dialog `Default.xdl` in dialog project `DialogLib` in My Macros (`Tools - Macros - Organize Dialogs - Dialogs - My Dialogs`)
    - copy `config.ini` in project directory and edit section to customize behavior (optional)

- Write code
    - run `unodit` with parameter `connect`
    
            python3 ./unodit.py -f 'LIBREOFFICE_PATH/4/user/basic/DialogLib/Default.xdl'
                                -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib''
                                -a 'Test_connect'
                                -m 'connect'
                        
    - write your code in generated file `Test_connect.py`

Available options for parameter `-m`: `'connect'`.


##Directory structure

    TestLib/
            src/
                Test_connect.py 
