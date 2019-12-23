***
**Before going through this staking guide, you need to [Install Energi](https://github.com/energicryptocurrency/energi3/wiki/Installing-Energi) if you haven't yet.**
***

# Table of Contents
0. [Creating a shortcut](#creating-a-shortcut)
1. [Run your Masternode](#run-your-masternode)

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


2. Create a shortcut to the <code>run_mn_windows.bat</code> script (Masternode script) to be able to run the Energi3 Node application from your desktop.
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

# Run your Masternode
You need to have more than 10000 NRG to run a Masternode. This is true for Testnet as well as in Mainnet. If you do not have over 10000 NRG, go to the [Staking](https://github.com/energicryptocurrency/energi3/wiki/Staking) guide.

1. Let's start by transferring the 10,000 NRG to the Masternode as collateral. Collaterals are represented my MNGR tokens.
1 MNGR is equal to 10,000 NRG, and can be exchanged anytime in both ways. You can have up to 100,000 NRG (or 10 Masternodes) running on the same node.

#### Command
```
masternode.depositCollateral('0x4180...your_address...275a', web3.toWei('10000', 'ether'), 'password')
```
#### Example Parameters
```
0x4180...your_address...275a       Your account address
'password'                         Your Keystore account password
'10000'                            # of NRG for the collateral (Don't change the value)
'ether'                            _____ (Don't change the value)
```
#### Returns
`0xa82712fbcec6e3....your_tx_id....a0122c45b37fd2b5d3ee` - _If the deposit for the collateral was successful_


2. Check your wallet on our Explorer, and you will see a successful **Token Transfer** Transaction. You can also click on `Tokens` at the top-right corner to see your new MNGR token(s):

![image29](https://user-images.githubusercontent.com/29533633/71354011-f5e6c180-257a-11ea-85eb-b71f8aeaae62.png)


3. In the Coin Balance History tab, you will see the details of the transaction. It includes the amount transferred and the gas fee paid for the transaction:

![image19](https://user-images.githubusercontent.com/29533633/71355537-af479600-257f-11ea-9954-2354a598d114.png)


4. Before announcing your Masternode to the network, keep in mind that each time you will announce it, there is a gas fee you will have to pay. Check if the Masternode is already running:

#### Command
```
masternode.masternodeInfo('0x4180...your_address...275a')
```
#### Example Parameters
```
0x4180...your_address...275a       Your account address
```
#### Returns
```
{
  announcedBlock: 0,
  collateral: 0,
  enode: "",
  isActive: false,
  masternode: "0x0000000000000000000000000000000000000000",
  owner: "0x0000000000000000000000000000000000000000"
}
```


5. You need to check your Energi enode ID. If you see the IP `127.0.0.1` at the end of the result, you will need to replace it with your 'Internet facing' IP address

#### Command
```
admin.nodeInfo.enode
```
#### Returns
```
"enode://999fb5..enode_ID..6b2d8d@35.24..your_machine_ip..17:49797"
```


6. It's time to announce your Masternode to the network. There is a gas price associated with the announcement.

#### Command
```
masternode.announce('0x4180...your_address...275a', 'enode://999fb5..enode_ID..6b2d8d@35.245.169.17:49797', 'password')
```
#### Example Parameters
```
0x4180...your_address...275a       Your account address
enode://99fb59...169.17:49797'     Your Energi enode ID (with your IP)
'password'                         Your Keystore account password
```
#### Returns
```
`0xa82712fbcec6e3....your_tx_id....a0122c45b37fd2b5d3ee` - _If the masternode announcement was successful_
```


7. Check your wallet on our Explorer, and you will see a successful **Transaction** like below:

![image31](https://user-images.githubusercontent.com/29533633/71355461-642d8300-257f-11ea-8356-b69b0b1336e2.png)

You can see the gas fee paid in the `Coin Balance History` tab:

![image28](https://user-images.githubusercontent.com/29533633/71354067-2169ac00-257b-11ea-908a-2a6bf67cbf3f.png)


8. Now, check if your Masternode is currently active on the network:

#### Command
```
masternode.masternodeInfo('0x4180...your_address...275a')
```
#### Example Parameters
```
0x4180...your_address...275a       Your account address
```
#### Returns
```
{
    announcedBlock: 10565,
    collateral: 5e+22,
    enode: "enode://999fb5..enode_id..6b2d8d@35.245.169.17:49797",
    isActive: true,
    masternode: "0x9deb..mn_address..6dd2",
    owner: "0x6731..address..5fa9"
}
```


**Congratulations, you are now running a Masternode on Energi's network!**
