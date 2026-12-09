Politique des utilisateurs décédés de GitHub - Documentation GitHub(function(){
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
3. [Autres politiques du site](/fr/site-policy/other-site-policies)
4. Politique des utilisateurs décédés de GitHub

[Site policy](/fr/site-policy)
----------

Politique des utilisateurs décédés de GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/other-site-policies/github-deceased-user-policy)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fother-site-policies%2Fgithub-deceased-user-policy.md)

En cas de décès d'un utilisateur GitHub, nous pouvons travailler avec une personne autorisée pour déterminer ce qu'il advient du contenu du compte.

Si vous êtes un parent proche, un [successeur prédésigné](/fr/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories) ou une toute autre personne autorisée (notamment un collaborateur ou un partenaire commercial) d'un utilisateur décédé et que vous souhaitez faire une demande concernant son compte, vous pouvez nous contacter via le [portail de support GitHub](https://support.github.com/). Dans le portail, cliquez sur **Nous contacter** et fournissez les informations suivantes dans votre message :

* Nom
* Coordonnées des interlocuteurs
* Nom du titulaire du compte décédé
* Nom d'utilisateur GitHub du titulaire du compte décédé
* Votre relation avec le titulaire du compte décédé (veuillez indiquer si vous avez été désigné comme successeur du compte sur GitHub.com)
* Si désigné comme successeur de compte, le nom d'utilisateur de votre compte GitHub
* Quelle action recherchez-vous (par exemple, transférer des référentiels publics, annuler la facturation sur compte) ?

Une fois que nous avons reçu votre demande, nous pouvons effectuer un suivi avec une demande d'informations supplémentaires, telles qu'une copie de votre pièce d'identité avec photo, une copie du certificat de décès et des documents confirmant que vous êtes autorisé à agir en relation avec le compte de l'utilisateur décédé, afin de vérifier que nous sommes dûment habilités à traiter votre demande.

Veuillez noter que les informations que vous fournissez dans votre demande sont collectées conformément à notre [Déclaration de Confidentialité](/fr/site-policy/privacy-policies/github-general-privacy-statement), et que nous ne conserverons ces informations que dans la mesure nécessaire pour nous conformer à nos obligations légales et résoudre les litiges.
