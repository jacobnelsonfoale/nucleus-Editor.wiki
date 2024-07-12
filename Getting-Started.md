# Install
## Linux

### Running binary files
Install wget from your Linux distro's package manager 
`sudo apt install wget`

To install nucleus-editor run
`wget https://github.com/jacobnelsonfoale/nucleus-Editor/releases/download/v24.2/NT`

*Alternatively you can just grab this binary file from the latest releases on GitHub*

Make sure file is executable
`chmod +x NT`

Run file
` ./NT `


### Adding to path
Adding nucleus to $PATH allows you to run the text editor from anywhere on your system in the terminal with the NT command. Alternatively I would recommend for convenience to rename NT to nt if you want to make it easier to run in the terminal.

Find Location of path
`echo $PATH`

/usr/local/bin is going to be the location 99.99% of the time
`sudo mv NT /usr/local/bin`

Run file to make sure everything is working properly
`NT`

*If you run into any problems try to repeat the install steps once again to make sure something did not go wrong.*

### Editing code and compiling from source
clone the GitHub repo
`git clone https://github.com/jacobnelsonfoale/nucleus-Editor`

cd into file 
`cd nucleus-Editor`

The source code is located in one file *main.py* if you would like to compile nucleus-editor into a executable for either Windows of Linux then use Pyinstaller to generate the executable.

https://pypi.org/project/pyinstaller/

*NOTE: When using pyinstaller remember to use --onefile flag when compiling otherwise the file will have to be bundled with other files. Windows defender will flag the app if you add this flag and most likely if you remove it as well.*

## Windows
Go to the [Releases](https://github.com/jacobnelsonfoale/nucleus-Editor/releases) page the GitHub repo and download the installer. Run and install like any other app. 

### Making changes
If you would like to make changes and compile on windows then download [pyinstaller](https://pyinstaller.org/en/stable/) and run. \
`pyinstaller main.py --onefile --windowed`