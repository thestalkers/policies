Politique relative aux cadeaux et aux divertissements de GitHub - Documentation GitHub(function(){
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
4. Politique relative aux cadeaux et aux divertissements de GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Politique relative aux cadeaux et aux divertissements de GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-company-policies/github-gifts-and-entertainment-policy)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gifts-and-entertainment-policy.md)

Dans cet article
----------

* [Politiques de l'entreprise](#company-policies)

* [Exemples de cadeaux acceptables et inacceptables](#examples-of-acceptable-and-unacceptable-gifts)

* [Procédure](#process)

* [Conséquences](#consequences)

* [Informations complémentaires](#more-information)

GitHub reconnaît que notre entreprise repose sur des relations positives et transparentes. Alors que les interactions informelles et les échanges de cadeaux peuvent faire partie du développement de ces relations et peuvent même être considérés comme coutumiers dans certains pays, nous devons nous assurer que nous respectons les lois anti-corruption. Nous avons l'obligation légale de nous comporter de manière éthique, notamment en n'utilisant pas ces interactions pour créer un avantage particulier ou influencer une transaction.

[Politiques de l'entreprise](#company-policies)
----------

Pour rappel, notre Code de déontologie précise :

>
>
> Vous ne devez jamais payer, offrir de payer, promettre de payer, inciter, accepter ou autoriser le paiement de quoi que ce soit d'autre de valeur, à qui que ce soit - y compris à toute personne en position de pouvoir ou d'autorité, telle que des représentants du gouvernement, ou dans des transactions commerciales - afin d'obtenir ou de conserver des affaires, ou d'obtenir tout autre avantage indu pour GitHub ou Microsoft. Vous ne devez pas non plus solliciter ou accepter un pot-de-vin, un pot-de-vin ou tout autre paiement en espèces inapproprié. ... Les [employés de GitHub] sont tenus de tenir des registres précis de toutes les transactions impliquant des dépenses effectuées au nom de GitHub (par exemple, en conservant les reçus et en fournissant des descriptions précises de vos dépenses) ou de toute autre transaction impliquant la cession ou le transfert des actifs de GitHub. De telles actions sont requises par le US Foreign Corrupt Practices Act, le Royaume-Uni Bribery Act de 2010 et les lois anti-corruption d'autres juridictions dans lesquelles GitHub fait des affaires et sont tout simplement la bonne chose à faire.
>
>

Le code d'éthique de GitHub détaille certaines situations, notamment les cadeaux, les voyages et les divertissements ; faciliter les paiements ; dons de bienfaisance ; emplois ; et travailler avec des représentants, ainsi que sur qui est considéré comme un fonctionnaire du gouvernement.

Nos normes de conduite interdisent :

>
>
> Soudoyer des représentants du gouvernement ou d'autres personnes pour obtenir un avantage injuste et accepter des pots-de-vin de n'importe qui.
>
>

Cela signifie non seulement qu'aucun argent ou équivalent en espèces de quelque nature que ce soit, mais rien de valeur, ne doit être donné à quiconque (y compris les fonctionnaires, les représentants du gouvernement ou toute personne en position de pouvoir ou d'autorité, ainsi que les personnes n'appartenant à aucun de ces positions privilégiées) afin de les influencer ou prises à quiconque pour influencer GitHub. Une telle activité est interdite par la loi américaine sur les pratiques de corruption à l'étranger et les lois britanniques anti-corruption, qui régissent toutes deux les actions de GitHub à l'échelle mondiale.

[Exemples de cadeaux acceptables et inacceptables](#examples-of-acceptable-and-unacceptable-gifts)
----------

Alors, que signifie « de valeur" ? Gardez à l'esprit qu'aucun cadeau n'est acceptable pour les représentants du gouvernement (ok, peut-être des autocollants). Vous devriez toujours leur demander ce que leurs politiques autorisent et interdisent. Mais en cas de doute, veuillez l'exécuter par Legal pour vous en assurer. Par exemple, de nombreux membres du Congrès américain ne vous laisseront pas les emmener dîner et payer.

Comme pour les autres clients ou clients potentiels, certaines choses peuvent sembler anodines mais avoir une grande valeur pour quelqu'un d'autre. Par exemple, bien que cela ne vous semble pas très important d'embaucher la fille de votre ami comme stagiaire, cela pourrait être d'une grande valeur pour lui. Mais si elle n'est pas qualifiée et que vous tirez les ficelles pour que cela se produise, alors ce n'est pas correct. De plus, si l'intention est d'influencer indûment, quelque chose, aussi minime soit-il, pourrait être considéré comme « ayant de la valeur ».

\_Voici quelques autres exemples non acceptables :\_

* Billet d'avion en première classe vers les bureaux de GitHub pour les réunions de la direction ✈️+🍾
* Visites guidées de vignobles 🍷
* Recommander l'enfant d'un ami à une école privée prestigieuse pour y être admis 🎓
* Des billets pour Disneyland 👸, la Coupe du monde de football 🥅, les Jeux olympiques 🏅, etc.
* Un futbol ⚽️ dédicacé par un joueur célèbre
* Une contribution à une association caritative

\_Voici des exemples qui sont en fait acceptables pour les clients ou les clients potentiels :\_

* Guirlande
* Billet d'avion en classe économique vers les bureaux de GitHub pour les briefings exécutifs ✈️
* Billets type gradins pour un événement sportif ⚾️
* Un dîner en ville à un prix raisonnable 🍽
* Une petite boîte de chocolats en guise de remerciement de fin d'année 🍫

Tout ce qui précède s'applique aussi *aux* pots-de-vin. Donc, si un fournisseur ou un fournisseur potentiel vous envoie quelque chose « de valeur », ne l'acceptez pas, ou au moins faites-le passer par le service juridique avant de le faire.

[Procédure](#process)
----------

Si vous prévoyez d'offrir ou d'accepter un cadeau informel (qui ne fait pas partie de nos articles promotionnels comme des t-shirts et des autocollants), veuillez vous assurer de suivre le processus ci-dessous.

Gardez à l'esprit que ce qui est un montant acceptable peut varier. Par exemple, dépenser $50 pour le dîner peut être considéré comme beaucoup d'argent dans certains pays, mais pas autant dans d'autres. Alors, en cas de doute, demandez !

1. De manière générale, pour toute dépense dépassant $150, vous aurez besoin de l'approbation (à chaque fois) du service juridique par écrit. Et pour tout cadeau que vous recevez dépassant $150, vous devrez le signaler (à chaque fois) au service juridique par écrit. (Le service juridique ne fait que peser sur la question de la corruption. Vous devrez peut-être encore vérifier auprès des Finances pour d'autres raisons.)

2. Lorsque vous soumettez votre note de frais pour remboursement, veuillez :

   * Indiquez le destinataire et le but du don dans les notes ;
   * Inclure une copie de l'approbation par e-mail

[Conséquences](#consequences)
----------

Que se passe-t-il si vous ne suivez pas la politique et que GitHub finit par payer pour qu'un client potentiel et sa famille voyagent en première classe vers le Japon et assistent aux Jeux olympiques de Tokyo ? Ou si vous déposez une valise d'euros pour un fonctionnaire du gouvernement dans un casier de gare pré-arrangé ?

AMENDES et PRISON. Pas nécessairement uniquement pour GitHub non plus. Vous pourriez passer vous-même quelques années en prison, et peu importe si le client a déjà soumis une commande à GitHub après son voyage au Japon ou si le représentant du gouvernement a même ramassé la valise d'argent. En fait, il importe peu que vous ayez réellement *versé* un pot-de-vin. Nonobstant Yoda, c'est l'essai qui compte.

[Informations complémentaires](#more-information)
----------

Pour plus d'informations et de contexte sur les règles, la mise en œuvre des principes de protection des informations personnelles et les sanctions, le [Resource Guide to the U.S. Foreign Corrupt Practices Act](https://www.justice.gov/sites/default/files/criminal-fraud/legacy/2015/01/16/guide.pdf) constitue une excellente ressource.
