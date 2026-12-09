GitHub Discours de haine et discrimination - Documentation GitHub(function(){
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
4. Discours de haine et discrimination

[Site policy](/fr/site-policy)
----------

GitHub Discours de haine et discrimination
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Facceptable-use-policies%2Fgithub-hate-speech-and-discrimination.md)

GitHub ne tolère pas les discours qui attaquent ou encouragent la haine envers un individu ou un groupe de personnes sur la base de qui ils sont, y compris l'âge, la taille, la capacité, l'origine ethnique, l'identité et l'expression de genre, le niveau d'expérience, la nationalité, l'apparence personnelle, la race, la religion, l'identité sexuelle ou l'orientation sexuelle. Cela inclut :

* Se moquer, attaquer ou exclure une personne ou un groupe en raison de ses croyances ou des caractéristiques énumérées ci-dessus
* Afficher une affiliation ou une identification claire avec des [organisations terroristes ou extrémistes violentes connues](/fr/site-policy/acceptable-use-policies/github-terrorism-and-violent-extremism)
* Soutenir ou promouvoir des groupes haineux ou des théories du complot fondées sur la haine
* Partager des symboles ou des images synonymes de haine
* Utiliser des stéréotypes nuisibles, des insultes ou un discours déshumanisant
* Attaquer un individu en fonction de son sexe perçu
* Sifflement de chien ; ou utiliser un langage et/ou des symboles codés ou suggestifs pour promouvoir l'abus ou la haine

Bien que GitHub prenne au sérieux tous les cas d'abus et de harcèlement sur la plate-forme, nous nous engageons particulièrement à lutter contre les abus motivés par la haine lorsqu'ils affectent de manière disproportionnée les communautés qui ont toujours été ciblées par de tels abus. Notre objectif est de faire de GitHub un endroit où tous les individus se sentent les bienvenus et en sécurité.
