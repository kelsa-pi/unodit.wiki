Convert dialog file `.xdl` to python code and create sidebar extension 

## Usage

- Prepare
    - create dialog in Dialog Editor
    - create option dialog in Dialog Editor (optional)
    - create project directory in `LIBREOFFICE_PATH/4/user/Scripts/python/`
    - copy `config.ini` in project directory and edit section to customize behavior,
      
      for each created dialog in `config.ini` set path to `xdl` file (mandatory) 
    
            [panel1]
            ...
            xdl_ui = /path/to/my/Dialog1.xdl
            ...
            
            
            [panel2]
            ...
            xdl_ui = /path/to/my/Dialog2.xdl
            ...
       
       if you have option dialog (optional) for sidebar panel, set name and path
            
            [panel1]
            ...
            xdl_ui = /path/to/my/Dialog1.xdl
            ...
            option_name = "Option 1 Dialog"
            xdl_option_ui = /path/to/Dialog1_Option.xdl
            
    
- Write code
    - run `unodit` with parameter `sidebar_convert`
      
      use parameter `-p` to set number of panels (dialogs) in sidebar

            python3 ./unodit.py -m 'sidebar_convert'
                                -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                                -a 'Test_sidebar'
                                -p 2
    
    - copy generated files `Panel1.py` and `Panel2.py` from `ui_logic directory`  in `src` directory
      (visible now in `Tools - Macros - My Macros`)
    - write your code in `Panel1.py`, `Panel2.py` or `Test_sidebar.py`                   
    - cut - paste `Panel1.py` and `Panel2.py` back in `ui_logic` directory 
     
- Prepare extension files
    - run `unodit` with parameter `sidebar_files`
    
            python3 ./unodit.py -m 'sidebar_files'
                                -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                                -a 'Test_sidebar'
                                -p 2
    - change `description.txt`, `title.txt` and `license.txt` (optional)
- Create extension
    - run `unodit` with parameter `sidebar_oxt`
    
            python3 ./unodit.py -m 'sidebar_oxt'
                                -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                                -a 'Test_sidebar'
                                -p 2
    
    - install extension `Test_sidebar_Devel.oxt`

Available options for parameter `-m`: `'sidebar_convert'`, `'sidebar_files'`, `'sidebar_oxt'`, `'sidebar_all'`
`'sidebar_all'` = all in one, use for testing

## Directory structure and parameters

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
