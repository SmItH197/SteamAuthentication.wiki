####In order to convert the unix timestamp from its unix time to your local time you need to add the following code where you would like to convert it:      
#####**For Last log Off:**       

`<?php`  
`$timestamp=$steamprofile['lastlogoff'];`   
`echo date("Y-m-d\TH:i:s\Z", $timestamp);`      
`?>`    
       
#####**For When profile Was Created:**       
`<?php`  
`$timestamp=$steamprofile['timecreated'];`   
`echo date("Y-m-d\TH:i:s\Z", $timestamp);`      
`?>`

######Tips and Tricks:        
* Place gm in front of date to get the GMT date/time