Conditions d'utilisation de la place de marché GitHub - Documentation GitHub(function(){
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
4. Conditions d'utilisation de la place de marché GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Conditions d'utilisation de la place de marché GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-marketplace-terms-of-service)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-marketplace-terms-of-service.md)

Dans cet article
----------

* [A. Conditions d'utilisation de GitHub.com](#a-githubcoms-terms-of-service)

* [B. Conditions d'utilisation](#b-use-requirements)

* [C. Produits pour développeurs et fournisseurs de produits](#c-developer-products-and-product-providers)

* [D. Paiement, calendrier de facturation et annulation](#d-payment-billing-schedule-and-cancellation)

* [E. Vos données et la politique de confidentialité de GitHub](#e-your-data-and-githubs-privacy-policy)

* [F. Droits sur les produits développés](#f-rights-to-developer-products)

* [G. Mises à jour des produits pour développeurs](#g-updates-to-developer-products)

* [H. Blocage du produit du développeur](#h-developer-product-blocking)

* [I. Avertissement ; limitation de responsabilité ; libération et indemnisation](#i-disclaimer-limitation-of-liability-release-and-indemnification)

* [J. Divers](#j-miscellanea)

Bienvenue sur GitHub Marketplace ("Marketplace ») ! Nous sommes heureux que vous soyez ici. Veuillez lire attentivement ces conditions d'utilisation ("Conditions du marché ») avant d'accéder ou d'utiliser GitHub Marketplace. GitHub Marketplace est une plate-forme qui vous permet de sélectionner des applications ou des actions de développeur (gratuites ou payantes) pouvant être utilisées avec votre compte GitHub.com ("Produits de développement »). Bien qu'offerts par GitHub, Inc. ("GitHub », « nous », « nous »), les Produits développés peuvent être développés et maintenus par GitHub ou par des fournisseurs de logiciels tiers. Votre sélection ou votre utilisation des produits développés est soumise aux présentes conditions du marché et à tous les frais applicables, et peut nécessiter que vous acceptiez des conditions supplémentaires fournies par le concédant de licence tiers de ce produit développé (le « fournisseur de produit »). Votre utilisation de GitHub Models est soumise aux [conditions de GitHub pour les produits et fonctionnalités supplémentaires](/fr/site-policy/github-terms/github-terms-for-additional-products-and-features).

En utilisant Marketplace, vous acceptez d'être lié par les présentes Conditions de Marketplace.

Date d’entrée en vigueur : 27 avril 2026

[A. Conditions d'utilisation de GitHub.com](#a-githubcoms-terms-of-service)
----------

Marketplace est fournie par GitHub et est régie par ces conditions de Marketplace combinées avec votre contrat principal avec nous : les [conditions d’utilisation gitHub](/fr/site-policy/github-terms/github-terms-of-service) ou le contrat client GitHub, ou les [conditions d’utilisation du service](/fr/site-policy/github-terms/github-corporate-terms-of-service) d’entreprise GitHub ou d’autres contrats GitHub hérités, ou un contrat de licence en volume Microsoft. Si vous configurez les produits développés pour fonctionner avec un ou plusieurs comptes sur le site Web GitHub.com, votre utilisation des produits développés sera également régie par vos conditions GitHub applicables. Tous les termes en majuscules non définis dans ce document seront définis dans vos Conditions GitHub applicables.

Vous ne pouvez pas utiliser un produit développé pour enfreindre vos conditions GitHub applicables. Bon nombre de ces produits développés sont utilisés exclusivement pour effectuer des tâches automatisées. En outre, plusieurs Utilisateurs peuvent diriger les actions d'un Produit Développé. Toutefois, si vous achetez et/ou configurez un produit développé sur votre compte, ou si vous êtes propriétaire d'un compte avec un produit développé intégré, vous serez alors responsable des actions du produit développé effectuées sur ou via votre compte.

[B. Conditions d'utilisation](#b-use-requirements)
----------

Pour utiliser Marketplace, vous devez avoir 13 ans ou plus (si vous vivez aux États-Unis ; si vous vivez dans un autre pays, vous devez vous conformer aux lois sur l'âge minimum de votre pays), avoir un compte GitHub valide et avoir accepté vos conditions GitHub applicables et les présentes conditions du marché.

Si vous acceptez ces conditions du marché au nom d'une entreprise, d'une organisation ou d'une autre entité juridique, vous déclarez que vous avez le pouvoir de lier cette entité, ses sociétés affiliées et tous les utilisateurs qui accèdent au marché en son nom à ces conditions du marché. . Si vous n'êtes pas autorisé, vous ne devez pas accepter les présentes conditions du marché et vous ne pouvez pas utiliser les services du marché.

[C. Produits pour développeurs et fournisseurs de produits](#c-developer-products-and-product-providers)
----------

Si vous installez et/ou achetez un produit développé, vous achetez les produits développés auprès de GitHub et vous devez effectuer les paiements correspondants directement à GitHub. Cependant, vous recevez l'accès et les droits d'utilisation de ce produit développé d'un fournisseur de produit, et non de GitHub (sauf s'il s'agit d'un produit développé appartenant à GitHub). Le fournisseur de produits est seul responsable du produit développé qu'il fournit, de son contenu et de toute réclamation que vous ou toute autre partie pourriez avoir concernant ce produit développé ou votre utilisation de ce produit développé.

Nous ne sommes pas partie à l'accord entre vous et le fournisseur de produit en ce qui concerne ce produit développé. Nous ne sommes pas responsables de ce Produit Développé, de son contenu ou de toute réclamation que vous ou toute autre partie pourriez avoir concernant ce Produit Développé ou votre utilisation de ce Produit Développé. Cependant, nous sommes un tiers bénéficiaire de l'accord entre vous et le fournisseur de produit pour chaque produit développé, et nous aurons le droit (et serons réputés avoir accepté le droit) de faire appliquer cet accord contre vous en tant que tiers bénéficiaire. .

[D. Paiement, calendrier de facturation et annulation](#d-payment-billing-schedule-and-cancellation)
----------

Tous les paiements pour les produits développés passeront par GitHub. Les conditions de votre paiement et les frais seront régis par la [Section L. Paiement](/fr/site-policy/github-terms/github-terms-of-service#l-payment) ou la section analogue de vos Conditions GitHub applicables. En utilisant le Marketplace, vous acceptez de payer à GitHub tous les frais encourus dans le cadre de votre achat du Produit développé. Chaque achat est un contrat électronique entre vous et GitHub, et vous et le fournisseur de produit. Vous êtes responsable de nous fournir un moyen de paiement valide pour les achats de produits développés. Si vous achetez uniquement des produits développés gratuits, vous n'êtes pas tenu de fournir des informations de paiement.

**Calendrier de Facturation ; Aucun Remboursement.** Votre calendrier de paiement est déterminé par le calendrier de paiement que vous avez choisi lors de la création de votre compte GitHub (par exemple, gratuit, mensuel, annuel). Pour les plans de paiement mensuels ou annuels, les achats sur la Marketplace sont facturés à l'avance sur une base mensuelle ou annuelle respectivement et ne sont pas remboursables. Il n'y aura aucun remboursement ou crédit pour des mois de service partiels, des remboursements de rétrogradation ou des remboursements pour des mois non utilisés ; cependant, le service restera actif pendant toute la durée de la période de facturation payée. Si vous souhaitez annuler les services du produit de développeur, vous pouvez le faire en accédant à vos paramètres dans la barre de navigation globale en haut de l'écran.

Si vous avez une question, un problème ou un litige concernant votre facturation, veuillez nous contacter via le [portail de support GitHub](https://support.github.com/)

[E. Vos données et la politique de confidentialité de GitHub](#e-your-data-and-githubs-privacy-policy)
----------

**Confidentialité**. Lorsque vous sélectionnez ou utilisez un Produit Développeur, GitHub peut partager certaines Informations Personnelles (telles que définies dans la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement)) avec le Fournisseur de Produits (si ces Informations Personnelles sont reçues de votre part) afin de vous fournir le Produit Développeur, quels que soient vos paramètres de confidentialité. Selon les exigences du produit de développeur que vous choisissez, GitHub peut partager aussi peu que votre nom de compte, votre identifiant et votre adresse e-mail principale ou autant que l'accès au contenu de vos référentiels, y compris la possibilité de lire et de modifier vos données privées. Vous pourrez voir l'étendue des autorisations demandées par le produit développé et les accepter ou les refuser lorsque vous lui accorderez l'autorisation via OAuth.

Si vous cessez d'utiliser le produit développé et révoquez l'accès via les paramètres de votre compte, le fournisseur du produit ne pourra plus accéder à votre compte. Le fournisseur de produits est responsable de la suppression de vos informations personnelles de ses systèmes dans la fenêtre définie. Veuillez contacter le fournisseur du produit pour vous assurer que votre compte a été correctement résilié.

**Avertissement sur la sécurité et la confidentialité des données.** Lorsque vous sélectionnez ou utilisez un produit développé, la sécurité du produit développé et la garde de vos données, y compris vos informations personnelles (le cas échéant), relèvent de la responsabilité du fournisseur du produit. Vous êtes responsable de la compréhension des considérations de sécurité et de confidentialité de la sélection ou de l'utilisation du produit développé pour vos propres considérations de conformité et de risque de sécurité et de confidentialité.

[F. Droits sur les produits développés](#f-rights-to-developer-products)
----------

Les droits qui vous êtes accordés pour utiliser tout produit développé vous êtes personnels et ne sont pas transférables à des tiers, tels que vos utilisateurs finaux. Tout droit de fournir ou de revendre des produits développés à des tiers doit être accordé directement par le fournisseur de produits.

[G. Mises à jour des produits pour développeurs](#g-updates-to-developer-products)
----------

De temps à autre, GitHub.com peut vérifier auprès de serveurs distants (hébergés par GitHub ou par des tiers) les mises à jour disponibles pour les produits développés, y compris, mais sans s'y limiter, les corrections de bogues ou les fonctionnalités améliorées. Vous acceptez que ces mises à jour soient automatiquement demandées, téléchargées et installées sans autre préavis.

[H. Blocage du produit du développeur](#h-developer-product-blocking)
----------

GitHub peut bloquer un Produit Développé de nos serveurs, ou désactiver sa fonctionnalité, pour des raisons légales ou politiques. Dans le cas où nous devions bloquer ou désactiver un produit développé, nous travaillerons avec le fournisseur du produit pour informer les utilisateurs concernés.

[I. Avertissement ; limitation de responsabilité ; libération et indemnisation](#i-disclaimer-limitation-of-liability-release-and-indemnification)
----------

**Exclusion de responsabilité**. Votre utilisation de Marketplace et de tout produit développé obtenu via Marketplace est à vos risques et périls. En dehors de ce qui est expressément indiqué, GitHub fournit des produits Marketplace et Developer « TELS QUELS » et « TELS QUE DISPONIBLES ». GitHub ne donne ni n'implique aucune garantie ou engagement concernant les produits Marketplace et Developer, y compris, mais sans s'y limiter, les fonctionnalités spécifiques disponibles via les produits Marketplace et Developer, leur fiabilité, leur disponibilité ou leur capacité à répondre à vos besoins.

Nous nous réservons le droit, à tout moment et de temps à autre, de modifier ou d'interrompre, temporairement ou définitivement, Marketplace (ou toute partie de celui-ci) avec ou sans préavis.

**Limitation de responsabilité.** Vous comprenez et acceptez que GitHub ne sera pas responsable envers vous ou un tiers de toute perte de profits, d’utilisation, de clientèle ou de données, ou de tout dommage accessoire, indirect, spécial, consécutif ou exemplaire, quelle qu’en soit l’origine, résultant des éléments suivants : (i) votre utilisation ou votre incapacité à utiliser Marketplace ou tout Produit Développeur ; (ii) toute modification, tout changement de prix, toute suspension ou toute interruption de Marketplace ou des Produits Développeur ; (iii) Marketplace en général ou du logiciel ou des systèmes qui mettent Marketplace à votre disposition ; (iv) l’accès non autorisé à vos transmissions ou données ou les altérations de celles-ci ; (v) les déclarations ou la conduite de tout tiers, Fournisseur de Produits ou Produit Développeur sur Marketplace ; (vi) toute autre interaction d’utilisateur que vous saisissez ou recevez par l’intermédiaire de votre utilisation de Marketplace ; ou (vii) toute autre question relative à Marketplace.

**Décharge et Indemnisation**. Si vous avez un litige avec un ou plusieurs fournisseurs de produits, vous acceptez de libérer GitHub de toutes les réclamations, demandes et dommages (réels et consécutifs) de toute sorte et nature, connus et inconnus, découlant de ou liés de quelque manière que ce soit à de tels différends.

Vous acceptez de nous indemniser, de nous défendre et de nous dégager de toute responsabilité vis-à-vis de toutes les réclamations, responsabilités et dépenses, y compris les honoraires d'avocat, découlant de votre utilisation de Marketplace, y compris, mais sans s'y limiter, votre violation des présentes Conditions de Marketplace., à condition que GitHub (1) vous informe rapidement par écrit de la réclamation, de la demande, de la poursuite ou de la procédure ; (2) vous donne le contrôle exclusif de la défense et du règlement de la réclamation, demande, poursuite ou procédure (à condition que vous ne puissiez régler aucune réclamation, demande, poursuite ou procédure à moins que le règlement libère inconditionnellement GitHub de toute responsabilité) ; et (3) vous fournit toute l'assistance raisonnable, à vos frais.

[J. Divers](#j-miscellanea)
----------

1. **Droit applicable.** Vous acceptez que les présentes conditions du marché et votre utilisation des produits développés soient régies par la loi californienne et que tout litige lié aux produits développés doit être porté devant un tribunal compétent situé à ou à proximité de San Francisco, Californie.

2. **Incessibilité.** GitHub peut céder ou déléguer les présentes Conditions de Marketplace et/ou la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement), en tout ou en partie, à toute personne ou entité à tout moment avec ou sans votre consentement. Vous ne pouvez céder ou déléguer aucun droit ou obligation en vertu des Conditions de la Place de marché ou de la Déclaration de confidentialité sans notre consentement écrit préalable, et toute cession et délégation non autorisées de votre part sont nulles.

3. **Indépendance des clauses, absence de renonciation et maintien en vigueur de certaines clauses.** Si une partie des présentes Conditions du marché est jugée invalide ou inapplicable, cette partie des Conditions du marché sera interprétée pour refléter l'intention initiale des parties. Les parties restantes resteront en vigueur et de plein effet. Le fait que GitHub n’exerce pas ou n’applique pas un droit ou une disposition des présentes Conditions de Marketplace ne constitue pas une renonciation à ce droit ou à cette disposition. Nos droits en vertu des présentes conditions du marché survivront à toute résiliation des présentes conditions du marché.

4. **Aucune modification ; Intégralité de l’Accord.** Les présentes Conditions du Marketplace ne peuvent être modifiées que par un amendement écrit signé par un représentant autorisé de GitHub, ou par la publication par GitHub d'une version révisée. Les présentes Conditions de Marketplace, ainsi que la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement), constituent la déclaration complète et exclusive de l’accord entre vous et nous. Les présentes conditions du marché remplacent toute proposition ou accord préalable oral ou écrit, et toute autre communication entre vous et GitHub concernant l'objet de ces conditions.

5. **Titres des Sections.** Tout au long des présentes Conditions du Marketplace, chaque section comprend les titres des termes et conditions suivants. Ces titres de section ne sont pas juridiquement contraignants.

6. **Stratégies en matière de licences accordées à GitHub.** Les présentes Conditions de Marketplace sont régies par la présente [licence Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Pour plus de détails, reportez-vous à notre [référentiel sur les stratégies du site](https://github.com/github/site-policy#license).

7. **Contactez-nous.** Des questions sur les conditions de la place de marché ? Contactez-nous via le [portail de support GitHub](https://support.github.com/).
