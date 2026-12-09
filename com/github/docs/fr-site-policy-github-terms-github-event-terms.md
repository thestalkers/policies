Conditions de l'événement GitHub - Documentation GitHub(function(){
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
4. Conditions de l'événement GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Conditions de l'événement GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-event-terms)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

Dans cet article
----------

* [1. Conditions de base pour participer, y compris le Code de Conduite des Événements](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. Images et vidéos](#2-pictures-and-videos)

* [3. Partage d’informations](#3-information-sharing)

* [4. Risque, responsabilité et indemnisation](#4-risk-liability-and-indemnity)

* [5. Résiliation](#5-termination)

* [6. Droit applicable et juridiction](#6-choice-of-law-and-venue)

* [7. Dispositions diverses](#7-miscellaneous-terms)

En répondant ou en assistant à un événement GitHub, y compris tout événement ou activité organisés par GitHub en association avec l’événement GitHub (collectivement l’« Événement »), vous déclarez que vous avez lu, compris et accepté les modalités de l’événement GitHub suivantes (ci-après « Conditions de l’événement »).

[1. Conditions de base pour participer, y compris le Code de Conduite des Événements](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

Pour participer à l'Événement, vous déclarez que

* Vous disposez de la capacité et de l’autorité nécessaires pour conclure les présentes conditions de l’événement ;
* Vous avez lu et compris ces conditions d’événement et [Conditions Générales d’Utilisation de GitHub](/fr/site-policy/github-terms/github-terms-of-service) ;
* Vous acceptez de respecter le [Code de conduite de l’événement](/fr/site-policy/github-terms/github-event-code-of-conduct) ; et
* Si l’alcool est servi à l’événement, vous êtes âgé d’au moins 21 ans ou plus de l’âge légal de consommation d’alcool à l’endroit où l’événement est tenu.

S’il vous est demandé de cesser un comportement jugé harcelant ou interdit, vous devez vous y conformer immédiatement. Si vous enfreignez le [Code de conduite de l’événement](/fr/site-policy/github-terms/github-event-code-of-conduct) ou les présentes conditions, les organisateurs du dit événement peuvent prendre toute mesure qu’ils jugent appropriée à leur discrétion, y compris des avertissements ou l’expulsion à l’événement sans remboursement. Vous devez à tout moment vous conformer aux instructions ou consignes des organisateurs de l’événement.

[2. Images et vidéos](#2-pictures-and-videos)
----------

GitHub ou ses partenaires, agents ou prestataires prennent parfois des photos et des vidéos durant l’événements. En participant ou en assistant à l’événement, vous acceptez de figurer dans certaines de ces photos et vidéos et vous autorisez GitHub à les utiliser pendant et après l’événement.

En outre, si vous prenez des photos ou des vidéos des participants à l’événement et que vous les fournissez à GitHub, vous nous autorisez à les utiliser de la même manière et déclarez que les participants qui apparaissent sur vos photos et vidéos ont également consenti à telle utilisation.

[3. Partage d’informations](#3-information-sharing)
----------

Les commanditaires d’événements, les exposants et d’autres tiers peuvent directement demander vos informations personnelles ou autres à leurs kiosques d’exposition, événements auxiliaires ou présentations. Il est facultatif de leur fournir des renseignements, et vous devriez passer en revue leurs politiques de confidentialité pour déterminer comment ils traiteront vos informations personnelles et si ce traitement vous sied.

Si, au cours de l’événement, vous fournissez vos informations à un commanditaire, un exposant ou un tiers, y compris, mais sans s’y limiter, (1) en répondant à une invitation ou en participant à une session ou à un programme organisé par un tiers autre que GitHub, (2) en présentant votre badge pour analyse sur le kiosque d’un exposant ou pendant une session, (3) en demandant qu’un commanditaire vous contacte via sa page virtuelle sur githubuniverse.com, ou (4) en participant à un tirage au sort, à une loterie ou à un événement promotionnel organisé par un tiers autre que GitHub, vous comprenez et acceptez que vos informations seront transmises à une entité autre que GitHub et que GitHub n’est pas responsable de la manière dont cette société utilise ou traite vos informations personnelles. Vous devriez passer en revue leurs politiques de confidentialité pour déterminer comment ils traiteront vos informations personnelles et si ce traitement vous sied.

Les commanditaires et exposants d’événements sont tenus de se conformer aux exigences de confidentialité de GitHub et à la règlementation applicable entière, notamment la protection des données personnelles contre une utilisation, un accès ou une divulgation non autorisés.

[4. Risque, responsabilité et indemnisation](#4-risk-liability-and-indemnity)
----------

### [Prise de risque](#assumption-of-risk) ###

Même si nous essayons de créer un environnement sûr à l’événement, nous ne pouvons pas garantir une sécurité à 100 % pour les participants. Veuillez faire votre part pour aider à réduire votre risque d’être blessé à l’événement.

Vous acceptez d’examiner attentivement les risques inhérents à toute activité à laquelle vous choisissez de participer et de prendre des précautions raisonnables avant de choisir d’assister ou de participer à l’événement GitHub. Vous êtes responsable de vos propres actions et de toutes les conséquences résultantes. Vous acceptez d’assumer la responsabilité de vos actions et de votre présence dans toute la mesure autorisée par la loi. GitHub n’est pas responsable des blessures ou des accidents que vous pourriez subir à l’événement.

### [Décharge de responsabilité](#release-of-liability) ###

Vous (pour vous-même, vos héritiers, représentants personnels ou ayants droit, et toute autre personne qui pourrait faire une réclamation en votre nom) par la présente, renoncez, déchargez et vous engagez à ne pas poursuivre GitHub et ses sociétés mères, filiales, sociétés affiliées, dirigeants, directeurs, partenaires, actionnaires, membres, agents, employés, fournisseurs, commanditaires et bénévoles de toutes les réclamations, demandes, causes d’action, dommages, pertes ou dépenses (y compris les frais de justice et les honoraires raisonnables d’avocat) pouvant découler de, résulter de ou se rapporter de quelque manière que ce soit à votre participation à l’événement. Cette version ne s’applique pas si GitHub est grossièrement négligent ou s’engage dans une inconduite délibérée.

### [Obligation de protection](#indemnity) ###

Vous acceptez d’indemniser et de dédommager GitHub, ses sociétés mères, filiales, sociétés affiliées, dirigeants, directeurs, employés, agents et représentants, y compris les coûts, responsabilités et frais juridiques, de toute réclamation ou demande faite par un tiers en raison à, relié à, ou lié à votre participation ou votre conduite à l’événement.

[5. Résiliation](#5-termination)
----------

GitHub se réserve le droit de révoquer votre autorisation d’assister à l’événement ou d’interdire ou de limiter votre participation à l’événement pour une raison quelconque, sans préavis ni responsabilité d’aucune sorte. L’intégralité de la section 4 de ces conditions d’événement continuera à s’appliquer si votre participation à l’événement est terminée.

[6. Droit applicable et juridiction](#6-choice-of-law-and-venue)
----------

La loi californienne régira les présentes conditions d'événement, ainsi que toute réclamation, cause d'action ou litige pouvant survenir entre vous et GitHub (une « réclamation »), sans égard aux dispositions relatives aux conflits de lois. POUR TOUTE RÉCLAMATION INTRODUITE PAR L'UNE DES PARTIES, VOUS ACCEPTEZ DE SOUMETTRE ET DE CONSENTIR À LA JURIDICTION PERSONNELLE ET EXCLUSIVE ET AU LIEU EXCLUSIF DES TRIBUNAUX D'ÉTAT ET FÉDÉRAUX SITUÉS DANS LE COMTÉ DE SAN FRANCISCO, EN CALIFORNIE.

[7. Dispositions diverses](#7-miscellaneous-terms)
----------

Vous acceptez de ne pas vous présenter en tant qu'employé, représentant ou agent de GitHub (sauf, bien sûr, si vous êtes réellement employé par GitHub).

Nous nous réservons le droit d'annuler l'Événement ou tout événement connexe à tout moment, pour quelque raison que ce soit, et sans responsabilité ni préjudice.

Toute défaillance de GitHub d’exercer ou d’appliquer un droit ou une disposition des présentes conditions ne constitue pas une renonciation à ce droit ou cette disposition. Si une disposition de ces conditions est jugée inapplicable ou invalide, cette disposition sera limitée ou supprimée dans la mesure minimale nécessaire pour que les conditions de l'événement restent par ailleurs pleinement en vigueur et exécutoires.

Les vues exprimées par tout participant à l’événement, intervenant, exposant ou commanditaire ne sont pas nécessairement celles de GitHub. Toutes les personnes présentes, intervenants, exposants et commanditaires sont uniquement responsables du contenu de toutes les présentations et de tout autre matériel utilisé durant l’événement.

GitHub se réserve le droit de mettre à jour ces conditions d’événement à sa seule discrétion et sans préavis. Ces conditions d’événement s’appliquent à tous les participants à l’événement (personnes présentes, intervenants, commanditaires, exposants, personnel et équipage). Vous êtes invité à consulter régulièrement ces conditions d’événement.

Ces conditions d’événement ont été mises à jour pour la dernière fois le 7 février 2024.
