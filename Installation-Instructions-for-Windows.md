# Setup
## Folders setup & Download
The chapter describes the installation of Energi and also what directories need to be created for the application. This is to keep a standard deployment across all platforms supported among all the community members.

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

## Testing Energi3 App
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

Congratulations! You have successfully started Energi on your Windows PC.

You will need to keep the console open all the time.  If you close it, the application will stop.  You can minimize the Command Prompt to keep the node running.

# Keystore Account
## Create a new Account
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

## Transfer your Account
This step is only needed if you have already created a keystore account file on another computer and you want to copy it to the Windows PC. The account can also be migrated from MEW (see chapter below).

Energi 3.x is account based. Each account has an associated keystore account file. In Energi 2.x, we had one wallet.dat file which held all the account information. You can find existing keystore account file on the computer you created it on and place it in the following location:

<ul>
<li><b>Testnet</b> <code>%APPDATA%\EnergiCore3\testnet\keystore</code></li>
<li><b>Mainnet:</b> <code>%APPDATA%\EnergiCore3\keystore</code></li>
</ul>

## Backup your Account file(s)</h4>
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