GitHub Government Takedown-Richtlinie - GitHub Dokumente(function(){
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
4. GitHub Government Takedown-Richtlinie

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub Government Takedown-Richtlinie
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/other-site-policies/github-government-takedown-policy)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

In diesem Artikel
----------

* [Was ist das?](#what-is-this)

* [So übermitteln Sie eine Regierungsanfrage zur Entfernung von Inhalten](#how-to-submit-a-government-takedown-request)

* [Was passiert, wenn wir von einer Regierung einen vollständigen Deaktivierungsantrag erhalten?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [Warum veröffentlichen wir Deaktivierungsmitteilungen öffentlich?](#why-do-we-publicly-post-takedown-notices)

* [Was bedeutet es, wenn wir eine Mitteilung in unserem Gov-Takedowns-Repository veröffentlichen?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [Deaktivierungen durch Regierungen aufgrund von Verstößen gegen die Nutzungsbedingungen von GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [Transparenzberichterstattung](#transparency-reporting)

[Was ist das?](#what-is-this)
----------

Von Zeit zu Zeit erhält GitHub Anfragen von Regierungen, Inhalte zu entfernen, die in ihrer lokalen Gerichtsbarkeit für rechtswidrig erklärt wurden. Obwohl wir diesen Gesetzen möglicherweise nicht immer zustimmen, müssen wir möglicherweise Inhalte blockieren, wenn wir eine vollständige Anfrage von einem Regierungsbeamten erhalten, damit unsere Benutzer in dieser Gerichtsbarkeit weiterhin Zugriff auf GitHub haben, um zusammenzuarbeiten und Software zu erstellen.

[So übermitteln Sie eine Regierungsanfrage zur Entfernung von Inhalten](#how-to-submit-a-government-takedown-request)
----------

Wenn Sie Staatsbedienstete(r) sind und die Entfernung von Inhalten gemäß dieser Richtlinie anfordern möchten, können Sie Ihre Anfrage über unser [Formular für Regierungsanfragen zur Entfernung von Inhalten](https://support.github.com/contact/government-takedown) übermitteln.

Um als vollständig zu gelten, muss eine Anfrage folgende Voraussetzungen erfüllen:

* Stammen von einer zuständigen, offiziellen Regierungsbehörde
* Rechtswidrige Inhalte erkennen
* Geben Sie die Quelle der Rechtswidrigkeit in dieser Gerichtsbarkeit an (Gesetz oder Gerichtsbeschluss).

[Was passiert, wenn wir von einer Regierung einen vollständigen Deaktivierungsantrag erhalten?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

Wenn wir eine Mitteilung von einer zuständigen offiziellen Regierungsbehörde erhalten, die illegale Inhalte identifiziert und die Quelle der Rechtswidrigkeit angibt, werden wir

* Benachrichtigen Sie die betroffenen Benutzer über die konkreten Inhalte, die mutmaßlich gegen das Gesetz verstoßen, und dass es sich um einen rechtlichen Deaktivierungsantrag handelt
* Ermöglichen Sie den betroffenen Benutzern, die Entscheidung als Teil dieser Benachrichtigung anzufechten
* Beschränken Sie den geografischen Umfang der Deaktivierung nach Möglichkeit und nehmen Sie dies als Teil der Benachrichtigung auf
* den offiziellen Antrag als Begründung angeben, der dann in der frei zugänglichen Datenbank [gov-takedowns-Repository](https://github.com/github/gov-takedowns) abrufbar ist.

[Warum veröffentlichen wir Deaktivierungsmitteilungen öffentlich?](#why-do-we-publicly-post-takedown-notices)
----------

Wir sind besorgt über die Internetzensur und glauben, dass Transparenz auf einer bestimmten und dauerhaften Ebene für eine gute Regierungsführung unerlässlich ist. Durch die öffentliche Veröffentlichung der Mitteilungen können wir die Öffentlichkeit besser darüber informieren, welche Inhalte von GitHub zurückgehalten werden und warum. Wir veröffentlichen Deaktivierungsmitteilungen, um ihr Potenzial zu dokumentieren, die Sprache zu unterdrücken.

[Was bedeutet es, wenn wir eine Mitteilung in unserem Gov-Takedowns-Repository veröffentlichen?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

Dies bedeutet, dass wir die Benachrichtigung am angegebenen Datum erhalten haben. Es bedeutet *nicht*, dass der Inhalt rechtswidrig oder falsch war. Es bedeutet *nicht*, dass der in der Benachrichtigung identifizierte Benutzer etwas falsch gemacht hat. Wir treffen oder implizieren kein Urteil über die Berechtigung der von ihnen erhobenen Ansprüche. Wir veröffentlichen diese Mitteilungen und Anfragen nur zu Informationszwecken.

[Deaktivierungen durch Regierungen aufgrund von Verstößen gegen die Nutzungsbedingungen von GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

In einigen Fällen erhält GitHub Berichte von Regierungsbeamten über Verstöße gegen die Nutzungsbedingungen von GitHub. Wir behandeln diese Verstöße so, wie wir einen Verstoß gegen die Nutzungsbedingungen behandeln würden, der von jemand anderem gemeldet wird. Wir benachrichtigen die betroffenen Benutzer jedoch darüber, dass die Meldung von einer Regierung stammt, und geben ihnen wie in jedem anderen Fall die Möglichkeit, Einspruch einzulegen.

[Transparenzberichterstattung](#transparency-reporting)
----------

Zusätzlich zur Veröffentlichung von Anträgen auf Entfernung durch Regierungen in unserem `github/gov-takedowns` Repository, berichten wir über diese Fälle auch in unserem Transparenzbericht. Wir verfolgen und melden in unserem Transparenzbericht auch behördliche Deaktivierungen aufgrund von Verstößen gegen die Nutzungsbedingungen von GitHub.
