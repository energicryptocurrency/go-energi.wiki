# Table of Contents
1. [Download & Installation](#download--installation)
2. [Staking Setup](#staking-setup)
3. [Masternode Setup](#masternode-setup)
4. [Troubleshooting / FAQ](#troubleshooting--faq)

The intent of this document is to provide a step-by-step guide to download and configure Energi3 on a Windows computer. The guide can be used to set up staking as well as a masternode on a Windows PC. Guide tested on Windows 10.

* All versions of Energi3 are built and available for download at [https://github.com/energicryptocurrency/energi3/releases](https://github.com/energicryptocurrency/energi3/releases).

* Help can be found on our [Discord server](https://discord.gg/hm6YekT). 
* **BE CAREFUL -** NEVER trust your Discord DMs. **THE ONLY SAFE PLACE FOR SUPPORT** is in our #help-desk discord channel. Usernames are not unique so only trust green, yellow, blue, and red users (people with roles) **INSIDE** our Discord server.
***
***

# Download & Installation
Now we are ready to download the Energi 3.x application. You can manually download the application or use the automation script.  The script will automate the process to download the Energi3 node application.  It will also download two start scripts and a JavaScript file (content in our [Appendix]()).  
You only need to follow one of the provided solutions.

<details>
<summary><b>Click here for the Windows Setup:</b></summary>
<br>
<b>Sub-Parts</b>

<ul>
<li><a href="#10---energi3-installation">1.0 - Energi3 Installation</a></li>
<li><a href="#11---testing-energi3-app">1.1 - Testing Energi3 App</a></li>
<li><a href="#20---keystore-account-creation">2.0 - Keystore Account Creation</a></li>
<li><a href="#21---copying-your-keystore-account">2.1 - Copying your Keystore Account</a></li>
<li><a href="#22---backup-of-your-keystore-account">2.2 - Backup of your Keystore Account</a></li>
</ul>
<h4>1.0 - Energi3 Installation</h4>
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

Go to the _Testing Energi3 App_ chapter below to make sure the application starts up correctly.

<h4>1.1 - Testing Energi3 App</h4>
We are ready to start the Energi3 node in testnet.  At this time the mainnet is not available.

Type `cmd` in your Windows search bar. Press ENTER.

Run the following commands:
```
cd C:\energi3\bin
energi3 --testnet console
```
When you run the above commands for the first time, Windows will prompt you if you want to block the application through the firewall. 
You must click on **Allow access** to allow energi3 interacting with Internet.

![image27](https://user-images.githubusercontent.com/29533633/71320833-514c7d00-24b1-11ea-8231-1d5c1cd0131d.png)

You will see the following screen. Energi3 App will start to sync with the Energi3 blockchain.

![image9](https://user-images.githubusercontent.com/29533633/71320828-4bef3280-24b1-11ea-99c6-0471397272ce.png)

Congratulations!  You have successfully started the Energi3 Node on your Windows PC.

You will need to keep the console open all the time.  If you close it, the application will stop.  You can minimize the Command Prompt to keep the node running.

<h4>2.0 - Keystore Account Creation</h4>
Go through this step if you want to create a new account. 

You will need to do this if you are : 
<ul>
    <li>Migrating from Energi v2.x</li>
    <li>Creating a new installation of Energi v3.x</li>
</ul>

<i>If you have already created an account, go to the 2.1 chapter ‘Copying your Keystore Account’ below.</i>

1. Create a new account run following command on Energi3 node console: 

```
personal.newAccount('password')
```

Select a <code>password</code> that is hard to guess and has numbers and characters in it. Best practice guidelines for password is to have some punctuation, numbers and capitalization. It should be 8 characters or preferably longer. You will need this password to unlock and withdraw funds among other things. <b>Make sure to save it and safeguard it from prying eyes.</b>

2. To list all the accounts on the node, run the following command:

```
personal.listAccounts
```

![image24](https://user-images.githubusercontent.com/29533633/71322149-b493da80-24c4-11ea-9916-b309034592e2.png)

The screenshot above shows that there are two accounts created on the node. You will have 0 to many accounts showing up in the list
(0 if you have not migrated or created an account on the node).

3. Once you have created a personal account, you can <code>exit</code> out of the node.

<h4>2.1 - Copying your Keystore Account</h4>
This step is only needed if you have already created a keystore account file on another computer and you want to copy it to the Windows PC. The account can also be migrated from MEW (see chapter below).

Energi 3.x is account based. Each account has an associated keystore account file. In Energi 2.x, we had one wallet.dat file which held all the account information. You can find existing keystore account file on the computer you created it on and place it in the following location:

<ul>
<li><b>Testnet</b> <code>%APPDATA%\EnergiCore3\testnet\keystore</code></li>
<li><b>Mainnet:</b> <code>%APPDATA%\EnergiCore3\keystore</code></li>
</ul>

<h4>2.2 - Backup of your Keystore Account</h4>
<b>This step is a MUST if you have created a new keystore account and you do not have a backup of the keystore account file anywhere else. You should backup the keystore account file to a different computer / drive so that in the event your computer crashes and you do not have access to the file. You will need to restore from the backup to access your funds.</b>

The <code>personal.newAccount</code> command noted above creates a keystore account file. It is like the wallet.dat file in Energi 2.x. We must make a backup of this file and save it in a secure location on a different computer. The keystore account file(s) can be found in the following location:

<ul>
<li><b>Testnet</b> <code>%APPDATA%\EnergiCore3\testnet\keystore</code></li>
<li><b>Mainnet:</b> <code>%APPDATA%\EnergiCore3\keystore</code></li>
</ul>

1. The keystore file has the following format:
```
UTC--2019-08-28T16-59-55.731471255Z--82cf..40_characters..c0a5
```

![image18](https://user-images.githubusercontent.com/29533633/71322326-b8c0f780-24c6-11ea-92fa-9839d8d7aec5.png)

2. Make a copy of the file to another folder/computer.  Energi3 address are like Ethereum addresses. They are represented as 40-characters hexadecimal strings with a hex prefix ( "0x" ), 42 characters in total.  In the example the account number will look like this:
```
0x82cf..42_characters_keystore_account..c0a5
```
</details>

<details>
<summary><b>Click here for the Mac Setup:</b></summary>
Working on it
</details>

***
***

# Staking Setup
Following the installation and setup of Energi3, here are the steps to setup a staking node.

<details>
<summary><b>Click here for the Windows Staking Setup:</b></summary>
<br>
<b>Sub-Parts</b>
<ul>
<li><a href="#creating-a-shortcut">Creating a shortcut</a></li>
<li><a href="#start-staking">Start staking</a></li>
</ul>

#### Creating a shortcut
The scripts will redirect the console logs to a file. <i>They will not clutter the console.</i>

```
run_windows.bat        Start a staking node on Windows PC
run_mn_windows.bat     Start a masternode on Windows PC
```

1. Edit <code>password.txt</code> with Notepad. Enter the password of your keystore account and save the file.

![image4](https://user-images.githubusercontent.com/29533633/71322633-11de5a80-24ca-11ea-979b-4e9a9d5f9e4a.png)

2. Create a shortcut to the <code>run_windows.bat</code> script (Staking script) to be able to run the Energi3 Node application from your desktop.
<ul>
<li>Open Explorer and go to <code>C:\energi3\bin</code></li>
<li>Select the <code>run_windows.bat</code> script, right click over it and select <b>Create shortcut</b></li>
<img src="https://user-images.githubusercontent.com/29533633/71322737-23743200-24cb-11ea-939e-ce045886bc72.png"></img>

<li>Rename the shortcut you just created in <code>energi3</code></li>
<img src="https://user-images.githubusercontent.com/29533633/71322758-61715600-24cb-11ea-8986-ed6c470b8301.png"></img>
<img src="https://user-images.githubusercontent.com/29533633/71322769-82d24200-24cb-11ea-8fbd-9df06be5bb2c.png"></img>

<li>Drag the shortcut to your desktop</li>
<img src="https://user-images.githubusercontent.com/29533633/71322868-e610a400-24cc-11ea-957e-5391a79f21e3.PNG"></img>

<li>Right click on the shortcut and click on <b>Edit</b>. We are going to add the personal account number created in the chapter above:</li>
<img src="https://user-images.githubusercontent.com/29533633/71322965-19076780-24ce-11ea-9631-c6cc6e76f11d.PNG"></img>
<img src="https://user-images.githubusercontent.com/29533633/71322970-32a8af00-24ce-11ea-9b69-64962b3a7220.png"></img>

<li><code>set "PERSONAL_ACCOUNT=0x4180...your_address...275a"</code></li>
</ul>

3. Run the Energi3 shortcut to start the Node. You will see the application console windows opening:

![image9](https://user-images.githubusercontent.com/29533633/71320828-4bef3280-24b1-11ea-99c6-0471397272ce.png)

You will need to keep the console open all the time.  If you close it, the application will stop.  You can minimize the Terminal window to keep the node running.

On the Energi3 Node console, type `exit` to stop the node application.

## Part 2 - Start Staking

</details>



<details>
<summary><b>Click here for the Mac Setup:</b></summary>
Working on it
</details>

***
***

# Masternode Setup

***
***

# Troubleshooting / FAQ

***
***