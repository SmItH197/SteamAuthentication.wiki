Hey, this is my first wiki entry so sorry for anything^^ :)

Firstly open _steamauth.php_ in the _steamauth_ directory with your favorite editor (i suggest notepad++ if you don't have a better one)!

Then change `header('Location: '.$_SERVER['REQUEST_URI']);` to `header('Location: <the page you would like to go>');`

And then only in the file/page where you redirect just add another `header()` statement!

Hope I helped! :)

:+1: BigSeeProduction