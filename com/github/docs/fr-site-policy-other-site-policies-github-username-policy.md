Politique de nom d'utilisateur GitHub - Documentation GitHub(function(){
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
3. [Autres politiques du site](/fr/site-policy/other-site-policies)
4. Politique de nom d'utilisateur GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Politique de nom d'utilisateur GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/other-site-policies/github-username-policy)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

Dans cet article
----------

* [Que faire si le nom d'utilisateur que je veux est déjà pris ?](#what-if-the-username-i-want-is-already-taken)

* [Politique relative aux marques](#trademark-policy)

* [Politique de squattage de nom](#name-squatting-policy)

Les noms de compte GitHub sont disponibles selon le principe du premier arrivé, premier servi, et sont destinés à une utilisation immédiate et active.

[Que faire si le nom d'utilisateur que je veux est déjà pris ?](#what-if-the-username-i-want-is-already-taken)
----------

Gardez à l'esprit que toutes les activités sur GitHub ne sont pas visibles publiquement ; les comptes sans activité visible peuvent être en cours d'utilisation active.

Nous n’acceptons pas les demandes de publication, de transfert ou de récupération des noms d’utilisateur sur le simple constat qu’ils semblent inactifs ou non utilisés. Si le nom d’utilisateur souhaité a déjà été revendiqué, vous devez sélectionner un autre nom disponible, sauf si vous soumettez une plainte concernant une marque commerciale comme décrit ci-dessous.

Si le nom d'utilisateur que vous souhaitez a déjà été revendiqué, envisagez d'autres noms ou des variantes uniques. L'utilisation d'un numéro, d'un trait d'union ou d'une orthographe alternative peut vous aider à identifier un nom d'utilisateur souhaitable encore disponible.

[Politique relative aux marques](#trademark-policy)
----------

Si vous pensez que le compte d’une personne enfreint vos droits en matière de marques commerciales, vous trouverez plus d’informations sur la manière de déposer une plainte pour ce problème sur notre page [Politique de marque GitHub](/fr/site-policy/content-removal-policies/github-trademark-policy). Les plaintes relatives aux marques commerciales valides sont les seules demandes que nous examinerons dans le cadre dְ’une éventuelle publication d’un nom d’utilisateur déjà revendiqué.

[Politique de squattage de nom](#name-squatting-policy)
----------

GitHub interdit le squattage de noms de compte, et les noms de compte ne peuvent pas être réservés ou détenus de manière inactive pour une utilisation future. Les comptes qui enfreignent cette politique de squattage de nom peuvent être supprimés ou renommés sans préavis. Les tentatives de vente, d'achat ou de sollicitation d'autres formes de paiement en échange de noms de compte sont interdites et peuvent entraîner la suspension permanente du compte.
