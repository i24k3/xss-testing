
# Introduction.
so i got this crazy idea how about i create a music player which runs in the github readme. Like there is some input button you put the input characters and it plays music which it generate form the code ofcourse; But sadly at that point i didn't know github readme sanitizes the scripts (javascript to be spicific).

> Well what would a mortal do in such situation other than thinking of hacking his way into github (xss - cross site scripting). [if you are still with me I FAILED to do shi\*]

 * what was i expecting to happen?

 I just wanted a way to run javascript as its a browser environment. so i started with messing with markdown, html, org files what not. I even tried to use the github raw files maybe i can fetch that. but nothing seemed to worked.

## initial hypothesis.
At first i had the idea that markdown supports images (html image tag) so i went with that onerror attribute which lets javascript execution or fetching of new resources. starting point was that and rest followed on how to obtain the file where to store the file, can the file point to the file in the github. how its stored all these questions which stacked over time. 

## next plan.
github pages, if they can be hosted thre must be a way to set a iframe preview of them for that i tried the raw html but it wasn't getting rendered. (Technically i did learn how to set up github sites. never had done that beofre). followed by i was curious to see that it can access the json file which i set in the same repo. My thinking was if i could atleast run an iframed version of the page i can then use the var keword or some other way to see if the varaible scope can be pushed global. Furthermore i was technically going the direction of passing named function. But sadly i never reached that point.


## what i learnt 
> well as the saying goes, heaven will never seal all of your paths as long as i want to walk there will be always be a road for me to step on.
1. i am not that cracked yet.
2. html/markdown sanitation is a pain if you are building one renderer.
3. CSP - content security policy (first time seeing this, so far all i have gotten is corse policy) i caught a new pokemon batman.
4. Github pages, for me to exploit from now on. I will now try to see what i can do there.

```txt
Any way have fun its a silly experiment and it was hard to write on the githubs text console or what ever its called.
It would had been much much better experience if there were vim or emacs bindings - oh the wars question,
 i use both  (vanilla bindings).
```

## experiments and attempts
### 1. Markdown and HTML
- Tried embedding HTML elements.
- Tested image event handlers.
- Experimented with onerror and onload.

### 2. External JavaScript
- Tried dynamically creating script elements.
- Experimented with loading JavaScript from repository files.
- Encountered syntax and execution-context issues.

### 3. GitHub Pages
- Set up my first GitHub Pages deployment.
- Tested standalone HTML execution.
- Investigated iframe embedding.

### 4. JSON retrieval
- Created data.json.
- Used fetch() to retrieve it.
- Encountered malformed JSON.
- Eventually retrieved the data successfully.
