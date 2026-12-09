GitHub stört die Erfahrung anderer Benutzer - GitHub Dokumente(function(){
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

Randleiste reduzieren

Randleiste erweitern

1. [Startseite](/de)
2. [Websiterichtlinie](/de/site-policy)
3. [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies)
4. Stören der Erfahrung anderer Benutzer

[Site policy](/de/site-policy)
----------

GitHub stört die Erfahrung anderer Benutzer
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Facceptable-use-policies%2Fgithub-disrupting-the-experience-of-other-users.md)

Teil einer Community zu sein bedeutet, zu erkennen, wie sich Ihr Verhalten auf andere auswirkt, und sich an sinnvollen und produktiven Interaktionen mit Menschen und der Plattform zu beteiligen, auf die sie sich verlassen.

Wir gestatten kein Verhalten, das die Erfahrung anderer Benutzer erheblich oder kontinuierlich stört. Dies schließt Folgendes ein:

* Veröffentlichen von themenfremden Kommentaren
* Öffnen leerer oder bedeutungsloser Issues oder Pull-Requests
* Markieren und/oder Folgen von Konten oder Repositories in großem Umfang in kurzer Zeit
* Unsinnige oder irrelevante Code-Reviews erstellen
* Interaktion mit Plattformfunktionen auf eine Weise, die zu übermäßigen Benachrichtigungen für andere Benutzer führt
* Verwendung einer anderen Plattformfunktion auf eine Weise, die Störungen verursacht

Während wir Betreuer ermutigen, ihre eigenen Projekte auf individueller Basis zu moderieren, können GitHub-Mitarbeiter weitere restriktive Maßnahmen gegen Konten ergreifen, die sich an solchen Verhaltensweisen beteiligen.

Bitte beachten Sie, dass das oben genannte Verhalten auch gegen andere Beschränkungen in unseren [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) verstoßen kann. Je nach Art und Schwere der Aktivität kann es beispielsweise bis auf das Niveau von [Mobbing und Belästigung](/de/site-policy/acceptable-use-policies/github-bullying-and-harassment) reichen.
