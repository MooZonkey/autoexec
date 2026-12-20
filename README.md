Please download from the releases menu to the right, which can be found here:
https://github.com/MooZonkey/autoexec/releases 

If you are experiencing network issues with my cfg, then you have substandard internet connectivity. I had to create a separate repository for your use case.

If needed, download and use one of the supplemental networking cfg files here:
https://github.com/MooZonkey/autoexec-supplementary-scripts

Keep in mind that two networking modules cannot be executed at once. Using more than 1 of the networking modules will result in the cvars (settings) being overwritten by whichever script executes last. 
Retain only the desired networking module. Delete the other one(s). 






The installation method is the same regardless of if you download all.zip, or allButGraphics.zip.
Go to the Releases section to the right
Download the most recent release. If you want to optimize everything: download all.zip. If you want to optimize everything but graphics: download allButGraphics.zip. 
Once the desired content is downloaded: extract the contents of the *.zip to your game's directory.
The game directory is in different locations depending on your operating system. To determine where your game files are easily, right click TF2 in your Steam Library, click Properties > Installed Files > Browse

Once you're in the base directory for TF2: navigate to the 'tf' folder, then once again into the 'cfg' folder. 

Now, extract the contents of the zip file here. 







The final thing to configure before launching the game is to edit the game's launch options. 
Right click TF2 > Properties > General

Scroll down just a bit until you see 'Launch Options', and then paste the following in:

-vulkan -high -skip -novid -nojoy -nosteamcontroller -noff -softparticlesdefaultoff -particles 512 -reuse -console -nohltv -useforcedmparms -noforcemaccel -noforcemspd -noshaderapi -nominidumps	-dev


Vulkan may seem to be redundant here since the game runs it natively now, but it was implemented to "unstick" people's misconfigured installations from prior autoexec's.
To learn more about why RirectX 8 or 9 shouldn't be used, read my guide here:
https://steamcommunity.com/sharedfiles/filedetails/?id=3449187110











The remainder of this 'read me' section will serve as a repository for my personal favorite configuration changes to TF2. 

HUD: https://github.com/quickkennedy/quakehud


MODS:

no hats bgum: https://pevhs.ch/tf2/

cleanTF2plus: https://github.com/JarateKing/CleanTF2plus

visual fix  : https://github.com/agrastiOs/Ultimate-TF2-Visual-Fix-Pack

less distracting explosions: https://gamebanana.com/mods/12444
