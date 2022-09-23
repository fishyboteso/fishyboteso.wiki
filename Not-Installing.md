1. Do not install python from the microsoft store. You have to uninstall it and download it from the link provided on Installation guide.
- After installing python you might have to restart your pc to install fishy on powershell.
- If nothing happens when you type `python -m fishy`: Make sure python alias in windows settings are disabled.

![windows-crap](https://user-images.githubusercontent.com/1882648/116825646-70bce500-ab90-11eb-8eef-f0d021101045.png)

---

2. You want to install something with pip but it says `SyntaxError: invalid Syntax`? 

![15-02-2022-06-33-02](https://user-images.githubusercontent.com/10076396/154067448-30eb107f-5428-4616-b0d4-feb58d98b6d9.png)

You are in python console.
Instead open the Command Line by typing: `ctrl+r` and entering `cmd` or `powershell` and run your command there.

![powershell](https://user-images.githubusercontent.com/1882648/104855055-c4b9fb80-590a-11eb-8f84-49593df3026b.png)

---

3. When you see a long error message after installing fishy ending with either of following error message:

#### Error 1.
```
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\ctypes\__init__.py", line 356, in __init__ 
    self._handle = _dlopen(self._name, mode)`  
OSError: [WinError 126] The specified module could not be found
```
You might have to install the Microsoft Visual C runtime DLL for pyzbar.  
You can get this from https://www.microsoft.com/en-US/download/details.aspx?id=40784

#### Error 2.
```
  File "C:\Users\<username>\OneDrive\Projects\Python\venv\lib\site-packages\d3dshot\dll\dxgi.py", line 189, in initialize_dxgi_factory
    create_factory_func(IDXGIFactory1._iid_, ctypes.byref(handle))
OSError: exception: access violation writing 0x4DBAF26F
```
You have installed 32bit version of python instead of 64bit, use the recommended version of python from [Installation Guide](https://github.com/fishyboteso/fishyboteso/wiki/Installation)

#### Error 3.
```
  File "C:\Python310\lib\tkinter\__inter__.py", line 372, in __init__
    self._root = master._root()
AttributeError: `int` object has no attribute '_root'
```
You have installed incorrect version of python, use the recommended version of python from [Installation Guide](https://github.com/fishyboteso/fishyboteso/wiki/Installation)

#### Error 4.
```
ERROR - Traceback (most recent call last):
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\site-packages\fishy\engine\semifisher\engine.py", line 43, in run
    self._engine_loop()
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\site-packages\fishy\engine\semifisher\engine.py", line 55, in _engine_loop
    self.values = qr_detection.get_values(self.window)
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\site-packages\fishy\engine\common\qr_detection.py", line 25, in get_values
    img = window.processed_image(func=_image_pre_process)
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\site-packages\fishy\engine\common\window.py", line 87, in processed_image
    return func(img)
  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\site-packages\fishy\engine\common\qr_detection.py", line 42, in _image_pre_process
    img = cv2.resize(img, dim, interpolation=cv2.INTER_AREA)
cv2.error: OpenCV(4.5.2) C:\Users\runneradmin\AppData\Local\Temp\pip-req-build-t9hleyt8\opencv\modules\imgproc\src\resize.cpp:4051: error: (-215:Assertion failed) !ssize.empty() in function 'cv::resize'
```
Try fixing the Graphicscard source for python:
https://github.com/SerpentAI/D3DShot/wiki/Installation-Note:-Laptops

***