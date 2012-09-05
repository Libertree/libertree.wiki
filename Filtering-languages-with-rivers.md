Assuming you are only interested in English posts, here are some river examples for filtering Spanish and German from your rivers:

Name: English    
Query: `the be to of and that have it not on he as you do at this but his by from they we say her she or my one all would their there what up out if`

Name: Spanish    
Query: `dos tiempo había mismo que otro sus años día tiene cada hasta siempre desde hacer los este te donde se porque eso esa muy fue nada todo todos hace las cuando puede qué han entonces por pues decir así bueno una sobre otra está vez esto también después para esta sólo su él mundo sí ahora tanto como entre uno otros más ser parte menos era ese va pero mi vida poco`

Name: German    
Query: `der das und sein ein zu haben ich verden sie nicht mit es sich auch auf für dass können als ihr ja wie bei oder wir ader dann noch nach`

Name: German without English    
Query: `+:river "German" -:river "English"`

Name: Spanish without English    
Query: `+:river "Spanish" -:river "English"`

Then add this to your home river:

`-:river "German without English" -:river "Spanish without English"`