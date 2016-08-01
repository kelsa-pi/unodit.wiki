###Convert XDL file to python code and embed in LibreOffice document

Use parameter `-f` to set the path to **any** local directory with `xdl` file.
Place ODF document eg. `Text document.odt` in  project dir.(tested with `.odt`, `.ods`, `.odp` and `.odg`).

    python3 ./unodit.py -f 'LIBREOFFICE_PATH/4/user/basic/DialogLib/Default.xdl'
                        -d 'LIBREOFFICE_PATH/4/user/Scripts/python/TestLib'
                        -a 'Test_embed'
                        -m 'embed_convert'

Available options for parameter `-m`: `'embed_convert'`, `'embed_pack'`, `'embed_all'`

|Parameter|Description|Note|
|---------|------------|----|
|`'embed_convert'`|convert `xdl` file|write your code in `src/Test_embed.py`|
|`'embed_pack'`|pack     |pack macro in `Text document_MACRO.odt`|
|`'embed_all'`|all in one - testing|embed_convert + embed_pack|

**Directory structure and parameters**

    TestLib/
            Text document.odt
            src/                          embed_convert
                Test_embed.py            --------------
            Text document_MACRO.odt       embed_pack
