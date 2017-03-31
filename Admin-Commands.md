Brief help pages for administrative commands can be found ingame, by using **/aspetadmin help**. 

## Informative Commands
Informative commands show you where pets are and help you find them.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspetadmin list</td>
    <td>Lists all pet owners on your server, along with the type of the pet.</td>
</tr>
<tr>
    <td>aspetadmin near [radius]</td>
    <td>Lists pets near you, along with their distance from you. Radius defaults to 32 blocks or can be specified.</td>
</tr>
<tr>
    <td>aspetadmin tp &lt;player&gt;</td>
    <td>Teleports to the players' pet.</td>
</tr>
</table>

## Remove Commands
Remove commands allow you to unbind or kill players' pets. In this context, unbind means to delete the player's pet status, but not remove the armor stand. Kill means to delete both the pet and the linked armor stand.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspetadmin killp &lt;player&gt;</td>
    <td>Kills the player's pet.</td>
</tr>
<tr>
    <td>aspetadmin unbindp &lt;player&gt;</td>
    <td>Unbinds the player's pet.</td>
</tr>
<tr>
    <td>aspetadmin killr &lt;radius&gt;</td>
    <td>Kills pets in the specified radius around you.</td>
</tr>
<tr>
    <td>aspetadmin unbindr &lt;radius&gt;</td>
    <td>Unbinds pets in the specified radius around you.</td>
</tr>
</table>

## Administrative Commands
Administrative commands perform other sorts of actions on players' pets.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspetadmin transfer &lt;source&gt; &lt;target&gt;</td>
    <td>Transfers ownership from the source player to the target player. This can be an imaginary player, in order to set doormen that won't take up your pet slot.</td>
</tr>
</table>

## Data Commands
Commands that have to do with the config files and data

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspetadmin reload</td>
    <td>Reloads the configuration file from disk, does not require server restart. Use this after you have made changes to the config file and saved.</td>
</tr>
<tr>
    <td>aspetadmin load &lt;kill|preserve&gt;</td>
    <td>Loads pet data from disk, does not require server restart. You must specify whether to kill current pets or not (this will remove their armor stands!). Use "/aspetadmin load kill" to kill current pet armor stands when loading, or "/aspetadmin load preserve" to keep the armor stands, but they will no longer be pets. Using preserve will also override the removal of duplicated armor stands if enabled in the config.</td>
</tr>
<tr>
    <td>aspetadmin save</td>
    <td>Saves pet data to disk, does not require server restart. This is the same thing that happens when the plugin auto-saves.</td>
</tr>
</table>

## Miscellaneous Commands
Other commands that don't fit into categories.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspetadmin help</td>
    <td>Displays admin command help ingame.</td>
</tr>
</table>