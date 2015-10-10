# how to setup #
## Windows Server ##
### Step 1 ###
download a program like [wamp](http://www.wampserver.com/en/) or [xampp v1.8.3+](https://www.apachefriends.org/index.html) 
> note: any web server with php 5.5+ will do!

### Step 2 ###
Place the server files in the htdocs (xampp) or the www (wamp, etc).
> note: location may differ with other webservers than xampp or wamp!

thats about it for the server!
## Windows Client ##

### Realms-Patch ###
hit WINDOWS LOGO (on keyboard) + R and type in %appdata%/.minecraft/libraries/com/mojang/realms/<br>
in the server files look for an folder called RealmsPatch and look for a file called realms-(Version).jar and <br>realms-(Version).jar.sha.
look for a folder thats the same as the (version) part of the .jar and the .jar.sha.<br>
in that folder you place the .jar and .jar.sha .<br>
this will force minecraft realms to use a http connection instead of an https connection thats protected.<br>
### Hosts file ###
on windows use WINDOWS LOGO (on keyboard) + R<br>
and type in: C:\Windows\System32\drivers\etc<br>
edit the file called "HOSTS" with a program like [notepad ++](https://notepad-plus-plus.org/) or similar.<br>
and type in on the last line:
<br>
    127.0.0.1	mcoapi.minecraft.net   
<br> open minecraft and select realms, it should display the server "PotatoCraft" <br>
> note: you need to do both steps for it to work! 