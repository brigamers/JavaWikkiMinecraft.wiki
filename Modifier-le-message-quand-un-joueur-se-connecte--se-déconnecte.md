Voici le code pour changer cela !

`import org.bukkit.ChatColor;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;

public class MsgDeConnection
  implements Listener
{
  public MsgDeConnection(JoinOnDisconnect joinOnDisconnect) {}
  
  @EventHandler(priority=EventPriority.LOWEST)
  private void onPlayerJoin(PlayerJoinEvent e) {
  
	  e.setJoinMessage(ChatColor.GREEN + "[JoinOnDisconnect] " +  e.getPlayer().getName() + " " + JoinOnDisconnect.loginMessage);
  }
}
`
et 
`import org.bukkit.ChatColor;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerQuitEvent;

public class MsgDeDeconnection
  implements Listener
{
  public MsgDeDeconnection(JoinOnDisconnect joinOnDisconnect) {}
  
  @EventHandler(priority=EventPriority.LOWEST)
  private void onPlayerQuit(PlayerQuitEvent e)
  {
    e.setQuitMessage(ChatColor.GREEN + "[JoinOnDisconnect] " +  e.getPlayer().getName() + " " + JoinOnDisconnect.DisconnectMessage);
  }
}
`
