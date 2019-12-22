# Table of Contents
1. [Download & Installation](#download--installation)

The intent of this document is to provide a step-by-step guide to download and configure Energi3 on a Windows computer. The guide can be used to set up staking as well as a masternode on a Windows PC. Guide tested on Windows 10.

All versions of Energi3 are built and available for download at [https://github.com/energicryptocurrency/energi3/releases](https://github.com/energicryptocurrency/energi3/releases).

# Download & Installation

Now we are ready to download the Energi 3.x application. You can manually download the application or use the automation script.  The script will automate the process to download the Energi3 node application.  It will also download two start scripts and a JavaScript file (content of JavaScript provided in the chapter below: _Add-on JavaScript to check your balances_).  
You only need to follow one of the provided solutions.

<details>
<summary><b>Click here for the Windows Setup:</b></summary>
<br>
The chapter describes what directories need to be created for the Energi3 Node application. This is to keep a standard deployment across all platforms supported among all the community members.
The chapter describes how to download the Energi3 Node application using a batch script.

The intended use of the folders are noted below:
```
C:\energi3	       Root directory for Energi3 Application
C:\energi3\bin	       Energi3 binaries directory
C:\energi3\js	       Energi3 JavaScript directory
```

1) Open a new file explorer. Under the ‘This PC’ tab **[1]**, click on the ‘C:’ disk **[2]**.

2) Right click in the folder **[3]**, click on New > Folder **[4]**

![ener3-folder](https://user-images.githubusercontent.com/29533633/71319868-2d366f00-24a4-11ea-9a08-fb8fa87c97c7.png)


3) Inside the energi3 folder, create two new folders bin and js, as shown below.

![manual](https://user-images.githubusercontent.com/29533633/71320157-c9ae4080-24a7-11ea-8c0d-5ea5d807a827.png)


4) Now you need to download all the files below and move them in the correct folders :

**Download `C:\energi3\bin` files**
* [energi3-windows-4.0-amd64.exe](https://s3-us-west-2.amazonaws.com/download.energi.software/releases/energi3/0.5.10/energi3-windows-4.0-amd64.exe)
* [run_windows.bat](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/run_windows.bat)
* [run_mn_windows.bat](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/run_mn_windows.bat)
* [passwd.txt](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/scripts/passwd.txt)

**Rename `energi3-windows-4.0-amd64.exe` to `energi3.exe` (Right click > Rename)**

**Download `C:\energi3\js` files**
* [util.js](https://raw.githubusercontent.com/zalam003/EnergiCore3/master/publictest/js/utils.js)


You can check to see if all the files are downloaded correctly:

![bin_manual](https://user-images.githubusercontent.com/29533633/71320160-cca93100-24a7-11ea-856d-b49478ee4356.png)

![js_manual](https://user-images.githubusercontent.com/29533633/71320163-ce72f480-24a7-11ea-98d8-b3e11b207464.png)

Go to the _Test Application_ 2.2 chapter below to make sure the application starts up correctly

</details>

<details>
<summary><b>Click here for the Mac Setup:</b></summary>
Working on it
</details>