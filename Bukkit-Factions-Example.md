```java
import me.anjoismysign.skeramidcommands.command.Command;
import me.anjoismysign.skeramidcommands.command.CommandBuilder;
import me.anjoismysign.skeramidcommands.commandtarget.BukkitCommandTarget;
import me.anjoismysign.skeramidcommands.commandtarget.LogicCommandParameters;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;

public class FactionsCommands extends JavaPlugin {

    @Override
    public void onEnable() {
        Command command = CommandBuilder
                .of("factions")
                .permission("factions")
                .build();
        Command points = command.child("points"); // requires "factions.points" permission to run the command.
        points.onExecute((messenger, args) -> messenger.sendMessage("Factions points"));
        points.child("info").onExecute((messenger, args) -> messenger.sendMessage("Factions points info"));
        Command test = command.child("test"); // requires "factions.test" permission to run the command
        test.setParameters(BukkitCommandTarget.ONLINE_PLAYERS(),
                LogicCommandParameters.INTEGER());
        test.onExecute((messenger, args) -> {
            Player player = BukkitCommandTarget.ONLINE_PLAYERS().parse(args[0]);
            if (player == null)
                return;
            Integer number = LogicCommandParameters.INTEGER().parse(args[1]);
            if (number == null)
                return;
            messenger.sendMessage(player.getName() + "[" + number + "]");
            //sends "benaranjo[2024]" since I typed "/factions test benaranjo 2024" and benaranjo was online.
        });
    }
}
```