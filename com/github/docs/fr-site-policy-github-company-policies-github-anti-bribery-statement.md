Déclaration anti-corruption GitHub - Documentation GitHub(function(){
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
4. Déclaration anti-corruption GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Déclaration anti-corruption GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-company-policies/github-anti-bribery-statement)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-company-policies%2Fgithub-anti-bribery-statement.md)

Dans cet article
----------

* [Politiques GitHub interdisant la corruption](#github-policies-prohibiting-bribery)

* [Formation pour nos employés](#training-for-our-employees)

* [Engager nos partenaires](#engaging-our-partners)

GitHub respecte notre engagement envers des pratiques commerciales éthiques, notamment en interdisant les pots-de-vin et la corruption. Comme l'explique [Transparency International](https://www.transparency.org/what-is-corruption), les coûts de la corruption sont :

* **politiques**, en posant un obstacle majeur à la démocratie et à l'État de droit ;
* **économiques**, en épuisant la richesse nationale ;
* **sociaux**, en sapant la confiance des gens dans la société politique, les institutions et les dirigeants ; et
* **environnementaux**, en facilitant la non-application des lois et réglementations environnementales.

[Politiques GitHub interdisant la corruption](#github-policies-prohibiting-bribery)
----------

GitHub rend notre engagement anti-corruption clair dans un certain nombre de politiques d'entreprise. En tant que membre de la famille Microsoft, GitHub s'engage également à respecter la politique anti-corruption de Microsoft, qui s'applique à tous les employés et sous-traitants de GitHub, en plus des politiques décrites ici.

Le **Code de déontologie** de GitHub interdit aux employés et aux sous-traitants de se livrer à des pratiques de corruption ou d'y contribuer, et établit des exigences en matière de tenue de registres :

>
>
> Vous ne devez jamais payer, offrir de payer, promettre de payer, inciter, accepter ou autoriser le paiement de quoi que ce soit d'autre de valeur, à qui que ce soit - y compris à toute personne en position de pouvoir ou d'autorité, telle que des représentants du gouvernement, ou dans des transactions commerciales - afin d'obtenir ou de conserver des affaires, ou d'obtenir tout autre avantage indu pour GitHub ou Microsoft. Vous ne devez pas non plus solliciter ou accepter un pot-de-vin, un pot-de-vin ou tout autre paiement en espèces inapproprié. ... Les [employés de GitHub] sont tenus de tenir des registres précis de toutes les transactions impliquant des dépenses effectuées au nom de GitHub (par exemple, en conservant les reçus et en fournissant des descriptions précises de vos dépenses) ou de toute autre transaction impliquant la cession ou le transfert des actifs de GitHub. De telles actions sont requises par le US Foreign Corrupt Practices Act, le Royaume-Uni Bribery Act de 2010 et les lois anti-corruption d'autres juridictions dans lesquelles GitHub fait des affaires et sont tout simplement la bonne chose à faire.
>
>

Le code d'éthique de GitHub détaille certaines situations, notamment les cadeaux, les voyages et les divertissements ; faciliter les paiements ; dons de bienfaisance ; emplois ; et travailler avec des représentants, ainsi que sur qui est considéré comme un fonctionnaire du gouvernement.

Les normes de conduite de GitHub interdisent :

>
>
> Soudoyer des représentants du gouvernement ou d'autres personnes pour obtenir un avantage injuste et accepter des pots-de-vin de n'importe qui.
>
>

La **Politique en matière de cadeaux et de divertissements** de GitHub explique que la corruption n'est pas autorisée dans le cadre de voyages ou de divertissements, et fournit des exemples pour illustrer un comportement inapproprié. La politique décrit les cadeaux, les frais de voyage et de divertissement appropriés et inappropriés ; les processus de l'entreprise pour les cadeaux par les administrateurs, dirigeants, employés et agents de GitHub et les exigences en matière de tenue de registres, les sanctions ; et le signalement des infractions. Il comprend des seuils monétaires clairs pour les cadeaux ainsi que des limites annuelles, avec des exceptions limitées pour les cadeaux approuvés par la direction appropriée. La politique est claire et facilement accessible aux employés et sous-traitants de GitHub.

[Formation pour nos employés](#training-for-our-employees)
----------

Les employés de GitHub sont tenus de participer à une formation sur la corruption, y compris les pots-de-vin. Nous proposons également des formations supplémentaires pour les personnes et les équipes particulièrement concernées, telles que notre équipe de vente. La formation explique les éléments pertinents du US Foreign Corrupt Practices Act et du UK Bribery Act de 2010 au Royaume-Uni. Par exemple :

* Définition et effets structurels de la corruption
* Qui est couvert, y compris
  * Agents publics ou autres personnes en position de pouvoir
  * les tiers

* Quel type d'activité est couvert, y compris
  * Espèces, cadeaux, voyages et divertissements
  * Les paiements de facilitation
  * Dons caritatifs et parrainage

* Dans quel but, y compris
  * intention
  * Avantage ou influence indu

* Diligence raisonnable et drapeaux rouges
* Exigences en matière de tenue de dossiers

En outre, la formation couvre les politiques internes de GitHub relatives à la lutte contre la corruption et les pots-de-vin, y compris notre politique de non-représailles (lanceur d'alerte).

Alors que le US FCPA se concentre sur les interactions avec les représentants du gouvernement, le Royaume-Uni La loi sur la corruption est plus large et s'étend à la corruption de n'importe qui, qu'il s'agisse ou non d'un fonctionnaire. Les deux lois peuvent s'étendre aux actions de GitHub ailleurs dans le monde. Les politiques de GitHub interdisent de corrompre qui que ce soit, partout dans le monde.

[Engager nos partenaires](#engaging-our-partners)
----------

* Les accords de **revente standard de GitHub avec les Partenaires de Distribution** incluent des clauses anticorruption obligatoires. À l'avenir, GitHub exige désormais de nos partenaires de distribution qu'ils s'engagent à se conformer à cette déclaration anticorruption.
* À l'avenir, les **contrats fournisseurs** de GitHub exigeront désormais un engagement à respecter le Code de Conduite des Fournisseurs de Microsoft ou la présente Déclaration anticorruption.
