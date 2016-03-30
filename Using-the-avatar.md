## **This will show you how to display a logged in users avatar!**

###### **This assumes you have installed it correctly**

#### 1. to get a users avatar URL use on of the following:

`  $steamprofile['avatar'] //Displays the avatar with the dimensions: 32x32px`         

  `$steamprofile['avatarmedium'] //Displays the avatar with the dimensions: 64x64px`       
     
  `$steamprofile['avatarfull'] //Displays the avatar with the dimensions: 184x184px`



#### 2. Now to display it as an image you can use something like the following: '''

 `echo '<img src="'.$steamprofile['avatar'].'" title="" alt="" />';     `
      
 `echo '<img src="'.$steamprofile['avatarmedium'].'" title="" alt="" />';        `
       
 `echo '<img src="'.$steamprofile['avatarfull'].'" title="" alt="" />';      `