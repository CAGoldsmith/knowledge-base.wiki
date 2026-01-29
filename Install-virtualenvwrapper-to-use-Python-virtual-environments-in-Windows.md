## Prerequisites
* [Git for Windows](https://git-scm.com/install/windows) installed
* [Python](https://www.python.org/downloads/windows/) installed

> [!IMPORTANT]
> Python version must be 3.12 to work with the FANC package. Using 3.14 will cause install to fail.

## Figure out what version of python is installed
1. Open a Git terminal by right clicking in a folder in the File Explorer, choosing "Show more options" (Win11 only), then choosing "Git Bash Here".
2. Enter `python` then press Tab twice to bring up a list of all of the versions installed.
3. Use `python<XX> --version` to determine the version number for each installation.
4. Use `which python<XX>` to get the path for the latest version and copy it down.

## Make a venv
Run the following in the GitBash terminal, replacing `/c/Users/clari/AppData/Local/Python/bin/python3.14` with the path name you copied down.
```
cd ~
mkdir .venv
cd .venv
/c/Users/clari/AppData/Local/Python/bin/python3.14 -m venv venv-for-virtualenvwrapper
source venv-for-virtualenvwrapper/scripts/activate
```
After this completes, the env name should be listed above the computer information in the terminal prompt, so you should see something like: 
```python
((venv-for-virtualenvwrapper) )
Clarus@MSI MINGW64 ~/Documents/NeLy
```
Run the command `which pip` to confirm this worked. If it didn't, Google about it.

## Install virtualenvwrapper

Run the command `pip install virtualenvwrapper`

## Configure virtualenvwrapper
1. Run the following lines in the GitBash terminal:
```
cd ~
mkdir .virtualenvs
mkdir Devel
```
2. Create a file named `.bashrc` in the main directory of your user profile (e.g. `/c/Users/<XX>`). It may already exist, in which case just open it in Notepad to edit it.
3. Add these lines to the file, replacing `<XX>` with your user profile folder name:
```
export VIRTUALENVWRAPPER_PYTHON=/c/Users/<XX>/.venv/venv-for-virtualenvwrapper/scripts/python
export VIRTUALENVWRAPPER_VIRTUALENV=/c/Users/<XX>/.venv/venv-for-virtualenvwrapper/scripts/virtualenv
export WORKON_HOME=/c/Users/<XX>/.virtualenvs
export PROJECT_HOME=/c/Users/<XX>/Devel
source /c/Users/<XX>/.venv/venv-for-virtualenvwrapper/scripts/virtualenvwrapper.sh
```
4. Run the command `source ~/.bashrc` to apply these changes without restarting the terminal.
    * After reopening the terminal for the first time, you may see the message: `WARNING: Found ~/.bashrc but no ~/.bash_profile, ~/.bash_login or ~/.profile.` This is ok, as Git for Windows will simply create a `~/.bash_profile` file for you.

5. Run the command `mkvirtualenv <name>` to create a virtual environment with your desired name

## Potentially useful resources
[About .bashrc files in Windows](https://www.w3tutorials.net/blog/git-for-windows-bashrc-or-equivalent-configuration-files-for-git-bash-shell/)

[How to Set Up mkvirtualenv on Windows](https://blog.shadowcoding.com/blog/mkvritualenv-windows-setup/)