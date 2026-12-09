Code de Conduite de la Communauté GitHub - Documentation GitHub(function(){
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
4. Code de Conduite de la Communauté GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Code de Conduite de la Communauté GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-community-code-of-conduct)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-community-code-of-conduct.md)

Dans cet article
----------

* [Présentation et objectif](#overview-and-purpose)

* [Gage](#pledge)

* [Règles](#standards)

* [Application](#enforcement)

* [Contacter le personnel de GitHub](#contacting-github-staff)

* [Mentions légales](#legal-notices)

[Présentation et objectif](#overview-and-purpose)
----------

Des millions de développeurs à travers le monde hébergent des millions de projets, à la fois open source et fermés, sur GitHub. Nous avons la chance de pouvoir jouer un rôle dans la collaboration quotidienne au sein de la communauté des développeurs, une responsabilité que nous ne prenons pas à la légère. Ensemble, nous avons tous la formidable opportunité d'en faire une communauté dont nous pouvons être fiers.

La Communauté GitHub, avec GitHub Discussions, se veut un lieu de collaboration, de support et de « brainstorming ». C'est un endroit civilisé pour se connecter avec d'autres utilisateurs, acquérir de nouvelles compétences, partager des commentaires et des idées et trouver tout le soutien dont vous avez besoin pour vos projets GitHub. En participant à la Communauté GitHub, vous acceptez les mêmes [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) et [Politiques d'utilisation acceptable de GitHub](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies) qui s'appliquent à GitHub.com, ainsi que ce Code de conduite spécifique à la Communauté GitHub.

Avec ce Code de Conduite, nous espérons vous aider à comprendre comment collaborer au mieux dans la Communauté GitHub, ce que vous pouvez attendre des modérateurs, et quel type d'actions ou de contenu peut entraîner une suspension temporaire ou permanente de la participation à la Communauté. Nous enquêterons sur tous les signalements d'abus et nous pourrons modérer le contenu public au sein de la Communauté GitHub que nous jugerons en violation des Conditions d'utilisation du service de GitHub ou du présent Code de Conduite.

Notre base d'utilisateurs diversifiée apporte des perspectives, des idées et des expériences différentes, allant des personnes qui ont créé leur premier projet « Hello World » la semaine dernière aux développeurs de logiciels les plus connus au monde. Nous nous engageons à faire de GitHub un environnement qui accueille toutes les différentes voix et perspectives que notre communauté a à offrir, tout en maintenant un endroit sûr où les développeurs peuvent faire leur meilleur travail.

[Gage](#pledge)
----------

Dans le but de favoriser un environnement ouvert et accueillant, nous, contributeurs et chargés de maintenance, nous engageons à faire de la participation à la Communauté GitHub une expérience sans harcèlement pour tous, indépendamment de l'âge, de la taille, du handicap, de l'origine ethnique, de l'identité et de l'expression de genre, du niveau d'expérience, de la nationalité, de l'apparence personnelle, de la race, de la religion ou de l'identité et de l'orientation sexuelles.

[Règles](#standards)
----------

Traitez la Communauté GitHub avec respect. Nous sommes une ressource partagée - un endroit pour partager des compétences, des connaissances et des intérêts grâce à une conversation continue.

Les points suivants ne constituent pas des règles strictes, mais simplement des aides au jugement humain de notre communauté. Utilisez ces directives pour garder cet endroit propre et bien éclairé pour un discours public civilisé.

### [*Meilleures pratiques pour le maintien d'une communauté forte*](#best-practices-for-maintaining-a-strong-community) ###

L'objectif principal de la communauté GitHub est de collaborer sur des projets logiciels. Nous nous engageons à maintenir une communauté où les utilisateurs sont libres de s'exprimer et de contester les idées des autres, à la fois techniques et autres. En même temps, il est important que les utilisateurs restent respectueux et permettent aux autres de contribuer ouvertement. Afin de favoriser à la fois un environnement sûr et productif, nous encourageons les membres de notre communauté à consulter ces directives pour savoir comment ils interagissent sur notre plateforme. Ci-dessous, vous trouverez quelques suggestions sur la façon d'avoir des interactions réussies en tant que membre apprécié de la communauté GitHub.

* S'engager avec considération et respect.

  * **Soyez accueillant et ouvert d'esprit** : de nouveaux utilisateurs rejoignent notre communauté chaque jour. Certains sont des développeurs bien établis, tandis que d'autres ne font que commencer. Soyez ouvert à d'autres idées et niveaux d'expérience. Faites de la place aux opinions autres que les vôtres et accueillez les nouveaux collaborateurs et ceux qui débutent.

  * **Soyez respectueux** : travailler dans un environnement collaboratif signifie que des désaccords peuvent survenir. Mais n'oubliez pas de critiquer les idées, pas les gens. Partagez des critiques réfléchies et constructives et soyez courtois envers ceux avec qui vous interagissez. Si vous ne pouvez pas vous engager avec respect, envisagez de prendre du recul ou d'utiliser certains de nos outils de modération pour désamorcer une situation tendue.

  * **Faites preuve d'empathie** : GitHub est une communauté mondiale composée de personnes issues d'horizons et de points de vue très divers, dont beaucoup peuvent ne pas être les vôtres. Essayez de vous mettre à la place des autres et de comprendre leurs sentiments avant de vous adresser à eux. Faites de votre mieux pour aider à faire de GitHub une communauté où les autres se sentent en sécurité pour apporter des contributions, participer à des discussions et partager différentes idées.

* Contribuer de manière positive et constructive.

  * **Améliorez la discussion.** Aidez-nous à en faire un lieu de discussion idéal en travaillant toujours à améliorer la discussion d'une manière ou d'une autre, même minime. Si vous n'êtes pas sûr que votre message ajoute à la conversation, réfléchissez à ce que vous voulez dire et réessayez plus tard.

    Les sujets abordés ici sont importants pour nous, et nous voulons que vous agissiez comme s'ils vous importaient également. Soyez respectueux des sujets et des personnes qui en discutent, même si vous n'êtes pas d'accord avec une partie de ce qui est dit.

  * **Soyez clair et restez sur le sujet.** La Communauté GitHub est destinée à la collaboration, au partage d'idées et à l'entraide. Les commentaires hors sujet sont une distraction (parfois bienvenue, mais généralement pas) pour faire le travail et être productif. Rester sur le sujet aide à produire des discussions positives et productives.

    Cela s'applique également aux liens de partage. Tout lien partagé dans les discussions de la Communauté GitHub doit l'être dans l'intention de fournir des informations pertinentes et appropriées. Les liens ne doivent pas être affichés simplement pour générer du trafic ou attirer l'attention sur un site. Les liens doivent toujours être accompagnés d'une explication complète du contenu et de l'objectif du lien. La publication de liens, en particulier ceux non sollicités, sans contexte pertinent et précieux peut apparaître comme de la publicité ou servir à des fins encore plus malveillantes.

  * **Partagez avec précaution.** Lorsque vous demandez aux autres de vous faire part de leurs commentaires ou de collaborer sur un projet, ne partagez que des ressources précieuses et pertinentes pour fournir un contexte. Ne publiez pas de liens qui n'apportent pas de valeur ajoutée à la discussion, et ne publiez pas de liens non sollicités vers vos propres projets ou sites sur les fils de discussion d'autres utilisateurs.

    De plus, ne partagez pas d'informations sensibles. Cela inclut votre propre adresse e-mail. Nous n'autorisons pas le partage de ces informations dans la Communauté GitHub, car cela peut créer des risques de sécurité et de confidentialité pour la personne à l'origine du message, ainsi que pour les autres utilisateurs. Si vous souhaitez inviter d'autres utilisateurs GitHub à collaborer sur un projet ou à travailler avec vous, partagez un lien vers le référentiel dans lequel se trouve le projet sur lequel vous travaillez. En partageant le lien vers votre référentiel de projet - avec des informations sur votre projet et le type d'aide ou de commentaires que vous recherchez - vous pouvez inviter d'autres personnes à collaborer avec vous via des problèmes ou des demandes d'extraction sans avoir à partager vos informations privées. . Vous pouvez également ajouter d'autres personnes en tant que collaborateurs externes sur votre dépôt de projet pour leur donner des autorisations spéciales pour vous aider à développer votre projet.

  * **Maintenez l'ordre.** Faites l'effort de mettre les choses au bon endroit, afin que nous puissions passer plus de temps à discuter et moins de temps à nettoyer. Alors :

    * Ne commencez pas une discussion dans la mauvaise catégorie.
    * Ne publiez pas la même chose dans plusieurs discussions.
    * Ne postez pas de réponses sans contenu.
    * Ne « boguez » pas les publications, à moins que vous n'ayez de nouvelles informations pertinentes à partager.
    * Ne détournez pas une discussion en la changeant en cours de route.

    Plutôt que de publier « +1 » ou « D'accord », utilisez le bouton upvote (Voter pour). Plutôt que d'orienter une discussion existante dans une direction radicalement différente, ouvrez une nouvelle discussion.

* Soyez digne de confiance.

  * **Soyez toujours honnête.** Ne partagez pas sciemment des informations incorrectes ou n'induisez pas intentionnellement en erreur les autres participants de la Communauté GitHub. Si vous ne connaissez pas la réponse à la question de quelqu'un mais que vous voulez quand même aider, vous pouvez essayer de l'aider à faire des recherches ou à trouver des ressources à la place. Le personnel de GitHub sera également actif dans la Communauté GitHub, donc si vous n'êtes pas sûr d'une réponse, il est probable qu'un modérateur pourra vous aider.

### [*Interdictions*](#what-is-not-allowed) ###

Les [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies) de GitHub, qui font partie des [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) de GitHub, définissent une base de référence pour ce qui n'est pas autorisé sur GitHub. Dans la mesure où la Communauté GitHub est sur GitHub.com, ces conditions et restrictions s'appliquent à la Communauté GitHub de la manière suivante :

* **Toute personne âgée de moins de 13 ans.** Si vous êtes un enfant de moins de 13 ans, vous ne pouvez pas avoir de compte sur GitHub. GitHub ne collecte pas sciemment d'informations ou ne dirige aucun de nos contenus spécifiquement vers les enfants de moins de 13 ans. Si nous apprenons ou avons des raisons de soupçonner que vous êtes un utilisateur âgé de moins de 13 ans, nous devrons malheureusement fermer votre compte GitHub.com. Nous ne voulons pas vous décourager d'apprendre à coder, mais ce sont les règles. Veuillez consulter nos [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) pour obtenir des informations sur la résiliation des comptes.

* **Création d'un nouveau compte après une restriction.** Les [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) de GitHub stipulent « qu'une personne physique ou morale ne peut gérer plusieurs comptes gratuits ». Les comptes gratuits supplémentaires créés pour se renseigner sur les comptes signalés ou suspendus dans GitHub seront supprimés.

* **Autres comportements qui pourraient dans une limite raisonnable être considérés comme inappropriés dans un cadre professionnel**. La Communauté GitHub est un espace professionnel qui doit être traité comme tel.

* **Violation des Conditions d'utilisation du service.** Si votre compte GitHub.com est identifié en violation des [Conditions d'utilisation](/fr/site-policy/github-terms/github-terms-of-service), nous devrons fermer votre compte.

### [*Utilisation raisonnable du contenu généré par l’IA*](#reasonable-use-of-ai-generated-content) ###

Nous aimons expérimenter avec des nouvelles technologies et nous sommes particulièrement attachés à [GitHub Copilot](https://github.com/features/copilot). Mais comme pour toute nouvelle technologie, beaucoup d’entre nous sont toujours habitués à utiliser les outils d’IA générative de la manière la plus efficace. Voici quelques instructions importantes à suivre lors de l'utilisation de l'IA générative pour répondre aux questions de la communauté :

* Prenez personnellement la responsabilité de tout ce que vous publiez.
* Lisez et révisez le contenu avant de le publier ; utilisez votre propre voix authentique.
* Utilisez votre expertise en tant que développeur pour vérifier que la réponse fonctionne et a du sens.
* Ne vous contentez pas de publier des contenus générés par l'IA textuellement pour gonfler votre réputation ou donner une fausse impression d'expertise de produit.
* Les outils d'IA répondront souvent sur un ton autoritaire qui ressemble à celui d'un professionnel du support technique. Veillez à ne pas [faire croire aux autres utilisateurs](/fr/site-policy/acceptable-use-policies/github-impersonation) que ce ton autoritaire signifie qu'ils reçoivent une réponse officielle de GitHub.

En outre, toutes les instructions énumérées dans la section précédente ([Meilleures pratiques pour maintenir une communauté forte](/fr/site-policy/github-terms/github-community-code-of-conduct#best-practices-for-maintaining-a-strong-community)) s’appliquent également ici.

La communauté est là pour permettre aux utilisateurs d'établir la confiance grâce à des réputations authentiques. Le non-respect de ces instructions peut, dans certains cas, constituer une violation du code de conduite. Pour plus d’informations, consultez la [section de mise en œuvre des principes de protection des informations personnelles](#enforcement) ci-dessous.

[Application](#enforcement)
----------

### [*Ce que les participants de la Communauté GitHub peuvent faire*](#what-github-community-participants-can-do) ###

* **Si vous constatez un problème, signalez-le.** Les modérateurs ont une autorité particulière ; ils sont responsables de cette Communauté GitHub. Mais toi aussi. Avec votre aide, les modérateurs peuvent être des animateurs de la communauté, et pas seulement des concierges ou des policiers.

  Lorsque vous voyez un mauvais comportement, ne répondez pas. Cela encourage le mauvais comportement en le reconnaissant, consomme votre énergie et fait perdre le temps de tout le monde. Vous pouvez signaler un contenu ou un utilisateur perturbateur à GitHub. Pour plus d’informations, consultez « [Signalement d’abus ou de courrier indésirable](/fr/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam) ».

### [Nos responsabilités](#our-responsibilities) ###

Il existe une variété d'actions que nous pouvons prendre en réponse à un comportement ou à un contenu inapproprié. Cela dépend généralement des circonstances exactes d'un cas particulier. Nous reconnaissons que parfois les gens peuvent dire ou faire des choses inappropriées pour un certain nombre de raisons. Peut-être n'ont-ils pas réalisé comment leurs paroles seraient perçues. Ou peut-être ont-ils simplement laissé leurs émotions prendre le dessus. Bien sûr, parfois, il y a des gens qui veulent juste spammer ou causer des problèmes.

Chaque cas nécessite une approche différente et nous essayons d'adapter notre réponse aux besoins de la situation. Nous examinerons chaque situation au cas par cas. Dans chaque cas, une équipe diversifiée enquêtera sur le contenu et les faits environnants et répondra de manière appropriée, en utilisant ce code de conduite pour guider notre décision.

Les actions que nous pouvons prendre en réponse à un signalement ou à un signalement d'abus incluent, mais sans s'y limiter :

* Suppression de contenu
* Blocage de contenu
* Suspension du compte GitHub
* Résiliation du compte GitHub

Les modérateurs de la Communauté GitHub qui ne suivent pas ou n'appliquent pas le Code de Conduite de bonne foi peuvent subir des répercussions temporaires ou permanentes déterminées par les autres membres de la direction de la Communauté GitHub.

[Contacter le personnel de GitHub](#contacting-github-staff)
----------

Si, pour une raison quelconque, vous souhaitez contacter le personnel de GitHub, les managers de communauté, les administrateurs ou les modérateurs de la communauté de GitHub en privé, vous pouvez contacter l'assistance de GitHub via le [portail de support de GitHub](https://support.github.com/). Il est fortement déconseillé de contacter un membre du personnel de GitHub par l'intermédiaire de mentions ou de pings non sollicités, ou par des canaux autres que la Communauté GitHub elle-même ou le formulaire de contact du service de support, et cela peut être considéré comme une violation de notre interdiction de harcèlement.

Travaillons ensemble pour que la Communauté GitHub reste un endroit où les gens se sentent à l'aise pour participer en étant respectueux d'eux-mêmes et de leur temps.

[Mentions légales](#legal-notices)
----------

Oui, le jargon juridique est ennuyeux, mais nous devons nous protéger – et par extension, vous et vos données – contre les personnes hostiles. Nous avons les [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service), qui incluent nos [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies), et notre [Déclaration de Confidentialité](/fr/site-policy/privacy-policies/github-general-privacy-statement) décrivant votre (et notre) comportement et vos droits liés au contenu, à la confidentialité et aux lois. Pour utiliser ce service, vous devez accepter de respecter nos [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service), nos [Règles de Bon Usage GitHub](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies) et la [Déclaration de Confidentialité](/fr/site-policy/privacy-policies/github-general-privacy-statement).

Le présent Code de Conduite ne modifie pas nos [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service). Il inclut en outre nos [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies) et ne constitue pas une liste exhaustive. GitHub conserve toute latitude, conformément aux [Conditions d'utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) pour supprimer ou restreindre tout contenu ou compte pour des activités qui violent ces politiques, notamment si celui-ci est illégal, offensant, menaçant, diffamatoire, pornographique, obscène ou autrement répréhensible, ou s'il viole la propriété intellectuelle d'une partie ou nos Conditions d'utilisation du service. Ce code de conduite décrit quand nous exercerons ce pouvoir discrétionnaire.

### [Conservation et suppression des données](#data-retention-and-deletion-of-data) ###

Si vous êtes un utilisateur de GitHub, vous pouvez accéder aux informations de base de votre profil d'utilisateur, les mettre à jour, les modifier ou les supprimer en [modifiant votre profil d'utilisateur](https://github.com/settings/profile) ou en contactant le service d'assistance de GitHub via le [portail de support GitHub](https://support.github.com/). Nous conserverons et utiliserons vos informations si nécessaire pour nous conformer à nos obligations légales, résoudre les litiges et faire respecter nos accords, mais à moins d'exigences légales, nous supprimerons votre profil complet (dans des limites raisonnables) dans les 90 jours suivant votre demande. Pour en savoir plus, référez-vous à la [déclaration de confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement).
