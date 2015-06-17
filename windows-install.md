1.  Install Python [2.7.10](https://www.python.org/downloads/release/python-2710/) or newer (didn't test on 3.x)

2. [Add Scripts folder](http://docs.python-guide.org/en/latest/starting/install/win/) to Windows PATH, so we can use pip

3. Install PyJNIus:

```
pip install pyjnius
```

4. Install the [wheel](http://pythonwheels.com/) module

```
pip install wheel
```

5. [Download Cython](http://www.lfd.uci.edu/~gohlke/pythonlibs/#cython) for Windows, as a wheel package:

6. Install Cython from the whl package downloaded in last step:

```
pip install Cython...whl
```

7. Add JDK_PATH\jre\bin\server to the Windows PATH, so PyJNIus is able to locate the JVM server.