Appel et rétablissement de GitHub - Documentation GitHub(function(){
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
4. Appel et rétablissement de GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Appel et rétablissement de GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Facceptable-use-policies%2Fgithub-appeal-and-reinstatement.md)

Dans cet article
----------

* [Appel et rétablissement](#appeal-and-reinstatement)

* [Que sont les appels et les réintégrations ?](#what-are-appeals-and-reinstatements)

* [Fonctionnement du processus](#how-this-works)

* [Transparence](#transparency)

[Appel et rétablissement](#appeal-and-reinstatement)
----------

Bien que la majorité des interactions entre les membres des communautés GitHub et npm soient conformes à nos Règles de Bon Usage, à notre Charte de la Communauté et aux conditions Open-Source, des violations de ces politiques se produisent parfois. Lorsqu'ils le font, le personnel de GitHub peut avoir besoin de prendre des mesures d'application pour remédier aux violations. Toutefois, nous comprenons que parfois nous pourrions faire des erreurs. Dans certains cas, il peut y avoir une base pour annuler une action de modération prise (ou pas prise) par le personnel de GitHub. Pour garantir que nos stratégies et résultats sont appliqués uniformément, GitHub fournit un processus interne de traitement des plaintes où les utilisateurs peuvent soumettre des demandes de rétablissement ou fournir des informations supplémentaires pour appeler une décision de modération.

[Que sont les appels et les réintégrations ?](#what-are-appeals-and-reinstatements)
----------

Les appels et les rétablissements peuvent se produire par rapport aux décisions de bloquer le contenu pour empêcher sa publication ou de désactiver ou de limiter l’accès au contenu ou à un compte, y compris les décisions qui s’y rapportent ou non :

* Supprimer, désactiver l’accès ou restreindre la visibilité du contenu
* Suspendre ou arrêter l’accès à un compte
* Suspendre ou arrêter l’accès au service, dans son intégralité ou en partie
* Suspendre, arrêter ou restreindre la possibilité de monétiser le contenu
* Bloquer la publication du contenu sur npm

Une « Réintégration » est lorsqu’un utilisateur souhaite retrouver l'accès à son compte ou à son contenu et est prêt à effectuer toutes les modifications nécessaires pour remédier à la violation et accepte de ne pas violer nos conditions à l'avenir.

Un « Appel » est lorsqu’un utilisateur conteste qu'une violation a eu lieu et peut fournir des informations supplémentaires pour montrer qu'une décision différente aurait dû être prise.

[Fonctionnement du processus](#how-this-works)
----------

Si vous souhaitez être réintégré ou faire appel d’une mesure coercitive sur GitHub ou npm, veuillez remplir le formulaire en vigueur :

* [Formulaire d’appel et de réintégration sur GitHub](https://support.github.com/contact/reinstatement)
* [Formulaire d’appel et de réintégration sur npm](https://support.github.com/support/contact/product-selection/reinstatement-requests/npm-reinstatement-request)

Si vous ne pouvez pas vous connecter à votre compte GitHub, reportez-vous à la rubrique [Impossible de se connecter](https://support.github.com/contact/cannot_sign_in) pour contacter le support GitHub. Après avoir vérifié votre courrier électronique, vous pouvez accéder aux formulaires d’appel et de réintégration.

Sur GitHub, vous pouvez souhaiter une réintégration ou appeler une décision de modération pendant jusqu’à six mois après la décision. GitHub peut, à sa discrétion, refuser de tenir compte des requêtes soumises plus de six mois après la décision.

Le personnel de GitHub examinera les informations fournies dans le formulaire pour déterminer s'il y a suffisamment d'informations pour justifier la réintégration ou l'octroi d'un appel.

### [Réintégrations](#reinstatements) ###

Lorsqu'un utilisateur peut accepter de se conformer à nos politiques d'utilisation acceptable à l'avenir et a apporté les modifications nécessaires pour remédier aux violations, nous pouvons choisir de rétablir son compte ou son contenu en fonction des circonstances et de la gravité de la violation initiale.

Toutes les demandes de réintégration légitimes seront examinées initialement par le personnel de GitHub et recevront une réponse par une décision.

### [Appels](#appeals) ###

Lorsqu'un utilisateur cherche à contester une décision, il peut utiliser le formulaire pour expliquer sa base de contestation de la décision et pour fournir toute information supplémentaire concernant la violation alléguée qui, selon lui, aurait dû conduire à une décision différente.

Si les informations fournies démontrent qu'une conclusion différente aurait dû être tirée, nous pouvons être en mesure d'accorder un appel. GitHub annulera ou modifiera sa décision lorsque l’appel contient des motifs suffisants pour nous permettre de déterminer que (i) notre décision d’agir ou de ne pas agir a été erronée ; (ii) que le contenu ou la conduite n’était pas illégal et non incompatible avec nos conditions ; ou (iii) que le contenu ou la conduite justifie une moindre gravité d’action que la mesure prise.

Toutes les décisions en matière d’appel sont prises par les humains et non par des moyens automatisés. Si l'examinateur du personnel de GitHub qui examine l’appel est la même personne qui a pris la décision initiale et que ce membre du personnel estime que sa conclusion initiale était correcte (et serait donc enclin à rejeter l'appel), un autre membre du personnel de GitHub examinera l'appel de manière indépendante.

Tous les appels légitimes seront répondus par une décision finale.

[Transparence](#transparency)
----------

Nous suivons les appels et les réintégrations dans notre [Centre de transparence](https://transparencycenter.github.com/appeals/).

### [Droits juridiques](#legal-rights) ###

Si vous pensez qu’une décision finale prise en appel est toujours incorrecte, vous pouvez, dans certaines circonstances, avoir des droits supplémentaires pour demander l’examen de la décision en vertu de votre loi locale. Par exemple, si vous êtes situé dans l’Union européenne, il peut être possible d’accéder à un processus de règlement des différends hors tribunal en vertu de la [Loi sur les services numériques](https://eur-lex.europa.eu/eli/reg/2022/2065/oj#d1e2819-1-1). Ce processus reflète l’engagement de GitHub envers les droits de l’homme reconnus à l’échelle internationale dans les Principes directeurs des Nations Unies sur les droits de l’homme et les affaires (PNU), la protection de la vie privée et l’expression libre.
