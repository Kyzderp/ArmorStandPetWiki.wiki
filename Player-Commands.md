Brief help pages for commands can be found ingame, by using **/aspet help**. 

## Action Commands
Action commands cause your pet to do something.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspet call</td>
    <td>Calls your pet to you, if your pet is able to walk. If your pet was previously sitting, it will stand up and walk to you.</td>
</tr>
<tr>
    <td>aspet insult &lt;player&gt;</td>
    <td>Makes your pet walk up to the specified player, say a random insult as defined in **/aspet insults**, and return to you.</td>
</tr>
<tr>
    <td>aspet say &lt;message&gt;</td>
    <td>Makes your pet say a message by displaying it above its head. You can use &'s to have color and format codes.</td>
</tr>
<tr>
    <td>aspet tell &lt;player&gt; &lt;message&gt;</td>
    <td>Makes your pet walk up to the specified player, say the message, and then return to you.</td>
</tr>
<tr>
    <td>aspet goto [x y z]</td>
    <td>Makes your pet walk to coordinates if using /aspet goto <x> <y> <z>, or go to your current location if using /aspet goto</td>
</tr>
<tr>
    <td>aspet ditch</td>
    <td>Unbinds your pet, i.e. makes the armor stand no longer your pet, but the armor stand will remain.</td>
</tr>
<tr>
    <td>aspet delete</td>
    <td>Deletes your pet, i.e. makes the armor stand no longer your pet AND also deletes the armor stand.</td>
</tr>
<tr>
    <td>aspet sit</td>
    <td>Makes your pet sit down on the spot.</td>
</tr>
<tr>
    <td>aspet hug &lt;player&gt;</td>
    <td>Makes your pet walk up to the specified player, hug them, then return to you.</td>
</tr>
</table>

## Settings Commands
Settings commands define certain settings or attributes for your pet. "Settings" refer to pet settings such as name, greetings, and speed. "Attributes" refer to the attributes of the armor stand itself, such as whether it shows the arms, as well as the size of the armor stand. 

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspet name &lt;name&gt;</td>
    <td>Sets a name for your pet that will display above its head when it is not talking. You can use &'s to have color and format codes.</td>
</tr>
<tr>
    <td>aspet speed &lt;speed&gt;</td>
    <td>Sets the speed for your pet. This is the distance it moves per step. When walking, each step takes 3 ticks to take, which is about 1/7th of a second.</td>
</tr>
<tr>
    <td>aspet greetrange &lt;range&gt;</td>
    <td>Sets the greeting range in which the pet will greet players. This is for Doorman pets only.</td>
</tr>
<tr>
    <td>aspet reset</td>
    <td>Resets the settings for your pet. This does not affect equipment or the armor stand attributes.</td>
</tr>
<tr>
    <td>aspet attr &lt;arms|baseplate|visible|small&gt; [on|off]</td>
    <td>Toggles or sets attributes for your pet. For example, if I want to change my Needy Child to a normal-sized armor stand, I would do /aspet attr small off.</td>
</tr>
</table>

## Utility Commands
Utility commands show help.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspet help</td>
    <td>Display help ingame</td>
</tr>
<tr>
    <td>aspet where</td>
    <td>Tells you the coordinates of your pet, in case you have lost it somehow.</td>
</tr>
</table>

## Message Commands
Message commands help you to define and edit the possible things that your pet says.

<table width="100%">
<tr>
    <th width="20%">Command</td>
    <th>Description</td>
</tr>
<tr>
    <td>aspet insults</td>
    <td>
Shows the help page for setting insults, used when your pet insults someone.
<ul>
<li><b>aspet insults list</b> - Shows the list of insults that the pet currently has</li>
<li><b>aspet insults add &lt;message&gt;</b> - Adds an insult to the list</li>
<li><b>aspet insults remove &lt;number&gt;</b> - Removes the specified entry from the insult list</li>
</ul>
    </td>
</tr>
<tr>
    <td>aspet announces</td>
    <td>
Shows the help page for setting announcements, which are what the pet says when it returns to you.
<ul>
<li><b>aspet announces list</b> - Shows the list of announcements that the pet currently has</li>
<li><b>aspet announces add &lt;message&gt;</b> - Adds an announcement to the list</li>
<li><b>aspet announces remove &lt;number&gt;</b> - Removes the specified entry from the announcement list</li>
</ul>
    </td>
</tr>
<tr>
    <td>aspet greetings</td>
    <td>
Shows the help page for setting greetings. This is for Doorman pets only.
<ul>
<li><b>aspet greetings list</b> - Shows the list of greetings that the pet currently has</li>
<li><b>aspet greetings add &lt;message&gt;</b> - Adds a greeting to the list</li>
<li><b>aspet greetings remove &lt;number&gt;</b> - Removes the specified entry from the greeting list</li>
</ul>
    </td>
</tr>
</table>
