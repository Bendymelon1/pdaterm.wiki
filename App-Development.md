When creating plugins/apps for PDATerm, some guidelines must be followed.

Below is an example *.conf file for the plugin pdaterm.pda:
'''lua
    conflen=10
    progname=PDATerm Example Plugin
    progfile=pdaterm.pda
    customicon=no
    #customiconpath=
    useexticon=yes
    #iconbg=colors.green
    #icontxt=colors.white
    #admin=no
    type=customapp
    #This is an example PDATerm Plugin Config File
    #If your plugin auto generates configs, please adhere to the format shown here. Otherwise, it will not work.
    #The program name should not be longer than 8 characters.
    #To disable a config line, put a hash symbol (#) in front of the line.
    #You cannot disable progname, progfile, customicon, useexticon, and type.
    #If it is not already included, please be sure to include the config file with the plugin.
    #A program may also auto-generate a config file.
    #When referring to colours, use either the colors api format, or the colors number.
    #The config file should not be more than the line count specified in conflen. (Maximum is 10.)
'''