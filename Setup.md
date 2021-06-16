# Setup Instructions for Windows / Linux & MacOS

## Windows
For Windows user, three methods are provided. Use any one of them.

### Installer (Windows) [Easy and Quick]
If you are not familiar with Python, using the ```covid-vaccine-slot-booking.exe``` executable file would be the easiest way. 
[Download it from here](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest/download/covid-vaccine-slot-booking.exe). 

It might trigger an anti-virus alert. That's because I used ```pyinstaller``` to package the python code and it needs a bit more effort to avoid such alerts.


### Self Setup (Recommended)
1. [Download](https://www.python.org/downloads/windows/) and install Python 3.8+
2. Clone this repo
   ```bash
   git clone https://github.com/bombardier-gif/covid-vaccine-booking.git
   ```
   OR 
   [Download source](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest) and extract it.
3. Install dependencies
    ```bash
   pip install -r requirements.txt
    ```
4. Running
   ```bash
   python src\covid-vaccine-slot-booking.py
   ```

## Linux/MacOS
1. Make sure [Python 3.8+](https://python.org) is installed.
2. Clone this repo
   ```bash
   git clone https://github.com/bombardier-gif/covid-vaccine-booking.git
   ```
   OR
   [Download source](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest) and extract it.
3. Install dependencies
    ```bash
   pip install -r requirements.txt #If this fails try, pip3 install -r requirements.txt
    ```
4. Software dependencies
    - For Linux, install beep
    ```bash
    sudo apt-get install beep
   ```
   - For MacOS, install SoX 
   ```bash
   brew install SoX 
   ```
