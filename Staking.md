***
**Before going through this staking guide, you need to [Install Energi](https://github.com/energicryptocurrency/energi3/wiki/Installing-Energi) if you haven't yet.**
***

# Table of Contents
0. [Creating a shortcut](#creating-a-shortcut)
1. [Start Staking](#start-staking)

# Creating a shortcut
Creating a shortcut is needed, for both staking and running a masternode.
You need to go through this steps if you just installed Energi.

<details>
<summary><b>Click here for the Windows tutorial</b></summary>
<br>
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

3. Rename the shortcut you just created in <code>energi3</code>

<img src="https://user-images.githubusercontent.com/29533633/71322758-61715600-24cb-11ea-8986-ed6c470b8301.png"></img>

<img src="https://user-images.githubusercontent.com/29533633/71322769-82d24200-24cb-11ea-8fbd-9df06be5bb2c.png"></img>

4. Drag the shortcut to your desktop

<img src="https://user-images.githubusercontent.com/29533633/71322868-e610a400-24cc-11ea-957e-5391a79f21e3.PNG"></img>

5. Right click on the shortcut and click on <b>Edit</b>. We are going to add the personal account number created in the chapter above:

<img src="https://user-images.githubusercontent.com/29533633/71325207-af955200-24e9-11ea-85be-13fc9c4636d7.PNG"></img>

<img src="https://user-images.githubusercontent.com/29533633/71322970-32a8af00-24ce-11ea-9b69-64962b3a7220.png"></img>

<code>set "PERSONAL_ACCOUNT=0x4180...your_address...275a"</code>

6. Run the Energi3 shortcut to start the Node. You will see the application console windows opening:

![image9](https://user-images.githubusercontent.com/29533633/71320828-4bef3280-24b1-11ea-99c6-0471397272ce.png)

You will need to keep the console open all the time.  If you close it, the application will stop.  You can minimize the Terminal window to keep the node running.

On the Energi3 Node console, type `exit` to stop the node application.

</details>

<details>
<summary><b>Click here for the Mac tutorial</b></summary>
Working on it
</details>

# Start Staking
In order to start staking you need a minimum of 1 NRG to stake.

Run the following command to unlock your account and start staking:
#### Command
```
personal.unlockAccount('0x4180...your_address...275a', 'password', 0, true)
```
#### Example Parameters
```
0x4180...your_address...275a       Your account address
'password'                         Your Keystore account password
0                                  ____
true                               True means unlocked for staking only
```
#### Returns
`true` - _If the account was successfully unlocked_

**Congratulations, you are now staking your coins!**
