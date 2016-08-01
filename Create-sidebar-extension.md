###Convert dialogs in sidebar (work in progress)

Create dialogs in Dialog Editor. Copy `config.ini` in `TestLib` directory. For each created dialog in `config.ini` set path to `xdl` file.

    [panel1]
    ...
    xdl_ui = /path/to/my/Dialog1.xdl
    
    [panel2]
    ...
    xdl_ui = /path/to/my/Dialog2.xdl
    
Use parameter `-p` to set number of panels (dialogs) in sidebar

    python3 ./unodit.py -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                        -a 'Test_sidebar'
                        -m 'sidebar_convert'
                        -p 2
                        
Available options for parameter `-m`: `'sidebar_convert'`, `'sidebar_files'`...

|Parameter|Description|Note|
|---------|------------|----|
|`'sidebar_convert'`| create files|write your code in `src/pythonpath/ui_logic/Panel*.py` and `src/Test_sidebar.py`|
|`'sidebar_files'`|create sidebar extension files|change `description.txt`, `title.txt` and `license.txt`|
|`'xxxxxxxxx'`|create sidebar extension|extension file `Test_sidebar_Devel.oxt`|
|`'xxxxxxxxx'`|all in one - testing|dialogs_create + dialogs_files + dialogs_oxt|


**Directory structure and parameters**

    TestLib/
            src/  
                Test_sidebar.py           sidebar_convert
                pythonpath/
                    ui/
                        Panel1_UI.py
                        Panel2_UI.py
                    ui_logic/
                        Panel1.py
                        Panel2.py        ---------------       
            META-INF/
                manifest.xml
            description/
                description.txt           
                title.txt
            registration/
                license.txt               sidebar_files
            image/
                icon.png
            Factory.xcu
            Sidebar.xcu
            ProtocolHandler.xcu
            description.xml              --------------
            Test_sidebar_Devel.oxt        sidebar_oxt
