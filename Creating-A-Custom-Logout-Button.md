Edit [Line 7 in 'steamauth.php'](https://github.com/SmItH197/SteamAuthentication/blob/master/steamauth/steamauth.php#L7)

You just have to create a link or button that directs the user to `?logout`.

Examples:

```html
<a href="?logout">Log out</a>
```

```html
<form action="" method="GET"><button type="submit" name="logout">Log out</button></form>
```

then to call the logout button on your page using php all you need is `logoutbutton();`

check out the [`demo.php`](https://github.com/SmItH197/SteamAuthentication/blob/master/demo.php#L46)/[`example.php`](https://github.com/SmItH197/SteamAuthentication/blob/master/example.php#L25) files to see it in action

EDIT: i've added templates for you to make your own buttons:

https://mega.nz/#!ZB9GTSZD!xHdMV31ko5ovzcLAAPIw7vLBW8j5hJB76J3-BSAQdlM