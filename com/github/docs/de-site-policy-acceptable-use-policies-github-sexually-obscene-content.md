GitHub Sexuell obszöner Inhalt - GitHub Dokumente(function(){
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
4. Sexuell obszöne Inhalte

[Site policy](/de/site-policy)
----------

GitHub Sexuell obszöner Inhalt
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

Wir tolerieren keine Inhalte, die mit der sexuellen Ausbeutung oder dem Missbrauch einer anderen Person in Zusammenhang stehen, einschließlich solcher, bei denen [Minderjährige betroffen sind](/de/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse). Wir erlauben keine sexuell thematisierten oder anzüglichen Inhalte, die wenig oder keinem anderen Zweck dienen, als eine erotische oder schockierende Reaktion zu erbitten, insbesondere wenn diese Inhalte durch ihre Platzierung in Profilen oder anderen sozialen Kontexten verstärkt werden. Dies schließt Folgendes ein:

* Pornografische Inhalte
* Nicht einvernehmliche intime Bilder
* Grafische Darstellungen sexueller Handlungen, einschließlich Fotografien, Videos, Animationen, Zeichnungen, computergenerierte Bilder oder textbasierte Inhalte

Wir erkennen an, dass nicht alle Nacktheit oder Inhalte im Zusammenhang mit Sexualität obszön sind. Wir können visuelle und/oder textliche Darstellungen in künstlerischen, pädagogischen, historischen oder journalistischen Kontexten oder in Bezug auf die Interessenvertretung von Opfern zulassen. In einigen Fällen kann ein Haftungsausschluss helfen, den Kontext des Projekts zu kommunizieren. Bitte haben Sie jedoch Verständnis dafür, dass wir den Inhalt einschränken können, indem wir den Benutzern die Möglichkeit geben, sich vor dem Ansehen anzumelden.
