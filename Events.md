## Types of events
Every command that have a argument for home, for example /sethome **(Home)**, will have 2 events:
### **PreEvent:**
The PreEvent usually is called exactly when the command/actions is executed.
### **Event:**
The Event usually is called after the code reachs something it may be usefull to y'all, like in /home when the argument (Home) is passed, so in the event you can do event.getHome();

## Example
Heres an example code of a event when a player executes the /sethome command (PreExecuteEvent):
```
package me.leonardo.zhomes.api.examples;

import me.leonardo.zhomes.api.events.PreExecuteSethomeCommandEvent;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class ExampleEvent implements Listener {

    @EventHandler
    public void onPreExecuteSethomeCommandEvent(PreExecuteSethomeCommandEvent event) {
        Player player = event.getPlayer();
        // Do stuff
    }

}

```

And here is an example code of a event when a player executes the /sethome (Home) command (ExecuteEvent):
```
package me.leonardo.zhomes.api.examples;

import me.leonardo.zhomes.api.events.ExecuteSethomeCommandEvent;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class ExampleEvent implements Listener {

    @EventHandler
    public void onExecuteSethomeCommandEvent(ExecuteSethomeCommandEvent event) {
        Player player = event.getPlayer();
        String home = event.getHome();
        event.setHome("test");
        // Do stuff
    }

}

```
## List of events
### Here is a list of all of the events:
`PreExecuteSethomeCommandEvent` (Called when **/sethome** command is execute by a player)

`PreExecuteDelhomeCommandEvent`  (Called when **/delhome** command is execute by a player)

`PreExecuteHomeCommandEvent`  (Called when **/home** command is execute by a player)

`ExecuteSethomeCommandEvent` (Called when **/sethome (Home)** command is execute by a player)

`ExecuteDelhomeCommandEvent` (Called when **/delhome (Home)** command is execute by a player)

`ExecuteHomeCommandEvent` (Called when **/home (Home)** command is execute by a player)

`ExecuteHomesCommandEvent` (Called when **/homes** command is execute by a player)

`ExecuteZhomesCommandEvent` (Called when **/zhomes** command is execute by a player)

`TeleportToHomeEvent` (Called when a player is teleported to a home)