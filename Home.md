Welcome to the IaconServer wiki!  
  
Please report all issues in **Almagnus1/IaconClient**  
  
Note: **Almagnus1/IaconConfig** must be setup at **IaconServer\config** or the server will use default config for all mods.  This can cause unexpected issues.
  
Server Update instructions:  
1. Create a local copy of the Iacon Modpack with the curse client to acquire all of the mod jars.  
2. Wipe the entire contents of **Iacon Server\mods**  
3. Copy everything from **Curse Client Minecraft root\Instances\Iacon Modpack\mods** to **Iacon Server\mods**  
4. Goto [FML's download page](http://files.minecraftforge.net/) and download the WMI installer for the FML version matching the client, and install the server to an empty directory.  
5. Delete the forge and minecraft_server JARs from the IaconServer root directory, and delete **IaconServer\libraries**, then copy over all of the contents of the directory you installed to.