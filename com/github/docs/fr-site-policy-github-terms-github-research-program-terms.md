Conditions du programme de recherche GitHub - Documentation GitHub(function(){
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
4. Conditions du programme de recherche GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Conditions du programme de recherche GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/github-terms/github-research-program-terms)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fgithub-terms%2Fgithub-research-program-terms.md)

Dans cet article
----------

* [A. Vos Commentaires](#a-your-feedback)

* [B. Confidentialité](#b-confidentiality)

* [C. Droits réservés](#c-reservation-of-rights)

* [D. Confidentialité](#d-privacy)

* [E. Conditions relatives aux Services et Logiciels GitHub](#e-github-services-and-software-terms)

* [F. Exclusion de garantie](#f-disclaimer-of-warranties)

* [G. Limitation de responsabilité.](#g-limitation-of-liability)

* [H. Dispositions diverses](#h-miscellaneous)

Bienvenue dans le programme de recherche GitHub (le « Programme ») ! Pour participer, nous aurons besoin que vous acceptiez un ensemble spécial de conditions, l'accord du programme de recherche GitHub ("Accord »).

Cet Accord est un accord légal entre vous ("vous », « votre ») et GitHub, Inc. ("GitHub », « nous » ou « nous »). Assurez-vous de lire attentivement cet accord - vous ne pouvez être un participant au programme que si vous acceptez tous les termes de cet accord. En participant au programme de quelque manière que ce soit - par exemple, en accédant à des informations sur les produits ou services GitHub qui ne sont pas encore disponibles au grand public - vous acceptez d'être lié par tous les termes du présent accord.

[A. Vos Commentaires](#a-your-feedback)
----------

Nous essayons toujours d'améliorer nos produits et services, et vos commentaires en tant que participant au programme nous aideront à le faire. Si vous choisissez de nous donner des idées, du savoir-faire, des algorithmes, des contributions de code, des suggestions, des demandes d'amélioration, des recommandations ou tout autre commentaire sur nos produits ou services via le programme (collectivement, « Commentaires »), nous avons besoin des droits légaux d'utiliser et d'analyser ces informations à ces fins. En jargon juridique, cela signifie que vous accordez à GitHub une licence gratuite, entièrement payée, mondiale, transférable, sous-licenciable, irrévocable et perpétuelle pour mettre en œuvre, utiliser, modifier, exploiter commercialement et/ou incorporer les commentaires dans nos produits, services., et documentation.

[B. Confidentialité](#b-confidentiality)
----------

GitHub peut vous donner accès à des informations spéciales qui ne sont pas disponibles dans le reste du monde dans le but de nous faire part de vos commentaires via le programme (l'"Objectif »). En raison de la nature sensible de ces informations, il est important pour nous de veiller à ce que vous gardiez ces informations secrètes.

Vous acceptez que toute information non publique que nous partageons avec vous ou à laquelle vous pourriez avoir accès en tant que participant au Programme sera considérée comme une information confidentielle de GitHub (collectivement, les « Informations confidentielles »), qu'elles soient marquées ou identifiées comme telles. Vous acceptez de n'utiliser ces informations confidentielles qu'aux fins indiquées ci-dessus, et à aucune autre fin. Vous devez utiliser le même degré de soin que vous le feriez avec vos informations confidentielles, mais pas moins que des précautions raisonnables pour empêcher toute utilisation, divulgation, publication ou diffusion non autorisée de nos informations confidentielles. Vous vous engagez à ne pas divulguer, publier ou diffuser des informations confidentielles à des tiers.

Vous comprenez que la divulgation ou l'utilisation non autorisée de nos informations confidentielles pourrait nous causer un préjudice irréparable et un préjudice important qui pourrait être difficile à quantifier pour nous. En conséquence, vous acceptez que nous ayons le droit de demander une injonction immédiate pour nous assurer que vous respectez le présent accord, en plus de tous les autres droits et recours dont nous pourrions disposer. Si vous êtes tenu par la loi, la réglementation ou une ordonnance exécutoire valide d'un tribunal compétent de divulguer nos informations confidentielles, vous pouvez le faire, mais uniquement si vous nous en informez au préalable et faites de votre mieux pour limiter cette divulgation et pour demander un traitement confidentiel et protecteur de ces informations.

Les obligations de la présente Section 2 ne s'appliquent pas aux informations dont vous pouvez prouver : (i) qu'elles étaient généralement disponibles au public avant que nous ne vous les divulguions ; (ii) qu'elles étaient devenues généralement disponibles au public après que nous vous les avions divulguées, sans action ou inaction de votre part, ou de la part de vos employés ou fournisseurs ; (iii) que vous en aviez connaissance avant que nous ne vous les divulguions ; (iv) qu'elles vous ont été divulguées par un tiers, qui n'avait aucune obligation de confidentialité à son égard ; (v) qu'elles ont été déduites de manière indépendante par vous sans violation d'aucune obligation de confidentialité envers nous ou un tiers ; ou (vi) que nous vous avons autorisé à les divulguer, dans un document écrit signé par l'un de nos représentants autorisés.

[C. Droits réservés](#c-reservation-of-rights)
----------

Toutes les informations confidentielles restent la propriété unique et exclusive de GitHub. Aucune des parties n'acquiert de droits de propriété intellectuelle en vertu du présent accord, sauf indication expresse dans les présentes.

[D. Confidentialité](#d-privacy)
----------

En participant à ce programme, vous consentez à ce que nous utilisions vos informations personnelles à des fins de recherche, et non à d'autres fins. Dans le cadre du programme, nous pouvons utiliser vos informations personnelles pour vous contacter, ou conserver vos informations, pour vous contacter ultérieurement. Les informations personnelles n'incluent pas les informations agrégées et non personnellement identifiables. Nous pouvons utiliser des informations agrégées ou d'autres informations d'identification non personnelles collectées via le programme pour exploiter, analyser et améliorer nos produits et services.

Vous pouvez retirer votre consentement à tout moment et demander l'accès ou la suppression des informations personnelles que nous détenons à votre sujet. Pour plus d’informations sur la manière dont vous pouvez accéder, mettre à jour, modifier ou supprimer les informations personnelles que GitHub collecte par le biais du Programme, veuillez consulter la [Déclaration de Confidentialité GitHub](/fr/site-policy/privacy-policies/github-general-privacy-statement) ou nous contacter en utilisant notre[Formulaire de contact de confidentialité](https://github.com/contact/privacy).

[E. Conditions relatives aux Services et Logiciels GitHub](#e-github-services-and-software-terms)
----------

Si l'accès aux services ou aux logiciels de GitHub est requis pour participer à certaines études ou activités du Programme, alors les services ou le contrat de logiciel applicables s'appliqueront à votre utilisation de ces produits (les « Conditions généralement applicables »). En cas de conflit direct entre le présent Contrat et les Conditions générales d'application, vos Conditions générales d'application prévaudront, sauf en ce qui concerne toute utilisation d'Informations confidentielles (telles que définies ci-dessous), auquel cas le présent Contrat prévaudra.

[F. Exclusion de garantie](#f-disclaimer-of-warranties)
----------

Toutes les informations confidentielles et autres éléments que vous recevez via le programme sont fournis « tels quels » et sans garantie d'aucune sorte. Sans limiter cela, nous déclinons expressément toutes les garanties, qu'elles soient expresses, implicites ou statutaires, concernant le programme, y compris, sans s'y limiter, toute garantie de qualité marchande, d'adéquation à un usage particulier, de titre, de sécurité, d'exactitude et d'absence de contrefaçon.

[G. Limitation de responsabilité.](#g-limitation-of-liability)
----------

Sauf si la loi l'interdit, vous comprenez et acceptez que nous ne serons pas responsables envers vous ou un tiers pour toute perte de profits, d'utilisation, de clientèle ou de données, ou pour tout dommage accessoire, indirect, spécial, consécutif ou exemplaire.

Notre responsabilité est limitée, que nous ayons été informés ou non de la possibilité de tels dommages, et même s'il s'avère qu'un recours prévu dans le présent Contrat n'a pas atteint son objectif essentiel. Nous n'aurons aucune responsabilité pour tout échec ou retard dû à des questions indépendantes de notre volonté raisonnable.

[H. Dispositions diverses](#h-miscellaneous)
----------

### [1. Droit applicable](#1-governing-law) ###

Sauf dans la mesure où la loi applicable en dispose autrement, le présent accord entre vous et GitHub et tout accès ou utilisation du site Web ou du service sont régis par les lois fédérales des États-Unis d'Amérique et les lois de l'État de Californie, sans égard aux dispositions relatives aux conflits de lois. Vous et GitHub acceptez de vous soumettre à la juridiction et au lieu exclusifs des tribunaux situés dans la ville et le comté de San Francisco, en Californie.

### [2. Incessibilité](#2-non-assignability) ###

GitHub peut céder ou déléguer le présent Accord, en tout ou en partie, à toute personne ou entité à tout moment avec ou sans votre consentement, y compris l'octroi de licence dans la Section A. Vous ne pouvez céder ou déléguer aucun droit ou obligation en vertu du présent Accord sans notre consentement écrit préalable, et toute cession et délégation non autorisées de votre part sont nulles.

### [3. Divisibilité, Absence de renonciation et Maintien en vigueur des Clauses](#3-severability-no-waiver-and-survival) ###

Si une partie de cet accord est jugée invalide ou inapplicable, cette partie de l'accord sera interprétée pour refléter l'intention initiale des parties. Les parties restantes resteront en vigueur et de plein effet. Tout manquement de la part de GitHub à appliquer une disposition du présent Accord ne sera pas considéré comme une renonciation à notre droit d'appliquer cette disposition. Nos droits en vertu du présent Accord survivront à toute résiliation du présent Accord.

### [4. Avenants ; Intégralité de l'Accord](#4-amendments-complete-agreement) ###

Le présent Accord ne peut être modifié que par un document écrit signé par un représentant autorisé de GitHub. Le présent accord, ainsi que les conditions généralement applicables et la déclaration de confidentialité de GitHub, représentent la déclaration complète et exclusive de l'accord entre vous et nous. Le présent Accord remplace toute proposition ou accord préalable oral ou écrit, et toute autre communication entre vous et GitHub concernant l'objet de ces conditions, y compris tout accord de confidentialité ou de non-divulgation.
