Einreichen von Anträgen auf Entfernung von Inhalten - GitHub Dokumente(function(){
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
3. [Richtlinien zum Entfernen von Inhalten](/de/site-policy/content-removal-policies)
4. Einreichen von Anträgen auf Entfernung von Inhalten

[Site policy](/de/site-policy)
----------

In diesem Artikel

Einreichen von Anträgen auf Entfernung von Inhalten
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/content-removal-policies/submitting-content-removal-requests)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fcontent-removal-policies%2Fsubmitting-content-removal-requests.md)

In diesem Artikel
----------

* [DMCA Takedown-Richtlinie](#dmca-takedown-policy)

* [GitHub-Markenrichtlinie](#github-trademark-policy)

* [Richtlinie zum Entfernen privater Informationen von GitHub](#github-private-information-removal-policy)

Wir verstehen, dass urheberrechtlich geschützte, markenrechtlich geschützte oder private Inhalte auf GitHub veröffentlicht werden können – entweder versehentlich oder absichtlich – manchmal in Repositories, die Ihnen nicht gehören. Da die Art dieser Inhalte unterschiedlich ist und aufgrund unterschiedlicher geltender Gesetze, hat jede Kategorie ihre eigenen, unterschiedlichen Meldepflichten, die in unseren Richtlinien beschrieben sind.

Wenn Sie beantragen möchten, dass Inhalte von GitHub entfernt werden, nehmen Sie sich bitte etwas Zeit, um sich mit jeder dieser Richtlinien und ihren jeweiligen Meldepflichten vertraut zu machen, bevor Sie einen Bericht einreichen. Wenn wir einen unvollständigen Bericht erhalten, müssen wir um Erläuterungen oder Überarbeitungen bitten und Sie müssen einen überarbeiteten Bericht erneut einreichen.

Bitte beachten Sie, dass wir Ihnen nicht dabei helfen können, festzustellen, welche Richtlinie für Ihre spezifische Situation geeignet ist. Wenn Sie die folgenden Richtlinien gelesen haben und immer noch Fragen dazu haben, ob Inhalte als urheberrechtlich geschützte, markenrechtlich geschützte oder private Informationen gemeldet werden sollten, empfehlen wir Ihnen, sich an einen unabhängigen Rechtsbeistand zu wenden.

[DMCA Takedown-Richtlinie](#dmca-takedown-policy)
----------

Die [DMCA Takedown-Richtlinie](/de/site-policy/content-removal-policies/dmca-takedown-policy) kann verwendet werden, um Inhalte zu melden, von denen Sie glauben, dass sie ein Urheberrecht verletzen, das Ihnen oder Ihrer Organisation gehört. Nachdem Sie die Richtlinie gelesen haben, sollten Sie ggf. auch unseren [Leitfaden zum Einreichen einer DMCA-Takedown-Notice](/de/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice) lesen, bevor Sie einen Bericht einreichen.

[GitHub-Markenrichtlinie](#github-trademark-policy)
----------

Die [GitHub-Markenrichtlinie](/de/site-policy/content-removal-policies/github-trademark-policy) kann verwendet werden, um Inhalte zu melden, die Ihren Firmen- oder Geschäftsnamen, Ihr Logo oder andere markenrechtlich geschützte Materialien auf eine Weise zu verwenden scheinen, die andere über die Marken- oder Geschäftszugehörigkeit täuschen oder verwirren kann.

[Richtlinie zum Entfernen privater Informationen von GitHub](#github-private-information-removal-policy)
----------

Die [Richtlinie zum Entfernen privater Informationen von GitHub](/de/site-policy/content-removal-policies/github-private-information-removal-policy) kann verwendet werden, um Daten zu melden, die privat sind (vertraulich sind und ein Sicherheitsrisiko darstellen), die jedoch nicht unbedingt urheberrechtlich oder markenrechtlich geschützt sind.

Benutzer in Indien können sich an den [Grievance Officer von GitHub](https://support.github.com/contact/india-grievance-officer) wenden.
