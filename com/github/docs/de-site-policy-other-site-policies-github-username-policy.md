GitHub-Richtlinie für Benutzernamen - GitHub Dokumente(function(){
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
3. [Andere Website-Richtlinien](/de/site-policy/other-site-policies)
4. GitHub-Richtlinie für Benutzernamen

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Richtlinie für Benutzernamen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/other-site-policies/github-username-policy)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

In diesem Artikel
----------

* [Was ist, wenn der gewünschte Benutzername bereits vergeben ist?](#what-if-the-username-i-want-is-already-taken)

* [Markenrichtlinie](#trademark-policy)

* [Namensbesetzungsrichtlinie](#name-squatting-policy)

GitHub-Kontonamen sind nach dem Prinzip „Wer zuerst kommt, mahlt zuerst“ verfügbar und sind für die sofortige und aktive Nutzung vorgesehen.

[Was ist, wenn der gewünschte Benutzername bereits vergeben ist?](#what-if-the-username-i-want-is-already-taken)
----------

Denken Sie daran, dass nicht alle Aktivitäten auf GitHub öffentlich sichtbar sind; Konten ohne sichtbare Aktivität werden möglicherweise aktiv verwendet.

Wir akzeptieren keine Anträge auf Freigabe, Übertragung oder Rückforderung von Benutzernamen mit der Begründung, dass diese inaktiv oder ungenutzt erscheinen. Falls der von Ihnen gewünschte Benutzername bereits vergeben ist, müssen Sie einen anderen verfügbaren Namen auswählen, es sei denn, Sie reichen eine Beschwerde wegen Markenrechtsverletzung ein, wie unten beschrieben.

Wenn der gewünschte Benutzername bereits beansprucht wurde, ziehen Sie andere Namen oder eindeutige Varianten in Betracht. Wenn Sie Zahlen, Bindestriche oder alternative Schreibweisen einbauen, können Sie möglicherweise einen noch verfügbaren Benutzernamen finden.

[Markenrichtlinie](#trademark-policy)
----------

Wenn Sie der Auffassung sind, dass das Konto einer anderen Person Ihre Markenrechte verletzt, finden Sie weitere Informationen zum Einreichen einer Markenbeschwerde auf der Seite [GitHub-Markenrichtlinie](/de/site-policy/content-removal-policies/github-trademark-policy). Wir prüfen ausschließlich berechtigte Beschwerden im Zusammenhang mit Markenrechten, um zu entscheiden, ob ein bereits vergebener Benutzername freigegeben werden kann.

[Namensbesetzungsrichtlinie](#name-squatting-policy)
----------

GitHub verbietet das Squatting von Kontonamen, und Kontonamen dürfen nicht für die zukünftige Verwendung reserviert oder inaktiv gehalten werden. Konten, die gegen diese Namesquatting-Richtlinie verstoßen, können ohne Vorankündigung entfernt oder umbenannt werden. Versuche, im Austausch für Kontonamen zu verkaufen, zu kaufen oder andere Zahlungsformen zu erbitten, sind verboten und können zu einer dauerhaften Sperrung des Kontos führen.
