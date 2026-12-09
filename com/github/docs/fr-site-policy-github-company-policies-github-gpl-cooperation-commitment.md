Engagement de coopération GitHub GPL - Documentation GitHub(function(){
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
3. [Politiques de l'entreprise GitHub](/fr/site-policy/github-company-policies)
4. Engagement de coopération GitHub GPL

[Site policy](/fr/site-policy)
----------

Engagement de coopération GitHub GPL
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-company-policies/github-gpl-cooperation-commitment)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gpl-cooperation-commitment.md)

Cet engagement concerne les contributions de GitHub à Git, au noyau Linux et à d'autres programmes sous licences couvertes (faites défiler jusqu'à la fin pour les définitions).

Nous avons basé notre déclaration sur le [modèle](https://github.com/gplcc/gplcc/blob/master/Company/GPL%20Cooperation%20Commitment-Company-Template.md) pour les entreprises. Consultez le [site de l'engagement de coopération à la GPL](https://gplcc.github.io/gplcc/) pour savoir comment d'autres entreprises, individus et projets peuvent adopter cet engagement.

[Notre engagement](#our-commitment)
----------

Avant de déposer ou de poursuivre toute procédure judiciaire ou réclamation (autre qu'une action défensive) découlant de la résiliation d'une licence couverte, GitHub s'engage à étendre à la personne ou à l'entité ("vous ») accusée d'avoir enfreint la licence couverte les dispositions suivantes concernant guérison et rétablissement, tiré de la version 3 de la GPL. Tel qu'il est utilisé ici, le terme « cette licence » fait référence à la licence couverte spécifique qui est appliquée.

Cependant, si vous cessez toute violation de cette licence, votre licence d'un détenteur de droits d'auteur particulier est rétablie (a) provisoirement, à moins que et jusqu'à ce que le détenteur des droits d'auteur résilie explicitement et définitivement votre licence, et (b) de façon permanente, si le détenteur des droits d'auteur échoue pour vous informer de la violation par des moyens raisonnables avant 60 jours après la cessation.

De plus, votre licence d'un détenteur de droit d'auteur particulier est rétablie de façon permanente si le détenteur du droit d'auteur vous informe de la violation par des moyens raisonnables, c'est la première fois que vous recevez un avis de violation de cette licence (pour tout travail) de ce détenteur du droit d'auteur, et vous corrigez la violation dans les 30 jours suivant la réception de l'avis.

GitHub entend que cet engagement soit irrévocable, contraignant et opposable à GitHub et aux cessionnaires ou successeurs des droits d'auteur de GitHub.

GitHub peut modifier cet engagement en publiant une nouvelle édition sur cette page ou un emplacement successeur.

Définitions

« Licence couverte » désigne la Licence publique générale GNU, version 2 (GPLv2), la Licence publique générale limitée GNU, version 2.1 (LGPLv2.1) ou la Licence publique générale de bibliothèque GNU, version 2 (LGPLv2), toutes telles que publiées par la Fondation du logiciel libre.

« Action défensive » désigne une procédure judiciaire ou une réclamation que GitHub intente contre vous en réponse à une procédure ou réclamation antérieure initiée par vous ou votre affilié.

« GitHub » désigne GitHub, Inc. et ses filiales.

Ce travail est disponible sous une licence internationale Creative Commons Attribution-ShareAlike 4.0.
