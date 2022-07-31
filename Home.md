## What It Is
flightcommand adds the ability to provide creative flight in survival mode, both as a gamerule to affect all players, and as a command to provide flight selectively to specific users.

## How It Works
The gamerule is 'doCreativeFlight':
    
    /gamerule doCreativeFlight true

The command for individual flight is, by default, 'flight' (this can be changed in the flightcommand-common.toml):

To show status:

    /flight hextun

To change status:

    /flight hextun true|false


## Configuring flightcommand-common.toml
### variable : type : default

### enableGameruleOnWorldStart : boolean : false
This will attempt to enable the gamerule on server start. Note that if you are already controlling gamerules elsewhere, this may conflict. In that case, just set this to false and it will not try to do anything, allowing control to be managed elsewhere.

This option can be useful for setting up dedicated servers if you lack an ability to enforce the gamerule setting otherwise.

### flightCommand : string : "flight"
Allows you to override the default command used to grant/query/remove flight capability separate from the gamerule.

For example, normally you would issue something like '/flight hextun true', but if you wanted to use the old '/fly' command, change this config value to "fly" and you can then issue '/fly hextun true'.

FWIW, I didn't want to interfere with anyone who, for whatever reason, already had something looking for 'fly' so I chose 'flight' by default. But I understand why folks might prefer 'fly' given its history.

## Licensing
All code developed by me for this project is licensed under the MIT license.

Permission is implicitly granted to include this mod in a modpack; a shout-out would be nice if you do.