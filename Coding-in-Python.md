Developing trading logic in Python language by using Visual Studio Code ( VSCode ).

## Contents
1. Basic Python Code Setup in VSCode
2. Install python packages in VSCode

***

# Basic Python Code Setup in VSCode

> Prerequisite:
1. Install python in below link
https://www.python.org/downloads/
2. Install Visual Studio Code
https://code.visualstudio.com/download
> In VSCode
1. Install Python Extension
2. Open new file ( Ctrl + N )
3. Write basic python code
4. Save that file with extension `.py`
5. Right click and choose option `Run Python File in Terminal` to run the code
6. Debug the code by using function key `F5`, use `F10`, `F11` for Step over
7. Use ( Shift + F5 ) to exit the debugger.

> **For more details**, Please refer the link https://youtu.be/iQPbnTteGs4

***

# Install python packages in VSCode

> Prerequisite:
1. pip: is a package-management system written in Python used to install and 
manage software packages. The pip exe exist in python folder:

* 64bit Python: C:\Users\..\AppData\Local\Programs\Python\Python38\Scripts\pip.exe

* 32bit Python: C:\Users\..\AppData\Local\Programs\Python\Python38-32\Scripts\pip.exe

2. Make sure pip exe path is exist in system environment variable path.
> In VSCode
1. Open New Terminal ( Ctrl + Shift + ` )
2. For install yfinance package, execute the commend 
`pip install yfinance`
2. For uninstall yfinance package, execute the commend
`pip uninstall yfinance`

> **Note:** If we get an error '_OSError: [WinError 193] %1 is not a valid Win32 application_',
while installing yfinance then please install **Python 32 bit** instead of 64 bit and try again.

> **For more details**, Please refer the link https://youtu.be/iQPbnTteGs4
 
