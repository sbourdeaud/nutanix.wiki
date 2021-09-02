Metro Availability clusters on vSphere are a great way to combine RPO 0 with minimal RTO as well. They consist of having two separate Nutanix storage clusters which are combined into a single HA/DRS compute cluster in vCenter.
Synchronous replication is done at the storage container/datastore level, and you can have active/standby container pairs on each site if you want.  You can even include non-metro protected virtual machines in the same cluster, simply by placing them into different storage containers/datastores.

This solution does come with its own limitations though, the main one being on the total number of files that can be stored into a metro enabled container. This is mostly to avoid penalizing performance when snapshots are taken every 6 hours (snapshots are required to not have to replicate everything from scratch when you failback; instead, synchronization is resumed after having been interrupted from the last snapshot).

This means that in large enterprise environments, you may end up with dozens of metro enabled storage containers, and failing them back and forth in the event of a datacenter maintenance or simply for testing purposes can become tedious and error prone.
In comes automation with [invoke-MaFailover.ps1](https://github.com/sbourdeaud/nutanix/blob/master/vmware/esxi/invoke-MaFailover.ps1). 

This script lets you failover one or multiple metro enabled storage containers/protection domains without service interruption for planned maintenance or DR test purposes.  
It contains a number of pre-checks such as making sure that no hosts are down or that a software upgrade is not in progress.  It then uses DRS to move virtual machines from one group of hosts to another, lets you reset DRS overrides if there are any in place, and moves powered off VMs automatically. 
If you then want to also place the hosts in maintenance and even shut them down, it will make sure that all non-metro protected virtual machines are powered off first. 
After powering your cluster back up, you can also use it to re-enable all metro replication, and of course, move your protection domains back where they belong. 

# Pre-requisites
For simple planned failovers (without maintenance mode or shutdown), the script will work with PowerShell Core (any version) or PowerShell 5.0 and above. 
For failovers with maintenance mode or shutdown, the script requires to run on a Windows machine with either PowerShell Core or PowerShell 5.0 and above.

In addition, the following PowerShell Gallery modules need to be installed on the machine where the script will run:
1. **VMware.PowerCLI** : this is the module to interface with the VMware vSphere API on vCenter.
2. **SSHSessions** : this is the module used to run ssh commands inside CVMs in order to stop the Nutanix cluster before shutting down the CVMs. 
If the machine used to run the script has Internet access, the script will attempt to install automatically those modules if they are not already installed. 
If the machine does not have Internet access, the modules should be downloaded and installed manually  inside the PowerShell modules directory. 

If self-signed certificates are used on vCenter, the PowerCLI module must be configured to ignore SSL errors with the following command: 

`Set-PowerCLIConfiguration -InvalidCertificateAction Ignore -Scope All` 

The PowerShell execution policy must also be configured to unrestricted with the following command: 

`Set-ExecutionPolicy Unrestricted -Scope LocalMachine`

The credentials used for Nutanix clusters (Prism) must be the same on both Nutanix clusters which make up the metro availability cluster. This can be an Active Directory credential. 
The credentials used for CVM ssh access must be the same across all CVMs of the same Nutanix cluster. 
You can pre-create credential files which will be encrypted and only readable by the same logged in user on the same workstation with the `-prismCreds`, `-vcenterCreds` and `-cvmCreds` parameters. 
The first time you use those parameters with a credential name (which can be whatever you want), the script will prompt you for the username and password and will then store that information in encrypted files for future use.

The same vCenter server must be registered in Prism for both Nutanix clusters which make up the metro availability cluster.

The DRS cluster in vCenter must have DRS host groups named as follows: 

* DRS_HG_MA_`Nutanix cluster name` 

The DRS cluster in vCenter must have vm groups named as follows: 

* DRS_VM_MA_`datastore name` 

The DRS cluster in vCenter must have DRS rules named as follows: 

* DRS_Rule_MA_`datastore name` 

The workstation used to run the script must have access to the following systems and TCP ports: 
* **TCP 9440** for both Nutanix clusters virtual IP addresses
* **TCP 443** for vCenter
* **TCP 22** for CVMs of the Nutanix cluster used in the script parameter -cluster

# Planned Failovers
The parameter `-pd` is used to control which protection domains are failed over. You can use either a single protection domain name, a comma separated list of protection domain names or all. 

You specify the name of the Nutanix cluster with the `-cluster` parameter.  This can be an IP address of an FQDN. 

If you do not want to be prompted for credentials every time you run this command, you can use the `-prismCreds` _<name of credentials file>_ and `-vcenterCreds` _<name of credentials file>_ to generate encrypted credentials file. 

Example of failing over all metro availability protection domains for a Nutanix cluster: 

`./invoke-MaFailover.ps1 -cluster mynutanixcluster1.local -prismCreds MyNutanixCredentials -vcenterCreds MyVcenterCredentials -pd all`

The script will:

1.	Try to connect the Nutanix cluster and retrieve cluster information
2.	Extract the Nutanix cluster name, vCenter IP address and check if DRS is enabled
3.	Check that the redundancy factor of the Nutanix cluster is at least 2
4.	Check that there are no on-going software upgrades on the Nutanix cluster
5.	Retrieve hosts information from the Nutanix cluster
6.	Retrieve protection domain information and make sure that all specified protection domains are enabled and active on this cluster.  If all protection domains are specified, it will only consider those which are metro availability, enabled and active.
7.	Retrieve remote site information for the Nutanix cluster, figure out the remote site IP address for the remote site used in the metro availability protection domains, check all protection domains are using the same remote site and try to connect to that remote site.
8.	Try to connect to vCenter, identify the HA/DRS compute cluster (using the Nutanix host IP addresses as a reference), lookup DRS host and VM groups and DRS rules.
9.	Update DRS rules for the specified protection domains (using the datastore name as an index)
10.	Wait until DRS moves all VMs off hosts of the Nutanix cluster
a.	If any virtual machines are powered off in one of the metro enabled containers, they will be migrated to a random host on the other site
b.	If any virtual machines have DRS overrides, the script will by default prompt the user if they want to remove the DRS override permanently. This behavior can be changed to default by using the `-resetOverrides` parameter
11.	Promote protection domains on the remote site
12.	Re-enable replication on protection domains from the remote site

# Planned Failover and Maintenance Mode:
To put ESXi hosts in maintenance mode, simply add the `-action maintenance` parameter. 

Note that this will also require specifying CVM credentials with the `-cvmCreds` _<credentials file name>_ (this file gets generated automatically the first time you run this parameter). 

Note that you cannot specify partial protection domains when using `-action` as all protection domains must be failed over. 

If some virtual machines are not protected by metro availability on the Nutanix cluster, you will have to move them manually off the Nutanix cluster ESXi hosts, or you can use the `-shutdownUvms` parameter to power them down cleanly before the Nutanix cluster is stopped. 
If VMs haven’t cleanly powered down after a default period of **300 seconds** (5 minutes), they will be forced powered off.  The time period to wait before forcing power off can be controlled using the `-timer` parameter (specified in seconds). 

If you ran the script but it failed to stop the Nutanix cluster because there were remaining powered on virtual machines, you can use the `-skipfailover` parameter to resume script execution to the part where the Nutanix cluster is stopped, CVM shut down, and ESXi hosts put in maintenance mode. 

Example:

`./invoke-MaFailover.ps1 -cluster mynutanixcluster1.local -prismCreds MyNutanixCredentials -vcenterCreds MyVcenterCredentials -cvmCreds MyCvmCredentials -action maintenance` 

In addition to all the steps ran for failing over protection domains, the script will:

1. Try to ssh to the first CVM in the Nutanix cluster
2. Once all protection domains have been failed over and re-enabled, send the Nutanix cluster stop command to the first CVM in the cluster
3. Send the VM guest shutdown command for all CVMs in vCenter for the given Nutanix cluster
4. Put all ESXi hosts of the specified Nutanix cluster in maintenance mode

# Planned Failovers and Hosts Shutdown
To shut down ESXi hosts after protection domains have been failed over, simply use the `-action shutdown` parameter.  Note that this will also require specifying CVM credentials with the `-cvmCreds` _<credentials file name>_ (this file gets generated automatically the first time you run this parameter). 

Note that you cannot specify partial protection domains when using `-action` as all protection domains must be failed over. 

If some virtual machines are not protected by metro availability on the Nutanix cluster, you will have to move them manually off the Nutanix cluster ESXi hosts, or you can use the `-shutdownUvms` parameter to power them down cleanly before the Nutanix cluster is stopped.  

If VMs haven’t cleanly powered down after a default period of **300 seconds** (5 minutes), they will be forced powered off.  The time period to wait before forcing power off can be controlled using the `-timer` parameter (specified in seconds). 

If you ran the script but it failed to stop the Nutanix cluster because there were remaining powered on virtual machines, you can use the `-skipfailover` parameter to resume script execution to the part where the Nutanix cluster is stopped, CVM shut down, ESXi hosts put in maintenance mode and then shut down. 

Example: 

`./invoke-MaFailover.ps1 -cluster mynutanixcluster1.local -prismCreds MyNutanixCredentials -vcenterCreds MyVcenterCredentials -cvmCreds MyCvmCredentials -action shutdown` 

In addition to all the steps ran for failing over protection domains and moving ESXi hosts in maintenance mode, the script will: 

1. Send the VMhost shutdown command for all ESXi hosts in the given Nutanix cluster thru vCenter.

# Recovering replication after cluster has been restarted:
If you previously used the maintenance or shutdown action command with the script, you will need to perform the following actions to recover service and come back to the initial situation: 

1. Power on all hosts using IPMIs (IPMI IP addresses are displayed as part of the script output when you use the shutdown action)
2. Move the ESXi hosts out of maintenance mode in vCenter
3. Power on CVMs on the ESXi hosts
4. SSH to a CVM and run the cluster start command.
5. Re-enable replication for all protection domains (you can use the `-reEnableOnly` parameter with the script to facilitate that if you have a lot of protection domains)
6. Migrate/Failover protection domains to where they were initially using the script

# September 2021 Updates: unplanned failovers and failbacks, custom DRS objects and limiting impact of having multiple metro protection domains
There are now a number of additional parameters aimed at facilitating unplanned failovers and failbacks for complex environments:
1. The `unplanned` parameter will try to ping the remote site, and if it can't, it will promote the specified metro protection domains which are in standby mode if they are not protected by a witness.
2. The `DisableOnly` parameter will disable metro protection domains which are active but in decoupled mode on the target cluster, this is meant to be used as a failback step right after the cluster that went down is brought back up.  It can then be followed by a `reEnableOnly` on the other cluster to resume replication. 
3. Each metro protection domain re-enable is now followed by a 2 minutes pause to limit impact on the cerebro service. This delay can be changed with the `reEnableDelay` parameter.  The default 120 seconds are based on recommendations by Nutanix engineering.  In addition, a maximum of 3 concurrent replication will occur at any given time. This can be controlled with the `maxConcurrentRepl` parameter.
4. You can define your own DRS custom objects by editing the customization section at the beginning of the script.  This lets you specify host and vm group names for each cluster in your environment as well as rule names. This is useful if, for example, you do not have a DRS rule per container but one per cluster.

Finally, when doing planned or unplanned failovers, the list of processed protection domains is now exported to a csv file in the working directory.  This csv file can be specified as input with the `pd` parameter to facilitate failback operations.

As a reminder, to failback after an unplanned failover, you would:
1. Power back on the cluster in the datacenter that had a disaster,
2. Use the `DisableOnly` parameter on that cluster,
3. Use the `reEnableOnly` parameter on the other cluster to restore replication for all protection domains,
4. Do a planned failover from the cluster targeted in step 3 to the cluster targeted in step 2 using the csv file created during the unplanned failover as a source list for protection domains.

# Example output for maintenance mode execution:
In the first step, the script checks it can connect to all components and that everything is in order:
![step1](https://i.imgur.com/xqpaNi1.png)
![step1-2](https://i.imgur.com/m5dwOl7.png)
It then figures out which compute cluster those hosts belong to:
![step2](https://i.imgur.com/60gESWG.png)
And then moves on to update DRS rules and wait for VMs to be moved:
![step3](https://i.imgur.com/l4SxdUI.png)
Then processes the protection domains on the Nutanix cluster to move them to the other cluster (it does assume they are protected by a witness):
![step4](https://i.imgur.com/yWE27ct.png)
![step5](https://i.imgur.com/XjpkZf8.png)
After that, it checks if there are any remaining VMs that need to be shut down:
![step6](https://i.imgur.com/mx0ZNJa.png)
And sends the cluster shutdown command:
![step7](https://i.imgur.com/JHsc4Ga.png)
And waits for the Nutanix cluster to report that it shut down correctly:
![step8](https://i.imgur.com/fCg3oia.png)
Before putting the ESXi hosts in maintenance mode and cleaning things up:
![step9](https://i.imgur.com/2UwB3m8.png)