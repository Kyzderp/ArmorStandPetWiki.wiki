ArmorStandPet uses dynamic permissions in regards to available commands and pet types. 

#### armorstandpet.*
This gives ALL permissions listed below. You will probably want to give this to your admins.

#### armorstandpet.use
This is a very important permission! A player MUST have the armorstandpet.use permission to even be able to have a pet. Giving the armorstandpet.command.* and armorstandpet.type.* permissions is not enough; the player won't be able to open the choosing menu when they crouch + right click if they don't have **armorstandpet.use**.

#### armorstandpet.admin
To use any of the /aspetadmin commands, a player must AT LEAST have the **armorstandpet.admin** permission.

#### armorstandpet.admin.*
This gives permission for _all_ of the admin commands for ArmorStandPet. In order to give permission for only specific commands, you can omit the armorstandpet.admin.* and only give access to the individual permissions using **armorstandpet.admin.&lt;commandname&gt;**, such as **armorstandpet.admin.near**. Make sure that you also give the **armorstandpet.admin** permission, without the .*.

#### armorstandpet.command
To use any of the /aspet commands, a player must AT LEAST have the **armorstandpet.command** permission.

#### armorstandpet.command.*
This gives permission for _all_ of the player commands for ArmorStandPet. This means anything to do with /aspet. If you want to give access to only specific commands, you can do so with **armorstandpet.command.&lt;commandname&gt;**, such as **armorstandpet.command.call**. Make sure that you also give the **armorstandpet.command** permission. Beware! If you do not give a player the **armorstandpet.command.ditch** permission, they won't be able to get rid of their pet unless it's done by an admin.

#### armorstandpet.type.*
This gives permission to use _any_ of the pet types. To give access to only a few types, use the same steps as above, like **armorstandpet.type.needychild**. The name should be the same as listed in the configuration file, i.e. no spaces, all one word. Players should be given at least one of the subtypes; otherwise, they will just see an empty chest when they try to choose a pet type. 