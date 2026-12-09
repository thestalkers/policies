Déclaration de GitHub contre l'esclavage moderne et le travail des enfants - Documentation GitHub(function(){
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
4. Déclaration de GitHub contre l'esclavage moderne et le travail des enfants

[Site policy](/fr/site-policy)
----------

Dans cet article

Déclaration de GitHub contre l'esclavage moderne et le travail des enfants
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-company-policies/github-statement-against-modern-slavery-and-child-labor)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-company-policies%2Fgithub-statement-against-modern-slavery-and-child-labor.md)

Dans cet article
----------

* [La structure, les activités et les chaînes d'approvisionnement de GitHub](#githubs-structure-business-and-supply-chains)

* [Politiques relatives à l'esclavage moderne et au travail des enfants](#policies-in-relation-to-modern-slavery-and-child-labor)

* [Législation et pratiques du travail](#labor-laws-and-practices)

* [Processus de diligence raisonnable concernant l'esclavage moderne et le travail des enfants dans ses activités et ses chaînes d'approvisionnement](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)

* [Endroits dans les activités et les chaînes d'approvisionnement de GitHub où il existe un risque d'esclavage moderne et de travail des enfants, et mesures prises par GitHub pour évaluer et gérer ce risque](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)

* [Efficacité à garantir que ni l'esclavage moderne ni le travail des enfants ne se produisent dans les activités ou les chaînes d'approvisionnement de GitHub](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)

* [Formation du personnel de GitHub sur l'esclavage moderne et la traite des êtres humains](#training-for-github-staff-about-modern-slavery-and-human-trafficking)

*Déclaration 2018*

Selon l'Organisation internationale du travail (OIT), [40 millions de personnes ont été victimes d'esclavage moderne et 152 millions d'enfants ont été soumis au travail](https://www.ilo.org/global/about-the-ilo/newsroom/news/WCMS_574717/lang--en/index.htm) dans le monde en 2016. Selon les [rapports de l'OIT](https://www.ilo.org/topics-and-sectors/forced-labour-modern-slavery-and-trafficking-persons) :

* 1 victime sur 4 de l'esclavage moderne est un enfant.
* Sur les 24,9 millions de personnes piégées dans le travail forcé, 16 millions de personnes sont exploitées dans le secteur privé comme le travail domestique, la construction ou l'agriculture ; 4,8 millions de personnes victimes d'exploitation sexuelle forcée et 4 millions de personnes soumises au travail forcé imposé par les autorités de l'État.
* Les femmes et les filles sont touchées de manière disproportionnée par le travail forcé, représentant 99 % des victimes dans l'industrie du sexe et 58 % dans les autres secteurs.

GitHub déplore la présence et la persistance de l'esclavage moderne et du travail des enfants, et prend au sérieux sa responsabilité de veiller à ce que ni l'esclavage moderne ni le travail des enfants n'aient lieu dans sa chaîne d'approvisionnement ou dans aucune partie de son activité. ("L'esclavage moderne » dans cette déclaration fait référence à l'esclavage, au travail forcé ou obligatoire, à la traite, à la servitude et aux travailleurs emprisonnés, sous contrat ou asservis. Le « travail des enfants » désigne le travail effectué par une personne de moins de 16 ans, ou de moins de 14 ans pour des travaux légers, à condition qu'il ne soit pas limité à des périodes qui interfèrent avec la scolarité de l'enfant et non dans des conditions qui interfèrent avec la santé ou le bien-être de l'enfant. .)

Conformément à la [loi britannique sur l'esclavage moderne](https://www.legislation.gov.uk/ukpga/2015/30/section/54/enacted) (UK Modern Slavery Act) et au [Protocole de 2014 de l'OIT ajouté à sa Convention sur le travail forcé](https://www.ilo.org/dyn/normlex/en/f?p=NORMLEXPUB:12100:0::NO::P12100_ILO_CODE:P029), la [Déclaration de l'OIT relative aux principes et droits fondamentaux au travail](https://www.ilo.org/ilo-declaration-fundamental-principles-and-rights-work)) et la [cible 8.7 des Objectifs de développement durable des Nations unies](https://sdgs.un.org/goals/goal8), la présente Déclaration 2018 contre l'Esclavage moderne et le Travail des Enfants (la « Déclaration ») décrit les mesures prises par GitHub pour empêcher l'esclavage moderne et le travail des enfants dans son activité ou sa chaîne d'approvisionnement.

[La structure, les activités et les chaînes d'approvisionnement de GitHub](#githubs-structure-business-and-supply-chains)
----------

GitHub est une plate-forme de développement de logiciels dont le siège est à San Francisco, et des employés et sous-traitants travaillant dans de nombreux pays.

Tous les employés de GitHub et les entrepreneurs individuels indépendants sont volontaires et volontaires. GitHub a une main-d'œuvre largement répartie et s'efforce de fournir une rémunération et des avantages compétitifs à ses employés et sous-traitants, quel que soit leur emplacement. Cela est vrai que nous embauchions des entrepreneurs indépendants directement ou par l'intermédiaire d'un intermédiaire.

GitHub ne fabrique ni ne produit de matériel, et GitHub n'utilise pas non plus d'agences de recrutement pour les types de services souvent fournis par les travailleurs migrants. La nature des activités de GitHub ne le soumet pas à des changements soudains de la charge de travail ou des pressions sur les prix, qui stimulent souvent la demande de pratiques qui augmentent le risque de travail forcé dans les chaînes d'approvisionnement, telles que les heures supplémentaires forcées.

GitHub propose des logiciels gratuits et payants et des logiciels Web en tant que service à des clients du monde entier. Les produits de GitHub incluent :

* GitHub.com : plateforme de collaboration et d'hébergement de code basée sur le Web
* GitHub Enterprise : logiciel de collaboration et d'hébergement de code sur site
* Electron : cadre pour l'écriture d'applications de bureau multiplateformes
* GitHub Desktop : application de bureau pour accéder à GitHub.com et à GitHub Enterprise

La chaîne d'approvisionnement de GitHub se compose de biens et services pour nos produits et opérations, y compris les services informatiques, la planification d'événements, l'achat d'articles de vente au détail et promotionnels, les fournitures de bureau et la location d'installations telles que des bureaux et des centres de données.

[Politiques relatives à l'esclavage moderne et au travail des enfants](#policies-in-relation-to-modern-slavery-and-child-labor)
----------

### [Esclavage moderne et travail des enfants](#modern-slavery-and-child-labor) ###

**Le Code de déontologie de GitHub** interdit d'utiliser, de participer, de soutenir ou de tolérer sciemment l'esclavage moderne (esclavage, travail forcé ou obligatoire, traite des êtres humains, servitude ou travailleurs emprisonnés, mis sous contrat ou asservis) ou le travail des enfants dans ses opérations d'entreprise. Tout employé ou sous-traitant de GitHub qui enfreint cette interdiction sera passible de licenciement ou de relation commerciale.

**Les Règles de Bonne Conduite de GitHub** interdisent les comportements dangereux et illégaux, y compris l'utilisation de l'esclavage moderne, la participation, le soutien ou la tolérance de cette activité (l'esclavage, le travail forcé ou obligatoire, la traite des êtres humains, la servitude ou les travailleurs emprisonnés, mis sous contrat ou asservis) ou le travail des enfants.

GitHub respecte les lois interdisant la traite des êtres humains et le travail des enfants dans les juridictions dans lesquelles elle opère, y compris l'[U.S. Federal Acquisition Regulation 22.17 sur la lutte contre la traite des êtres humains](https://www.govinfo.gov/content/pkg/CFR-2009-title48-vol1/pdf/CFR-2009-title48-vol1-part22-subpart22-17.pdf).

En outre, GitHub a établi un partenariat avec le programme FairHotel, ce qui signifie que GitHub encourage ses employés à choisir des hôtels approuvés par FairHotel, où les travailleurs bénéficient de salaires équitables, d'avantages sociaux adéquats et d'une voix au travail. Être un partenaire FairHotel signifie également que GitHub fournit des affaires aux hôtels en tant qu'employeur équitable.

À l'avenir, GitHub communiquera cette déclaration à tous les employés, sous-traitants et fournisseurs, y compris les recruteurs et les agences de placement. De plus, GitHub développe une formation pour tous les employés de GitHub sur l'esclavage moderne et le travail des enfants. GitHub publie sa Déclaration contre l'Esclavage moderne et le Travail des Enfants.

GitHub a une politique de non-représailles pour signaler les problèmes liés au lieu de travail. Conformément à cette déclaration, GitHub permet aux employés et aux sous-traitants de signaler des problèmes concernant l'esclavage moderne et le travail des enfants sans crainte de représailles.

[Législation et pratiques du travail](#labor-laws-and-practices)
----------

Les pratiques de travail de GitHub sont

**justes** :

* GitHub verse à ses employés et sous-traitants un salaire équitable, conformément aux salaires légaux applicables
* GitHub maintient des conditions de travail humaines
* GitHub n’exige pas des travailleurs qu’ils dépassent le nombre maximal d’heures de travail quotidien fixé par les lois ou réglementations locales et nationales
* GitHub paie ses employés et sous-traitants en temps opportun, avec des documents (tels qu'un talon de paie) indiquant la base sur laquelle ils sont payés, et conserve les dossiers des employés conformément aux lois locales et nationales

**humaines et éthiques** :

* GitHub utilise uniquement du travail volontaire
* GitHub interdit le travail des enfants
* GitHub n’emploie pas de châtiments corporels ni de violence physique
* GitHub ne tolère pas le harcèlement ou la discrimination illégale au sein de la main-d'œuvre ou du lieu de travail

**respectueuses** :

* GitHub protège les droits de ses employés à la liberté d'association et à la négociation collective conformément aux exigences légales, y compris pour publier des avis juridiques sur les droits des employés en vertu de la loi nationale sur les relations de travail
* GitHub offre des avantages aux employés égaux ou supérieurs aux niveaux attendus dans l'industrie
* GitHub encourage les employés à signaler toute plainte sur le lieu de travail et ne tolère pas les représailles pour avoir signalé

[Processus de diligence raisonnable concernant l'esclavage moderne et le travail des enfants dans ses activités et ses chaînes d'approvisionnement](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)
----------

GitHub évalue ses activités et sa chaîne d'approvisionnement pour détecter les risques liés à l'esclavage moderne et au travail des enfants. S'appuyant sur l'expertise interne et externe en matière de droits de l'homme, GitHub s'est engagé dans une analyse interfonctionnelle (y compris la politique, le juridique, l'approvisionnement, les finances et les opérations, en particulier les ressources humaines) pour déterminer où les services de main-d'œuvre existent dans son entreprise et sa chaîne d'approvisionnement et pour identifier les potentiels risques liés à l'esclavage moderne et au travail des enfants. GitHub donne la priorité aux domaines où ces risques pourraient être plus importants en termes de gravité, d'échelle ou de probabilité pour une diligence raisonnable, une surveillance et une vérification accrues. GitHub continue d'examiner où les risques peuvent survenir et comment les traiter. De plus, GitHub obtient désormais l'assurance de ses fournisseurs qu'ils ont des pratiques conformes à la présente Déclaration, notamment en se conformant aux lois relatives à l'esclavage moderne ou au travail des enfants.

[Endroits dans les activités et les chaînes d'approvisionnement de GitHub où il existe un risque d'esclavage moderne et de travail des enfants, et mesures prises par GitHub pour évaluer et gérer ce risque](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)
----------

GitHub n'a identifié aucun fournisseur à haut risque ; cependant, l'esclavage moderne ou le travail des enfants seraient plus susceptibles de se produire avec des fournisseurs de services impliquant du travail manuel, tels que le soutien aux événements, la construction, les services d'installations et les services de restauration. GitHub auditera ses fournisseurs existants et demandera à ceux qui se trouvent dans ces zones à haut risque de confirmer qu'ils fournissent des services conformes à la présente déclaration.

Bien que GitHub n'ait connaissance d'aucun cas réel ou présumé d'esclavage moderne ou de travail des enfants dans son entreprise ou sa chaîne d'approvisionnement, et n'ait aucune base crédible pour croire que cela se produit, GitHub s'engage à fournir des recours si GitHub lui-même devait directement causer l'esclavage moderne ou le travail des enfants et à la résolution de schémas plus larges de non-conformité à la présente Déclaration causés par des lacunes dans les systèmes ou processus de GitHub. La réparation de GitHub aux victimes individuelles comprendrait des protocoles pour une action immédiate appropriée pour éliminer l'esclavage moderne et les pratiques de travail des enfants, ainsi que des ressources pour des services aux victimes raisonnables et appropriés conçus pour compenser le préjudice subi.

[Efficacité à garantir que ni l'esclavage moderne ni le travail des enfants ne se produisent dans les activités ou les chaînes d'approvisionnement de GitHub](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)
----------

GitHub respecte et continuera de respecter les lois relatives à l'esclavage moderne et au travail des enfants.

À l'avenir, GitHub exige désormais de ses fournisseurs qu'ils se conforment à cette déclaration, ainsi qu'aux lois relatives à l'esclavage moderne et au travail des enfants. Désormais, GitHub demande également à ses fournisseurs de :

* ne pas utiliser, participer, soutenir ou tolérer l'esclavage moderne ou le travail des enfants ;
* ne pas utiliser de pratiques de recrutement ou d'engagement trompeuses ou frauduleuses pour les employés ou les contractuels ;
* ne pas facturer aux employés ou aux contractuels des frais de recrutement ou d'engagement ;
* ne pas détruire, dissimuler, confisquer ou refuser d'une autre manière l'accès d'un employé ou d'un contractuel à son passeport, son permis de conduire ou tout autre document d'identité ;
* nous permettre de résilier nos accords avec eux pour toute violation de ses obligations liées à l'esclavage moderne ou au travail des enfants ; et
* réparer tout préjudice causé à tout travailleur soumis à une forme quelconque d'esclavage moderne ou de travail des enfants, si la loi l'exige.

De plus, GitHub encourage fortement ses fournisseurs à :

* mener des processus de diligence raisonnable contre l'esclavage moderne et le travail des enfants, y compris des évaluations des risques, pour leurs fournisseurs ;
* prendre des mesures pour traiter les risques identifiés ; et
* utiliser un langage similaire contre l'esclavage moderne et le travail des enfants avec leurs fournisseurs.

Les instructions d'approvisionnement de GitHub aux employés effectuant des achats de l'entreprise incluent désormais une référence à l'obligation pour les fournisseurs de se conformer au Code de conduite des fournisseurs de Microsoft ou à la présente Déclaration.

[Formation du personnel de GitHub sur l'esclavage moderne et la traite des êtres humains](#training-for-github-staff-about-modern-slavery-and-human-trafficking)
----------

GitHub développe une formation moderne sur l'esclavage et le travail des enfants qui sera obligatoire pour tous les employés, en vue des activités et de la chaîne d'approvisionnement de GitHub. GitHub mettra l'accent sur les fournisseurs fournissant des services impliquant du travail manuel, tels que l'assistance aux événements, la construction, les services d'installations et les services de restauration, en tant que domaines de risque potentiel plus élevé.

**Le conseil d'administration de GitHub a approuvé cette déclaration. Consultez une [copie de cette déclaration signée par le directeur de la stratégie et le conseiller juridique général de GitHub (PDF)](/assets/images/help/site-policy/github-statement-against-modern-slavery-and-child-labor.pdf).**
