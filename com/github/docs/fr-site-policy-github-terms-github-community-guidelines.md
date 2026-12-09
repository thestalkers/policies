Directives de la communauté GitHub - Documentation GitHub(function(){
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
4. Directives de la communauté GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Directives de la communauté GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-community-guidelines)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-community-guidelines.md)

Dans cet article
----------

* [Maintenir une communauté forte](#maintaining-a-strong-community)

* [Que faire si quelque chose ou quelqu'un vous offense ?](#what-if-something-or-someone-offends-you)

* [Que se passe-t-il si quelqu'un enfreint les politiques de GitHub ?](#what-happens-if-someone-violates-githubs-policies)

* [Appel et rétablissement](#appeal-and-reinstatement)

* [Mentions légales](#legal-notices)

Des millions de développeurs à travers le monde hébergent des millions de projets, à la fois open source et fermés, sur GitHub. Nous avons la chance de pouvoir jouer un rôle dans la collaboration quotidienne au sein de la communauté des développeurs, une responsabilité que nous ne prenons pas à la légère. Ensemble, nous avons tous la formidable opportunité d'en faire une communauté dont nous pouvons être fiers.

Notre base d'utilisateurs diversifiée apporte des perspectives, des idées et des expériences différentes, allant des personnes qui ont créé leur premier projet « Hello World » la semaine dernière aux développeurs de logiciels les plus connus au monde. Nous nous engageons à faire de GitHub un environnement qui accueille toutes les différentes voix et perspectives que notre communauté a à offrir, tout en maintenant un endroit sûr où les développeurs peuvent faire leur meilleur travail.

En décrivant ce que nous pensons être une [communauté sûre, accueillante et productive](https://opensource.guide/building-community/) sur GitHub, nous espérons vous aider à comprendre comment interagir et collaborer au mieux sur notre plateforme, conformément à nos [Conditions d’utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) et [Règles de bon usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies).

Nous encourageons les membres de notre communauté à communiquer clairement leurs attentes, à [modérer](#what-if-something-or-someone-offends-you) leurs projets lorsque cela est possible, et à [signaler](https://github.com/contact/report-abuse) tout contenu susceptible de violer nos [politiques](/fr/site-policy/github-terms/github-terms-of-service). Le personnel de GitHub enquêtera sur tout signalement de mauvaise utilisation et pourra modérer le contenu public sur notre site que nous déterminons comme étant en violation de nos Conditions d'utilisation du service.

[Maintenir une communauté forte](#maintaining-a-strong-community)
----------

L'objectif principal de la communauté GitHub est de collaborer sur des projets logiciels. Nous nous engageons à maintenir une communauté où les utilisateurs sont libres de s'exprimer et de contester les idées des autres, à la fois techniques et autres. En même temps, il est important que les utilisateurs restent respectueux et permettent aux autres de contribuer ouvertement. Afin de favoriser à la fois un environnement sûr et productif, nous encourageons les membres de notre communauté à consulter ces directives pour savoir comment ils interagissent sur notre plateforme. Ci-dessous, vous trouverez quelques suggestions sur la façon d'avoir des interactions réussies en tant que membre apprécié de la communauté GitHub.

* **Soyez accueillant et ouvert d’esprit** : de nouveaux utilisateurs rejoignent notre communauté chaque jour. Certains sont des développeurs bien établis, tandis que d'autres ne font que commencer. Soyez ouvert à d'autres idées et niveaux d'expérience. Faites de la place aux opinions autres que les vôtres et accueillez les nouveaux collaborateurs et ceux qui débutent.

* **Soyez respectueux** : travailler dans un environnement collaboratif signifie que des désaccords peuvent survenir. Mais n'oubliez pas de critiquer les idées, pas les gens. Partagez des critiques réfléchies et constructives et soyez courtois envers ceux avec qui vous interagissez. Si vous ne pouvez pas vous engager avec respect, envisagez de prendre du recul ou d'utiliser certains de nos outils de modération pour désamorcer une situation tendue.

* **Faites preuve d'empathie** : GitHub est une communauté mondiale composée de personnes issues d'horizons et de points de vue très divers, dont beaucoup peuvent ne pas être les vôtres. Essayez de vous mettre à la place des autres et de comprendre leurs sentiments avant de vous adresser à eux. Faites de votre mieux pour aider à faire de GitHub une communauté où les autres se sentent en sécurité pour apporter des contributions, participer à des discussions et partager différentes idées.

[Que faire si quelque chose ou quelqu'un vous offense ?](#what-if-something-or-someone-offends-you)
----------

Bien que certains désaccords puissent être résolus par une communication directe et respectueuse entre les membres de la communauté, nous comprenons que ce n'est pas toujours le cas. Nous encourageons notre communauté à contacter le support GitHub via le [portail de support GitHub](https://support.github.com/) lorsqu'elle croit que le contenu ou l'activité qu'elle a rencontré enfreint nos stratégies. Cependant, si vous rencontrez quelque chose ou quelqu'un sur le site que vous trouvez répréhensible, voici quelques façons dont GitHub vous permet d'agir :

* **Communiquez les attentes**. Les responsables peuvent définir des recommandations spécifiques à la communauté pour aider les utilisateurs à comprendre comment interagir avec leurs projets, par exemple, dans un fichier README d’un dépôt, un [fichier CONTRIBUTING](/fr/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors) ou un [code de conduite dédié](/fr/communities/setting-up-your-project-for-healthy-contributions/adding-a-code-of-conduct-to-your-project). Vous trouverez des informations supplémentaires sur la création de communautés sur la page [Communautés](/fr/communities).

* **Modérez les commentaires**. Les utilisateurs disposant de [privilèges d’accès en écriture](/fr/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) pour un dépôt peuvent [modifier, supprimer ou masquer les commentaires de quiconque](/fr/communities/moderating-comments-and-conversations/managing-disruptive-comments) sur les « commits », les « pull requests » et les « issues ». Toute personne disposant d'un accès en lecture à un référentiel peut afficher l'historique des modifications d'un commentaire. Les auteurs de commentaires et les personnes disposant d’un accès en écriture à un dépôt peuvent également supprimer les informations sensibles de l’[historique des modifications d’un commentaire](/fr/communities/moderating-comments-and-conversations/tracking-changes-in-a-comment). La modération de vos projets peut sembler être une lourde tâche si leur activité est importante, mais vous pouvez [ajouter des collaborateurs](/fr/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository#collaborator-access-for-a-repository-owned-by-a-personal-account) qui vous aideront à gérer votre communauté.

* **Verrouillez les conversations** . Si une discussion dans une « issue », une « pull request » ou une « commit » devient incontrôlable, hors sujet, ou viole le code de conduite de votre projet ou les politiques de GitHub, les propriétaires, les collaborateurs et toute autre personne ayant un accès en écriture peuvent verrouiller temporairement ou de façon permanente la conversation. Pour plus d’informations, consultez « [Verrouillage des conversations](/fr/communities/moderating-comments-and-conversations/locking-conversations) ».

* **Bloquer les utilisateurs** : si vous rencontrez un utilisateur spécifique avec lequel vous préférez ne pas interagir, vous pouvez [bloquer l’utilisateur de votre compte personnel](/fr/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-personal-account) ou [de votre organisation](/fr/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-organization).

* **Limitez les interactions**. Si votre projet public fait l’objet d’une attention indésirable, d’une attaque de trolls, de spam ou autre, vous avez la possibilité de définir des [limites d’interaction temporaires](/fr/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository) pour empêcher certains utilisateurs d’interagir avec votre dépôt. Vous pouvez même fixer des [limites de révision du code](https://github.blog/2021-11-01-github-keeps-getting-better-for-open-source-maintainers/#preventing-drive-by-pull-request-approvals-and-requested-changes) pour garantir la qualité des contributions à vos projets.

Bien que nous ayons à cœur de permettre aux responsables de modérer leurs propres projets, veuillez contacter contactez-nous via le [portail GitHub Support](https://support.github.com) si vous avez besoin d’une aide supplémentaire pour faire face à une situation.

[Que se passe-t-il si quelqu'un enfreint les politiques de GitHub ?](#what-happens-if-someone-violates-githubs-policies)
----------

Nous nous appuyons sur les rapports de la communauté, ainsi que sur une détection proactive, pour nous assurer que GitHub est une plate-forme sûre, accueillante et productive pour les développeurs de logiciels. Il existe une variété de facteurs que nous prenons en compte lorsque nous sommes informés d'un comportement ou d'un contenu non conforme aux politiques de GitHub. Cependant, notre approche d'application des politiques et de modération du contenu donne la priorité à notre vision d'être la maison de tous les développeurs. Ça signifie :

* Nous optimisons pour la collaboration de code. Nous reconnaissons que le code peut avoir plusieurs utilisations et nous distinguons la manière dont le code est utilisé sur la plateforme et les autres utilisations possibles. Nous réfléchissons également à la manière dont nos mesures d'application peuvent affecter un réseau potentiellement complexe d'interdépendances sur la plate-forme et visons à restreindre le moins possible de contenu légitime.

* Nous adoptons une approche centrée sur l'humain pour la modération de contenu et nous adaptons nos réponses pour répondre aux besoins d'une situation spécifique. Notre équipe mondiale examine les rapports que nous recevons au cas par cas, en tenant compte du contexte et des faits environnants, avant de prendre des mesures. Cela peut inclure la prise en compte du contenu potentiellement offensant publié d'une manière qui manque de contexte ou qui permet à d'autres utilisateurs de voir ou d'interagir facilement sans le savoir lors de l'utilisation de GitHub. Dans ces cas, nous pouvons privilégier la modération afin de protéger notre communauté.

* Nos décisions sont ancrées dans notre conviction fondamentale que servir une communauté interconnectée et favoriser le progrès humain grâce à la collaboration des développeurs nécessite un engagement envers la diversité, l'inclusion et l'appartenance.

Lorsque nous avons décidé qu'une action de modération est justifiée, voici quelques-unes des façons dont nous pouvons répondre :

* Suppression du contenu incriminé
* Bloquer ou désactiver le contenu incriminé
* Dégrader la visibilité du contenu incriminé
* Masquer un compte d'utilisateur ou une organisation à la vue du public
* Suspendre un compte d'utilisateur ou une organisation

[Appel et rétablissement](#appeal-and-reinstatement)
----------

Si votre contenu ou votre compte a été désactivé ou restreint et que vous souhaitez le rétablir ou faire appel, veuillez consulter notre [page Appel et réintégration](/fr/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) pour obtenir des informations sur la procédure et utiliser notre [formulaire d’appel et de réintégration](https://support.github.com/contact/reinstatement) pour soumettre une demande.

[Mentions légales](#legal-notices)
----------

Les présentes Recommandations de la communauté sont placées dans le domaine public afin que chacun puisse les utiliser, les réutiliser ou encore les adapter, selon les modalités de [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Il ne s’agit là que de recommandations ; elles ne modifient pas nos [Conditions d’utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) et ne sont pas destinées à constituer une liste exhaustive. En vertu de ces conditions, GitHub conserve toute latitude pour supprimer tout contenu ou résilier tout compte en cas d’activité violant nos [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies). Ces lignes directrices décrivent quand nous exercerons ce pouvoir discrétionnaire.
