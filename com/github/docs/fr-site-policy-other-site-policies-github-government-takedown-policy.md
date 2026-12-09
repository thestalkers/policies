Politique de retrait du gouvernement GitHub - Documentation GitHub(function(){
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
4. Politique de retrait du gouvernement GitHub

[Site policy](/fr/site-policy)
----------

Dans cet article

Politique de retrait du gouvernement GitHub
==========

Copier Markdown

Copier MarkdownÀ utiliser avec n’importe quel LLM[Afficher en tant que Markdown (s’ouvre dans un nouvel onglet)Ouvrir la page dans un autre onglet](/api/article/body?pathname=/fr/site-policy/other-site-policies/github-government-takedown-policy)[Demander à Copilot (s’ouvre dans un nouvel onglet)Ouvrir directement dans Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Ffr%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

Dans cet article
----------

* [De quoi s’agit-il ?](#what-is-this)

* [Comment soumettre une demande de prise en charge gouvernementale](#how-to-submit-a-government-takedown-request)

* [Que se passe-t-il lorsque nous recevons une demande de retrait complète d'un gouvernement ?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [Pourquoi publions-nous publiquement des avis de retrait ?](#why-do-we-publicly-post-takedown-notices)

* [Qu'est-ce que cela signifie si nous publions un avis dans notre référentiel gov-takedowns ?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [Retraits gouvernementaux basés sur des violations des conditions d'utilisation de GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [Rapports de transparence](#transparency-reporting)

[De quoi s’agit-il ?](#what-is-this)
----------

De temps en temps, GitHub reçoit des demandes des gouvernements pour supprimer du contenu qui a été déclaré illégal dans leur juridiction locale. Bien que nous ne soyons pas toujours d'accord avec ces lois, nous devrons peut-être bloquer le contenu si nous recevons une demande complète d'un responsable gouvernemental afin que nos utilisateurs dans cette juridiction puissent continuer à avoir accès à GitHub pour collaborer et créer des logiciels.

[Comment soumettre une demande de prise en charge gouvernementale](#how-to-submit-a-government-takedown-request)
----------

Si vous êtes un fonctionnaire du gouvernement et que vous souhaitez demander la suppression du contenu dans le cadre de cette politique, vous pouvez soumettre votre demande à l’aide de notre [formulaire de demandes de prise en charge gouvernementale](https://support.github.com/contact/government-takedown).

Pour être considérée comme complète, une demande doit

* Provenir d'un organisme gouvernemental officiel compétent
* Identifier le contenu illégal
* Préciser la source de l'illégalité dans cette juridiction (loi ou décision de justice).

[Que se passe-t-il lorsque nous recevons une demande de retrait complète d'un gouvernement ?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

Lorsque nous recevons un avis d'un organisme gouvernemental officiel pertinent qui identifie un contenu illégal et précise la source de l'illégalité, nous

* Informer les utilisateurs concernés du contenu spécifique qui viole prétendument la loi, et qu'il s'agit d'une demande de retrait légale
* Permettre aux utilisateurs concernés de faire appel de la décision dans le cadre de cette notification
* Limiter la portée géographique du retrait lorsque cela est possible et l'inclure dans la notification
* publions la demande officielle qui a conduit au retrait dans notre référentiel public [gov-takedowns](https://github.com/github/gov-takedowns).

[Pourquoi publions-nous publiquement des avis de retrait ?](#why-do-we-publicly-post-takedown-notices)
----------

Nous sommes préoccupés par la censure d'Internet et pensons que la transparence à un niveau spécifique et continu est essentielle à une bonne gouvernance. En publiant publiquement les avis, nous pouvons mieux informer le public sur le contenu qui est retenu sur GitHub et pourquoi. Nous publions des avis de retrait pour documenter leur potentiel à refroidir la parole.

[Qu'est-ce que cela signifie si nous publions un avis dans notre référentiel gov-takedowns ?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

Cela signifie que nous avons reçu l'avis à la date indiquée. Cela ne signifie *pas* que le contenu était illégal ou erroné. Cela ne signifie *pas* que l'utilisateur identifié dans l'avis a fait quelque chose de mal. Nous ne portons ni n'impliquons aucun jugement sur le bien-fondé des affirmations qu'ils font. Nous publions ces avis et demandes uniquement à des fins d'information.

[Retraits gouvernementaux basés sur des violations des conditions d'utilisation de GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

Dans certains cas, GitHub reçoit des rapports de responsables gouvernementaux faisant état de violations des conditions d'utilisation de GitHub. Nous traitons ces violations comme nous traiterions une violation des conditions d'utilisation signalée par quelqu'un d'autre. Cependant, nous informons les utilisateurs concernés que le rapport provient d'un gouvernement et, comme pour tout autre cas, nous leur donnons la possibilité de faire appel.

[Rapports de transparence](#transparency-reporting)
----------

En plus d'afficher les avis de retrait gouvernementaux dans notre référentiel `github/gov-takedowns`, nous en rendons compte dans notre rapport sur la transparence. Nous suivons et signalons également dans notre rapport de transparence les retraits gouvernementaux basés sur des violations des conditions d'utilisation de GitHub.
