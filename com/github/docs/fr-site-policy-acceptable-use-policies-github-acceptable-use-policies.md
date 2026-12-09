Politiques d’utilisation acceptable de GitHub - Documentation GitHub(function(){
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
4. Politiques d’utilisation acceptable de GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Politiques d’utilisation acceptable de GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Facceptable-use-policies%2Fgithub-acceptable-use-policies.md)

Dans cet article
----------

* [1. Conformité au lois et réglementations](#1-compliance-with-laws-and-regulations)

* [2. Sécurité des utilisateurs](#2-user-safety)

* [3. Propriété intellectuelle, authenticité et informations privées](#3-intellectual-property-authenticity-and-private-information)

* [4. Courrier indésirable et activité non authentique sur GitHub](#4-spam-and-inauthentic-activity-on-github)

* [5. Accès au site et sécurité](#5-site-access-and-safety)

* [6. Limites d’utilisation de service](#6-services-usage-limits)

* [7. Restrictions relatives à l’utilisation des informations](#7-information-usage-restrictions)

* [8. Confidentialité](#8-privacy)

* [9. Utilisation excessive de Bandwidth](#9-excessive-service-use)

* [10. Publicité sur GitHub](#10-advertising-on-github)

* [11. Protection des utilisateurs](#11-user-protection)

**Version courte :***nous hébergeons une grande variété de projets de collaboration provenant du monde entier, et cette collaboration ne fonctionne que si nos utilisateurs sont capables de travailler ensemble en toute bonne foi. Lors de l’utilisation du Service, vous devez vous conformer à nos Règles de Bon Usage, qui comprennent certaines restrictions sur le contenu et la conduite sur GitHub liées à la sécurité des utilisateurs, à la propriété intellectuelle, à la confidentialité, à l’authenticité et à d’autres limitations. En bref, soyez courtois les uns envers les autres.*

Les termes en majuscules utilisés, mais non définis dans ces règles de bon usage, ont les significations qui leur sont attribuées dans votre contrat principal avec nous : les [conditions d’utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) de GitHub ou le Contrat client GitHub, ou les [conditions d’utilisation](/fr/site-policy/github-terms/github-corporate-terms-of-service) d’entreprise GitHub ou d’autres contrats GitHub hérités, ou un contrat de licence en volume Microsoft. Pour les clients soumis aux conditions d’utilisation du service hérités pour les Sociétés, les termes « vous » et « votre » font référence au « Client » ou aux « Utilisateurs ». Les termes « nous », « notre » et « nos » font référence à « GitHub ».

[1. Conformité au lois et réglementations](#1-compliance-with-laws-and-regulations)
----------

Vous êtes responsable de l'utilisation du Service conformément à toutes les lois et réglementations applicables et à toutes nos Politiques d'utilisation acceptable. Ces stratégies peuvent être mises à jour de temps à autre et fournies ci-dessous.

[2. Sécurité des utilisateurs](#2-user-safety)
----------

Nous n'autorisons pas le contenu ou l'activité sur GitHub qui :

* Est illégal ou promeut des activités illégales ;

* sont [sexuellement obscènes](/fr/site-policy/acceptable-use-policies/github-sexually-obscene-content) ou qui se rapportent à l’exploitation ou aux abus sexuels, y compris sur des mineurs ;

* Est calomnieux, diffamatoire ou frauduleux ;

* sont [discriminatoires ou abusifs](/fr/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination) envers tout individu ou groupe ;

* constituent [une information fausse, inexacte ou intentionnellement trompeuse](/fr/site-policy/acceptable-use-policies/github-misinformation-and-disinformation) et sont susceptibles de nuire à l’intérêt public (y compris la santé, la sécurité, l’intégrité des élections et la participation civique) ;

* [harcèlement ou abusent](/fr/site-policy/acceptable-use-policies/github-bullying-and-harassment) une autre personne ou un groupe, y compris nos employés, dirigeants et agents ou autres utilisateurs ;

* [menacent ou incitent à la violence](/fr/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content) à l’égard d’un individu ou d’un groupe, notamment en raison de son identité ;

* [dépeignent ou glorifient gratuitement la violence](/fr/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content), y compris les images violentes ; ou

* sont hors sujet ou interagissent avec les fonctionnalités de la plateforme d’une manière qui [perturbe l’expérience des autres utilisateurs](/fr/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users) de manière significative ou répétée.

[3. Propriété intellectuelle, authenticité et informations privées](#3-intellectual-property-authenticity-and-private-information)
----------

Nous n'autorisons pas le contenu ou l'activité sur GitHub qui :

* Enfreint tout droit de propriété de toute partie, y compris un brevet, une marque, un secret commercial, un droit d'auteur, un droit de publicité ou tout autre droit ;

* Partage illégalement des clés de licence de produit non autorisées, des logiciels permettant de générer des clés de licence de produit non autorisées ou des logiciels permettant de contourner les vérifications des clés de licence de produit, y compris l'extension d'une licence gratuite au-delà de sa période d'essai ;

* [usurpent l’identité d’une personne ou d’une entité](/fr/site-policy/acceptable-use-policies/github-impersonation), y compris celle d’un de nos employés ou représentants, notamment au moyen d’une fausse association avec GitHub ou en déformant frauduleusement votre identité ou l’objectif du site ; ou

* [violent la vie privée d’un tiers](/fr/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy), par exemple en publiant les informations personnelles d’une autre personne sans son consentement.

[4. Courrier indésirable et activité non authentique sur GitHub](#4-spam-and-inauthentic-activity-on-github)
----------

Nous n'autorisons pas le contenu ou l'activité sur GitHub qui est :

* Activité massive excessive automatisée et activité inauthentique coordonnée, telle que
  * spammer
  * Extraction de crypto-monnaie ;

* La distribution en masse de promotions et de publicités interdites par les conditions et politiques de GitHub ;
* Les interactions inauthentiques, telles que les faux comptes et les activités inauthentiques automatisées ;
* Abus de classement, tels que la mise en vedette ou le suivi automatisé ;
* La création ou la participation à des marchés secondaires aux fins de la prolifération d'activités inauthentiques ;
* Utiliser GitHub comme plate-forme pour propager les abus sur d'autres plates-formes ;
* Hameçonnage ou tentative d'hameçonnage ; ou alors
* l’utilisation de nos serveurs pour toute forme d’activité de masse automatisée excessive, pour faire peser une charge excessive sur nos serveurs par des moyens automatisés ou pour relayer toute forme de publicité ou de sollicitation non sollicitée par l’intermédiaire de nos serveurs, comme les systèmes d’enrichissement rapide ;
* l’incitation par (ou l’incitation à un engagement inauthentique avec) des récompenses telles que des dons de cryptomonnaies, des jetons, des crédits, des cadeaux ou d’autres avantages.

[5. Accès au site et sécurité](#5-site-access-and-safety)
----------

Nous n'autorisons pas le contenu ou l'activité sur GitHub qui :

* soutiennent directement des [campagnes d’attaques actives illégales ou de logiciels malveillants](/fr/site-policy/acceptable-use-policies/github-active-malware-or-exploits) qui causent des préjudices techniques (comme l’utilisation de notre plateforme pour fournir des exécutables malveillants ou comme infrastructure d’attaque, par exemple en organisant des attaques par déni de service ou en gérant des serveurs de commande et de contrôle) sans objectif implicite ou explicite de double usage avant que l’abus ne se produise ; ou
* Utilise nos serveurs pour perturber ou tenter de perturber, ou pour obtenir ou tenter d'obtenir un accès non autorisé à tout service, appareil, données, compte ou réseau. Veuillez noter que les activités autorisées dans le cadre des programmes de primes aux bogues, telles que le [programme GitHub Bug Bounty](https://bounty.github.com), ne sont pas considérées comme « non autorisées », mais doivent uniquement affecter l’organisation dont le programme de primes aux bogues a autorisé l’activité.

[6. Limites d’utilisation de service](#6-services-usage-limits)
----------

Vous ne reproduirez, dupliquerez, copierez, vendrez, revendrez ou exploiterez aucune partie du Service, l'utilisation du Service ou l'accès au Service sans notre autorisation écrite expresse.

[7. Restrictions relatives à l’utilisation des informations](#7-information-usage-restrictions)
----------

Vous pouvez utiliser les informations de notre Service pour les raisons suivantes, que les informations aient été extraites, collectées via notre API ou obtenues autrement :

* Les chercheurs peuvent utiliser les informations publiques et non personnelles du Service à des fins de recherche, à condition que toute publication résultant de cette recherche soit [libre d’accès](https://en.wikipedia.org/wiki/Open_access).
* Les archivistes peuvent utiliser les informations publiques du Service à des fins d'archivage.

Le scraping fait référence à l'extraction d'informations de notre Service via un processus automatisé, tel qu'un bot ou un webcrawler. Le scraping ne fait pas référence à la collecte d'informations via notre API. Veuillez consulter la section H de nos [conditions d’utilisation du service](/fr/site-policy/github-terms/github-terms-of-service#h-api-terms) pour connaître nos Conditions générales des API.

Vous n’êtes pas autorisé à utiliser les informations du Service (qu’elles soient extraites, recueillies par l’intermédiaire de notre API ou obtenues d’une autre manière) pour des activités de spam, notamment pour envoyer des courriers électroniques non sollicités aux utilisateurs ou vendre des informations personnelles, par exemple à des recruteurs, des chasseurs de têtes et des sites de recrutement.

Votre utilisation des informations provenant du Service doit être conforme à la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement).

[8. Confidentialité](#8-privacy)
----------

L’utilisation abusive des informations personnelles est interdite.

Toute personne, toute entité ou tout service recueillant des données à partir du Service doit se conformer à la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement), notamment en ce qui concerne la collecte de Données personnelles. Si vous recueillez des informations personnelles à partir du Service, vous acceptez de n’utiliser ces informations que dans le but pour lequel l’Utilisateur les a autorisées. Vous acceptez de sécuriser dans une limite raisonnable toutes les informations personnelles que vous avez recueillies sur le Service, et vous répondrez rapidement aux plaintes, aux demandes de suppression et aux demandes d’interdiction de contact de notre part ou de celle d’autres utilisateurs.

[9. Utilisation excessive de Bandwidth](#9-excessive-service-use)
----------

Les limites de bande passante du Service varient en fonction des fonctionnalités que vous utilisez. Si nous déterminons que votre utilisation de la bande passante est nettement excessive par rapport à d'autres utilisateurs de fonctionnalités similaires, nous nous réservons le droit de suspendre votre compte, de limiter votre hébergement de fichiers ou de limiter votre activité jusqu'à ce que vous puissiez réduire votre consommation de bande passante. Nous nous réservons également le droit, après avoir fourni un préavis, de supprimer les référentiels qui, selon nous, exercent une pression excessive sur notre infrastructure. Pour obtenir d'aide sur l'utilisation acceptable du stockage d'objets dans les référentiels, reportez-vous à « [À propos des fichiers volumineux sur GitHub](/fr/repositories/working-with-files/managing-large-files/about-large-files-on-github) ». Pour plus de détails sur les limitations de bande passante de certaines fonctionnalités, consultez les [Conditions de produit supplémentaire GitHub](/fr/site-policy/github-terms/github-terms-for-additional-products-and-features).

[10. Publicité sur GitHub](#10-advertising-on-github)
----------

**Version courte :***Nous n’interdisons généralement pas l’utilisation de GitHub à des fins publicitaires. Cependant, nous attendons de nos utilisateurs qu’ils respectent certaines limitations, de sorte que GitHub ne devienne pas un paradis pour les spams. Personne ne souhaite que cela se produise.*

Bien que nous comprenions que vous souhaitiez peut-être promouvoir votre contenu en publiant les noms ou les logos de vos supporters sur votre compte, l'objectif principal du contenu publié dans ou via votre compte sur le service ne doit pas être la publicité ou le marketing promotionnel. Cela inclut le contenu publié dans ou via les pages, les packages, les référentiels et toutes les autres parties du service. Vous pouvez inclure des images statiques, des liens et du texte promotionnel dans les documents README ou les sections de description de projet associées à votre compte, mais ils doivent être liés au projet que vous hébergez sur GitHub. Vous ne pouvez pas faire de publicité dans les comptes d'autres utilisateurs, par exemple en publiant du contenu monétisé ou excessif en masse dans les numéros.

Vous ne pouvez pas promouvoir ou distribuer du contenu ou des activités illégales ou autrement interdites par nos [Conditions d’utilisation du service](/fr/site-policy/github-terms/github-terms-of-service) ou [Règles de Bon Usage](/fr/site-policy/acceptable-use-policies/github-acceptable-use-policies), y compris les activités de masse automatisées excessives (par exemple, le spam), les systèmes d’enrichissement rapide et les fausses déclarations ou les tromperies liées à votre promotion.

Si vous décidez de publier du matériel promotionnel sur votre compte, vous êtes seul responsable du respect de toutes les lois et réglementations applicables, y compris, sans s'y limiter, les directives de la Federal Trade Commission des États-Unis sur les recommandations et les témoignages. Nous nous réservons le droit de supprimer tout matériel promotionnel ou publicité qui, à notre seule discrétion, enfreint les conditions ou politiques de GitHub.

[11. Protection des utilisateurs](#11-user-protection)
----------

Vous ne devez pas vous engager dans une activité qui nuit de manière significative aux autres utilisateurs.

Nous interpréterons nos politiques et résoudrons les litiges en faveur de la protection des utilisateurs dans leur ensemble.

---

**Mise en œuvre des principes de protection des informations personnelles.** GitHub a toute latitude pour [prendre des mesures](/fr/site-policy/github-terms/github-community-guidelines#what-happens-if-someone-violates-githubs-policies) en réponse à une violation de ces règles, y compris la suspension du compte, la [résiliation](/fr/site-policy/github-terms/github-terms-of-service#3-github-may-terminate) ou la [suppression](/fr/site-policy/github-terms/github-terms-of-service#2-github-may-remove-content) du contenu. Veuillez également consulter notre [Instructions de la communauté](/fr/site-policy/github-terms/github-community-guidelines) pour connaître les mesures que vous pouvez prendre si quelque chose ou quelqu’un vous offense.

**Rétablissement et efficace.** Si votre contenu ou votre compte a été désactivé ou restreint et que vous souhaitez le rétablir ou faire appel, veuillez consulter notre [page Appel et réintégration](/fr/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) pour obtenir des informations sur la procédure et utiliser notre [formulaire d’appel et de réintégration](https://support.github.com/contact/reinstatement) pour soumettre une demande.
