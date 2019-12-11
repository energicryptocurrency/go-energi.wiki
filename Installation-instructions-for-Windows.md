All versions of Energi3 are built and available for download at [https://github.com/energicryptocurrency/energi3/releases](https://github.com/energicryptocurrency/energi3/releases).

The guide can be used to set up staking as well as a masternode. Tested on Windows 10.

# Energi3 Downloads
Now we are ready to download the Energi 3.x application.  You can manually download the application or use the automation script.  The script will automate the process to download the Energi3 node application.  It will also download two start scripts and a JavaScript file (content of JavaScript provided in the chapter below: _Add-on JavaScript to check your balances_).  
You only need to follow one of the provided solutions.

## Automated Download
The chapter describes how to download the Energi3 Node application using a batch script.  The script will create the following directories in the C:\ drive:
```
C:\energi3	       Root directory for Energi3 Application
C:\energi3\bin	       Energi3 binaries directory
C:\energi3\js	       Energi3 JavaScript directory
```
On the keyboard, hold [Windows Key] + [R].  On the pop up window, type the following and click 'Ok'.
```
Explorer https://raw.githack.com/zalam003/EnergiCore3/master/publictest/scripts/pubtest_install_windows.bat
```
![image7](https://user-images.githubusercontent.com/29533633/70614407-ccd54100-1c0a-11ea-9508-6ef8c9d0ca90.png)


Save the file in C:\energi3

![image37](https://user-images.githubusercontent.com/29533633/70614678-40774e00-1c0b-11ea-8512-03a6c3e6b88c.png)


Start Command Prompt as administrator by going to `Start` -> `Windows System` -> `Command Prompt`.
Right click on Prompt and then select `More` -> `Run as administrator`

![image34](https://user-images.githubusercontent.com/29533633/70614681-42411180-1c0b-11ea-93cc-4211655d777c.png)


A pop-up “User Account Control” window will appear.  Click `Yes` to continue.

![image19](https://user-images.githubusercontent.com/29533633/70614695-479e5c00-1c0b-11ea-9675-04777a3daeca.png)


An “Administrator Command Prompt” window will appear.

![image21](https://user-images.githubusercontent.com/29533633/70615091-09556c80-1c0c-11ea-9d1b-20d09ba6a16e.png)


Copy/paste the text below into the Administrative Command Prompt window and then press Enter.  This script will download and setup the latest Energi3 node application on the Windows PC.

```
cd c:\energi3

pubtest_install_windows.bat
```

![image1](https://user-images.githubusercontent.com/29533633/70615299-6d783080-1c0c-11ea-888c-a01360364281.png)


The script will download files. The progress will be shown like below:

![image40](https://user-images.githubusercontent.com/29533633/70615125-16725b80-1c0c-11ea-8d24-4e355628810b.png)


After completion, you will see “Done”.  Press any key to continue.

![image35](https://user-images.githubusercontent.com/29533633/70615128-183c1f00-1c0c-11ea-9e05-c1eea590928b.png)


In Explorer, you can check to see if all the files downloaded correctly:

![image14](https://user-images.githubusercontent.com/29533633/70615345-808b0080-1c0c-11ea-95bd-b47213a60151.png)


Go to the _Test Application_ chapter below to make sure the application starts up correctly

## Manual Download

The chapter describes what directories need to be created for the Energi3 Node application. This is to keep a standard deployment across all platforms supported among all the community members.

Open File Explorer and create a folder named energi3 in the `C:\ drive`. Open the energi3 folder and create two folders bin and js. The intended use of the folders are noted below:

```
C:\energi3	Root directory for Energi3 Application
C:\energi3\bin	Energi3 binaries directory
C:\energi3\js	Energi3 JavaScript directory
```

![image15](https://user-images.githubusercontent.com/29533633/70615658-1b83da80-1c0d-11ea-80a7-04685dbce3a5.png)


Using your web browser, download the Energi3 Node application using the URL below and save it into the `C:\energi3\bin` folder.  At the time of writing the version available was `0.5.7`.  Check the latest version and replace the version to make sure you downloaded the most recent version of the application.

Save the application and scripts in the `C:\energi3\bin directory`:

* [energi3-windows-4.0-amd64.exe](https://s3-us-west-2.amazonaws.com/download.energi.software/releases/energi3/0.5.7/energi3-windows-4.0-amd64.exe)
* [run_windows.bat](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/run_windows.bat)
* [run_mn_windows.bat](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/run_mn_windows.bat)
* [passwd.txt](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/passwd.txt)

Rename `energi3-windows-4.0-amd64.exe` to `energi3.exe` using Explorer.

Save the `util.js` in `C:\energi3\js` directory:
* [utils.js](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/js/utils.js)

![image36](https://user-images.githubusercontent.com/29533633/70615673-22aae880-1c0d-11ea-9c7e-4518dfc30a06.png)

![image14](https://user-images.githubusercontent.com/29533633/70615706-32c2c800-1c0d-11ea-81e7-aed709fad72d.png)