GitHub-Einspruch und Wiedereinsetzung - GitHub Dokumente(function(){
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
4. GitHub-Einspruch und Wiedereinsetzung

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Einspruch und Wiedereinsetzung
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Facceptable-use-policies%2Fgithub-appeal-and-reinstatement.md)

In diesem Artikel
----------

* [Berufung und Wiedereinstellung](#appeal-and-reinstatement)

* [Was sind Einsprüche und Wiedereinsetzungen?](#what-are-appeals-and-reinstatements)

* [So funktioniert's](#how-this-works)

* [Transparenz](#transparency)

[Berufung und Wiedereinstellung](#appeal-and-reinstatement)
----------

Während die meisten Interaktionen zwischen Einzelpersonen in den GitHub- und npm-Communitys unter unsere Richtlinien zur akzeptablen Nutzung, die Community-Richtlinien und Open-Source-Bedingungen fallen, kommt es gelegentlich zu Verstößen gegen diese Richtlinien. Wenn dies der Fall ist, müssen GitHub-Mitarbeiter möglicherweise Durchsetzungsmaßnahmen ergreifen, um die Verstöße zu beheben. Wir verstehen jedoch, dass manchmal Fehler gemacht werden. In einigen Fällen kann es eine Grundlage geben, eine von GitHub-Mitarbeitern ergriffene Moderationsmaßnahme rückgängig zu machen (oder auch nicht). Um sicherzustellen, dass unsere Richtlinien und Ergebnisse gleichmäßig angewendet werden, stellt GitHub einen internen Beschwerdeprozess bereit, bei dem Benutzer Anträge auf Wiedereinsetzung einreichen oder zusätzliche Informationen bereitstellen können, um eine Moderationsentscheidung anzufechten.

[Was sind Einsprüche und Wiedereinsetzungen?](#what-are-appeals-and-reinstatements)
----------

Sowohl Einsprüche als auch Wiedereinsetzungen können in Bezug auf Entscheidungen auftreten, die die Veröffentlichung von Inhalten blockieren oder den Zugriff auf Inhalte bzw. ein Konto deaktivieren oder einschränken, einschließlich Entscheidungen für Folgendes:

* Entfernen und Deaktivieren des Zugriffs oder Einschränken der Sichtbarkeit von Inhalten
* Anhalten oder Beenden des Zugriffs auf ein Konto
* Ganz oder teilweise Anhalten oder Beenden des Zugriffs auf den Dienst
* Anhalten, Beenden oder anderweitigs Einschränken der Möglichkeit zum Monetarisieren von Inhalten
* Veröffentlichung von Inhalten auf der npm blockieren

Eine „Wiedereinsetzung“ ist, wenn ein Benutzer den Zugriff auf sein Konto oder seine Inhalte wiedererlangen möchte und bereit ist, alle erforderlichen Änderungen vorzunehmen, um den Verstoß zu beheben. Er verpflichtet sich, in Zukunft nicht mehr gegen unsere Bedingungen zu verstoßen.

Ein Einspruch liegt vor, wenn ein Benutzer bestreitet, dass ein Verstoß stattgefunden hat, und zusätzliche Informationen bereitstellen kann, um zu zeigen, dass eine andere Entscheidung hätte getroffen werden müssen.

[So funktioniert's](#how-this-works)
----------

Wenn Sie eine Wiedereinsetzung beantragen oder gegen einen Einspruch gegen eine Durchsetzungsmaßnahme auf GitHub oder npm einlegen möchten, füllen Sie bitte das entsprechende Formular aus:

* [Formular für einen Einspruch und eine Wiedereinsetzung bei GitHub](https://support.github.com/contact/reinstatement)
* [Formular für einen Einspruch und eine Wiedereinsetzung bei npm](https://support.github.com/support/contact/product-selection/reinstatement-requests/npm-reinstatement-request)

Sollten Sie sich nicht bei Ihrem GitHub-Konto anmelden können, lesen Sie bitte den Abschnitt [Anmeldung nicht möglich](https://support.github.com/contact/cannot_sign_in), um den GitHub-Support zu kontaktieren. Nachdem Sie Ihre E-Mail-Adresse bestätigt haben, können Sie auf die Formulare für Einsprüche und die Wiederherstellung zugreifen.

Auf GitHub können Sie bis zu sechs Monate nach der Entscheidung eine Wiedereinsetzung beantragen oder einen Einspruch gegen eine Moderationsentscheidung einlegen. GitHub kann nach eigenem Ermessen alle Anfragen ablehnen, die mehr als sechs Monate nach der Entscheidung eingereicht wurden.

Die Mitarbeiter von GitHub prüfen die im Formular bereitgestellten Informationen, um festzustellen, ob ausreichende Informationen vorliegen, um eine Wiedereinsetzung oder die Gewährung eines Einspruchs zu rechtfertigen.

### [Wiedereinsetzungen](#reinstatements) ###

Wenn ein Benutzer zustimmen kann, sich in Zukunft an unsere Richtlinien zur akzeptablen Nutzung zu halten, und die erforderlichen Änderungen vorgenommen hat, um die Verstöße zu beheben, können wir je nach den Umständen und der Schwere des ursprünglichen Verstoßes entscheiden, sein Konto oder seine Inhalte wiederherzustellen.

Alle legitimen Wiedereinsetzungsanfragen werden zunächst von GitHub-Mitarbeitern geprüft und mit einer Entscheidung beantwortet.

### [Einsprüche](#appeals) ###

Wenn ein Benutzer versucht, eine Entscheidung anzufechten, kann er das Formular verwenden, um seine Grundlage für die Anfechtung der Entscheidung zu erläutern und zusätzliche Informationen bezüglich des mutmaßlichen Verstoßes bereitzustellen, von denen er glaubt, dass sie zu einer anderen Entscheidung hätten führen sollen.

Wenn die bereitgestellten Informationen zeigen, dass eine andere Schlussfolgerung hätte gezogen werden müssen, können wir möglicherweise einem Einspruch stattgeben. GitHub wird seine Entscheidung umkehren oder ändern, wenn die Beschwerde ausreichende Gründe für uns enthält, festzustellen, dass (i) unsere Entscheidung, zu handeln oder nicht zu handeln, falsch war; (ii) dass der Inhalt oder das Verhalten nicht illegal und nicht mit unseren Bedingungen unvereinbar war; oder (iii), dass der Inhalt oder das Verhalten einen geringeren Aktionsschweregrad als die getroffene Maßnahme darstellt.

Alle Entscheidungen über Rechtsmittel werden von Menschen und nicht durch automatisierte Mittel getroffen. Wenn der Staff Reviewer von GitHub auf dem Einspruch dieselbe Person ist, die die anfängliche Entscheidung getroffen hat, und dieser Mitarbeiter der Ansicht ist, dass ihre anfängliche Schlussfolgerung richtig war (und daher geneigt wäre, den Einspruch abzulehnen), wird ein anderer Mitarbeiter von GitHub den Einspruch unabhängig prüfen.

Alle berechtigten Einsprüche werden mit einer endgültigen Entscheidung beantwortet.

[Transparenz](#transparency)
----------

Wir verfolgen Einsprüche und Wiedereinsetzungen in unserem [Transparenz-Center](https://transparencycenter.github.com/appeals/).

### [Gesetzliche Rechte](#legal-rights) ###

Wenn Sie der Meinung sind, dass eine endgültige Entscheidung über Rechtsmittel immer noch falsch ist, können Sie unter bestimmten Umständen zusätzliche Rechte haben, die Entscheidung nach Ihrem lokalen Recht überprüfen zu lassen. Wenn Sie beispielsweise in der Europäischen Union ansässig sind, kann es möglich sein, ein außergerichtliches Streitbeilegungsverfahren nach dem [Digital Services Act](https://eur-lex.europa.eu/eli/reg/2022/2065/oj#d1e2819-1-1) in Anspruch zu nehmen. Dieses Verfahren spiegelt das Engagement von GitHub für die international anerkannten Menschenrechte, die in den UN-Leitprinzipien für Wirtschaft und Menschenrechte (United Nations Guiding Principles on Business and Human Rights, UNGPs) festgelegt sind, für Datenschutz und freie Meinungsäußerung wider.
