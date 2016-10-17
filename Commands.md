MyPlot has only one command: `/plot` or its alias `/p`. This is not a standalone command, but used to access the subcommands. For example, you access the help subcommand with `/p help`. A list of all the available subcommands is shown below. A lot of the subcommands require you to stand inside a plot.

Keep in mind that you must include `/p` or `/plot` at the beginning when running one of the subcommands listed below.
***

Subcommand | Description |
--------|-------------|
help [page]|View all the available subcommands and its description
generate \<name>|Generate a new plot world
claim [name]|Claim the plot you are standing on, with an optional name
auto|Teleport to the next free plot in the world closest to the center
info|View information about the plot you are standing on
name \<name>|Set or change the name of your plot
home \[number]|Teleport to your plot, with an optional number if you have multiple
homes|Show all the plots you own
addhelper \<player>|Give a player permissions to edit your plot
removehelper <player>|Revoke a player's permission from editing your plot
deny \<player>|Deny a player access to enter your plot
undeny \<player>|Allow denied player to enter your plot
clear|Clear your plot. This will reset all the blocks
dispose|Dispose your plot. The plot will be free for anyone to claim
reset|Clears the plot and opens it up for claiming
give \<name>|Give your plot to somebody else
biome \<biome>|Change the biome of the plot
biomes|Lists all available biomes
warp \<x;z>|Teleport to a plot
private|Only allows you and your helpers to enter your plot. All others will not be allowed to enter
public|Allows everyone to enter your plot
update|Checks for plugin updates
done|marks the plugin as completed
list|lists all plots owned by player