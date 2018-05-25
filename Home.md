Welcome to the Garry-s-Mod-RCON-PHP-Library wiki!

Usage:
`
$server = "80.149.2.5:27015";
 	
$rcon = "changeme";
 	
$cmd = "status";
 	
include_once('hl2.class.php');
 	
$srcds = new srcds();
 	
$ip  = strtok($server, ':');
 	
$port  = strtok(':');
 	
$buff = $srcds->srcds_rcmd ( $ip, $port, $rcon, $cmd );
 	
echo $buff;
`

Please don't forget to change the rcon password in $rcon = "changeme", and change the IP address in $server, then enter the desired command in $cmd and collect the answer of the server in $buff you can echo it to the page.

If you need any help please contact me at support@pingless.co.il