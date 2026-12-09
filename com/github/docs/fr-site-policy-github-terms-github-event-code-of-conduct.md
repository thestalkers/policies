Code de conduite des événements GitHub - Documentation GitHub(function(){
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
3. [Conditions GitHub](/fr/site-policy/github-terms)
4. Code de conduite des événements GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Code de conduite des événements GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-event-code-of-conduct)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-event-code-of-conduct.md)

Dans cet article
----------

* [Code de Conduite](#code-of-conduct)

* [Signaler un incident](#reporting-an-incident)

* [Avoir](#credit)

[Code de Conduite](#code-of-conduct)
----------

En assistant à un événement GitHub, y compris l’un des événements ou activités organisés par GitHub en association avec l’événement GitHub (collectivement l’« événement »), vous déclarez que vous avez lu, compris et accepté l’événement GitHub suivant, Code de conduite (ci-après « Code de conduite »). Ce Code de conduite s’applique à toutes les personnes présentes, haut-parleurs, exposants, commanditaires, organisateurs, employés et bénévoles (collectivement « Participants à l’événement ») présents à l’événement.

GitHub valorise la présence de tous les Participants à l’événement et vise à créer un événement où tous les Participants à l’événement vivent une expérience agréable et enrichissante. En conséquence, il est attendu que tous les Participants à l’événement fassent preuve de respect et de courtoisie envers les autres Participants à l’événement et ce tout au long de cet événement.

GitHub s’engage à offrir une expérience positive et sans harcèlement pour tous, indépendamment de l’âge, du sexe, de l’identité et de l’expression de genre, de l’orientation sexuelle, du handicap, de l’apparence personnelle, de la taille, de l’origine ethnique, de la race, de la religion, de la nationalité ou du niveau d’expérience.

Nous ne tolérons pas le harcèlement des Participants à l’événement, sous quelque forme que ce soit, et nous ne tolérons aucun comportement qui amènerait raisonnablement un Participant à l’événement à se sentir en danger, en insécurité ou effrayé pour son bien-être physique ou émotionnel. Toute communication et tout comportement doivent être adaptés à un cadre professionnel comprenant des personnes d’horizons différents.

Voici des exemples de comportements encouragés qui contribuent à un environnement positif :

* Utiliser un langage accueillant et inclusif
* Être respectueux des points de vue et des expériences différents
* Accepter avec grâce les critiques constructives
* Se concentrer sur ce qui est le mieux pour tout le monde lors de l’événement
* Faire preuve d’empathie envers les autres et les Participants à l’événement

Un comportement inacceptable comprend, mais n’est pas limité à ce qui suit :

* Utilisation d’une language ou d’une image sexualisée
* Contacts physiques inappropriés, attention ou avances sexuelles
* Commentaires ou comportements dérengeants, insultants ou désobligeants
* Attaques personnelles ou politiques envers les Participants à l’événement
* Interruption prolongée des discussions ou d’autres événements ou activités organisés par GitHub en association avec l’événement
* Intimidation, traque, suivi ou harcèlement des Participants à l’événement
* Photographie ou enregistrement des Participants à l’événement sans leur consentement
* Harcèlement de toute nature, même de manière plaisante ou ironique
* Conduite qui pourrait raisonnablement être considérée comme inappropriée dans un cadre professionnel

Chaque Participant à l’événement est entièrement responsable de ses propres actions.

Merci de contribuer à en faire un espace accueillant et convivial pour tous.

[Signaler un incident](#reporting-an-incident)
----------

Si vous êtes harcelé, si vous remarquez que quelqu’un d’autre est harcelé, si vous avez d’autres préoccupations ou si vous pensez qu’un Participant à l’événement n’agit pas d’une manière conforme à ce Code de conduite, veuillez prendre contact directement avec un responsable sécurité de lieu de l’événement ou un employé GitHub pour obtenir de l’aide urgente. Vous pouvez aussi nous envoyer un e-mail à [events@github.com](mailto:events@github.com) pour toute question non urgente. Pour les situations mettant votre vie en danger, veuillez composer immédiatement le 911.

Les employés de GitHub se feront un plaisir d’aider les Participants à l’événement à contacter les agents de sécurité ou les forces de l’ordre locales, à les escorter jusqu’à un lieu sûr ou à aider les personnes victimes de harcèlement à se sentir en sécurité pendant toute la durée de la conférence.

[Avoir](#credit)
----------

Certaines parties de ce Code de Conduite sont basées sur l’exemple de politique anti-harcèlement du wiki Geek Feminism, créé par l’Ada Initiative et d’autres volontaires, sous licence Creative Commons Zero.
