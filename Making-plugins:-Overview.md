## Some informations
If you want to make plugin for voxelctf_server you will need basic orientation in Lua language.
## Creating empty plugin
To create empty plugin go to your voxelctf installation. Enter folder `res/server/scripts`. Create here new folder with your plugin name (It shouldn't contain spaces). Enter that folder and create file `main.lua`, this will be main file of your plugin. Open that file with your favourite text editor and write this: `server_write("Hello!")`. Save file and run server. You should see following output: `(Log) [ServerScript] <Your plugin name>: Hello!`