CLASS
`
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.command.PluginCommand;
import org.bukkit.entity.Player;

import net.alefax.server.main.Plugin;
import net.alefax.server.utils.L;
import net.md_5.bungee.api.ChatColor;

public abstract class Input implements CommandExecutor
{
	
	private Plugin plugin;
	private PluginCommand command;
	private boolean console;
	
	public Input(Plugin plugin, String command, boolean console)
	{		
		this.plugin = plugin;
		this.command = plugin.getCommand(command);
		this.console = console;
		
		this.command.setExecutor(this);
	}
	
	public abstract void execute(CommandSender sender, String[] args);
	
    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) 
    {
    	if(! sender.hasPermission(command.getPermission()))
    	{
    	    sender.sendMessage(L.NO_PERMISSION);
            return true;
    	}

    	if(! console && ! (sender instanceof Player))
    	{
            sender.sendMessage(L.ONLY_PLAYER_CAN_DO_IT);
            return true;
        }
        
        execute(sender, args);
        
        return true;
    }
    
    public String getUsage()
    {
    	return ChatColor.RED + "Utilisation : " + command.getUsage();
    }
    
    public String getDescription(ChatColor col)
    {
    	return col + "" + command.getName() + " : " + command.getDescription();
    }
	
	public Plugin getPlugin()
	{
		return plugin;
	}

}
`
