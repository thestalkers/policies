Contenu sexuellement obscène de GitHub - Documentation GitHub(function(){
var MODES=["auto","light","dark"],THEMES=["light","dark","dark\_dimmed","dark\_high\_contrast"],D={"colorMode":"auto","lightTheme":"light","darkTheme":"dark"};
var css=D;
try{
var m=document.cookie.match(new RegExp('(?:^|; )'+"color\_mode"+'=([^;]\*)'));
if(m){
var p=JSON.parse(decodeURIComponent(m[1]));
var fMode=function(x){return MODES.indexOf(x)\>-1?x:null;};
var fTheme=function(t){if(!t)return null;if(THEMES.indexOf(t.name)\>-1)return t.name;if(THEMES.indexOf(t.color\_mode)\>-1)return t.color\_mode;return null;};
css={colorMode:fMode(p.color\_mode)||D.colorMode,lightTheme:fTheme(p.light\_theme)||D.lightTheme,darkTheme:fTheme(p.dark\_theme)||D.darkTheme};
}
}catch(e){}
try{
var h=document.documentElement;
var q=window.matchMedia?window.matchMedia('(prefers-color-scheme: dark)'):null;
var apply=function(){
var night=css.colorMode==='auto'?!!(q&&q.matches):css.colorMode==='dark';
var theme=night?css.darkTheme:css.lightTheme;
var mode=theme.indexOf('dark')===0?'dark':'light';
h.setAttribute('data-color-mode',mode);
h.setAttribute('data-'+mode+'-theme',theme);
};
h.setAttribute('data-color-mode-preference',css.colorMode);
h.setAttribute('data-light-theme',css.lightTheme);
h.setAttribute('data-dark-theme',css.darkTheme);
apply();
if(css.colorMode==='auto'&&q){
if(q.addEventListener)q.addEventListener('change',apply);
else if(q.addListener)q.addListener(apply);
}
}catch(e){}
})();

[Skip to main content](#main-content)

[Skip to content](#main-content)

Réduire la barre latérale

Développer la barre latérale

1. [Accueil](/fr)
2. [Politique du site](/fr/site-policy)
3. [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies)
4. Contenu sexuellement obscène

[Site policy](/fr/site-policy)
----------

Contenu sexuellement obscène de GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

Nous ne tolérons aucun contenu associé à l'exploitation ou à l'abus sexuel d'une autre personne, y compris lorsqu'il s'agit de [mineurs](/fr/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse). Nous n'autorisons pas le contenu à thème sexuel ou suggestif qui n'a que peu ou pas d'autre but que de solliciter une réponse érotique ou choquante, en particulier lorsque ce contenu est amplifié par son placement dans des profils ou d'autres contextes sociaux. Cela inclut :

* Contenu pornographique
* Images intimes non consensuelles
* Représentations graphiques d'actes sexuels, y compris des photographies, des vidéos, des animations, des dessins, des images générées par ordinateur ou du contenu textuel

Nous reconnaissons que la nudité ou le contenu lié à la sexualité ne sont pas tous obscènes. Nous pouvons autoriser les représentations visuelles et/ou textuelles dans des contextes artistiques, éducatifs, historiques ou journalistiques, ou en rapport avec la défense des victimes. Dans certains cas, une clause de non-responsabilité peut aider à communiquer le contexte du projet. Cependant, veuillez comprendre que nous pouvons choisir de limiter le contenu en donnant aux utilisateurs la possibilité de s'inscrire avant de visionner.
