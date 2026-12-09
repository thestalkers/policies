GitHub Menaces de violence et contenu gratuitement violent - Documentation GitHub(function(){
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
4. Menaces de Violence et Contenu de Violence gratuite

[Site policy](/fr/site-policy)
----------

GitHub Menaces de violence et contenu gratuitement violent
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Facceptable-use-policies%2Fgithub-threats-of-violence-and-gratuitously-violent-content.md)

Vous ne pouvez pas utiliser GitHub pour organiser, promouvoir, encourager, menacer ou inciter à des actes de violence. Vous ne pouvez pas publier de contenu qui représente ou glorifie la violence ou les atteintes physiques contre des êtres humains ou des animaux. Cela inclut :

* Menacer une autre personne ou un groupe d'abus, de préjudice, de violence sexuelle ou de mort
* Publier du texte, des images ou du contenu audio glorifiant ou contenant une représentation graphique de la violence envers soi-même, une autre personne, un groupe ou un animal
* Encourager une autre personne à s'automutiler

Nous n'autorisons pas la publication de contenu violent sans discrimination ou d'une manière difficile à éviter pour les autres utilisateurs, comme un avatar de profil ou un commentaire sur un problème. Cependant, nous comprenons qu'il peut y avoir des raisons légitimes de publier du contenu violent, par exemple à des fins éducatives ou documentaires, des œuvres créatives ou des représentations d'événements historiques. Dans ces cas, un avertissement clair ou une clause de non-responsabilité peut aider les utilisateurs à prendre une décision éclairée quant à savoir s'ils souhaitent ou non interagir avec un tel contenu. Néanmoins, GitHub peut décider de limiter la visibilité de ce contenu à ceux qui choisissent de s'y inscrire.
