# COLLADA Import hints

The import of COLLADA files may fail due to different reasons, look in the console to find out what went wrong:

-  Input is not proper UTF-8, indicate encoding ! Bytes: ...

    This means that the .dae file contains non ascii charachters, they can be identified by running the following:
 grep --color='auto' -P -n "[\x80-\xFF]" myFile.dae

