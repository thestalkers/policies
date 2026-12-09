Bedingungen für GitHub-Events - GitHub Dokumente(function(){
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
3. [GitHub-Bedingungen](/de/site-policy/github-terms)
4. Bedingungen für GitHub-Events

[Site policy](/de/site-policy)
----------

In diesem Artikel

Bedingungen für GitHub-Events
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-event-terms)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

In diesem Artikel
----------

* [1. Grundvoraussetzungen für die Teilnahme – umfasst den Verhaltenskodex für Veranstaltungen](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. Bilder und Videos](#2-pictures-and-videos)

* [3. Informationsaustausch](#3-information-sharing)

* [4. Risiko, Haftung und Schadenersatz](#4-risk-liability-and-indemnity)

* [5. Kündigung](#5-termination)

* [6. Rechtswahl und Gerichtsstand](#6-choice-of-law-and-venue)

* [7. Verschiedenes](#7-miscellaneous-terms)

Durch RSVP'ing an oder die Teilnahme an einer GitHub-Veranstaltung, einschließlich der von GitHub in Verbindung mit der Veranstaltung organisierten Veranstaltungen oder Aktivitäten (zusammenfassend als „Veranstaltung“ bezeichnet), erklären Sie, dass Sie die folgenden Bedingungen für GitHub-Veranstaltungen (im Folgenden „Veranstaltungsbedingugnen“) gelesen und verstanden haben und ihnen zustimmen.

[1. Grundvoraussetzungen für die Teilnahme – umfasst den Verhaltenskodex für Veranstaltungen](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

Um an der Veranstaltung teilzunehmen, erklären Sie Folgendes:

* Sie haben die erforderliche Kapazität und Befugnis, diese Veranstaltungsbedingungen einzugehen;
* Sie haben diese Veranstaltungsbedingungen und die [GitHub-Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) gelesen und verstanden;
* Sie erklären sich damit einverstanden, die [Verhaltensregeln](/de/site-policy/github-terms/github-event-code-of-conduct) der Veranstaltung zu befolgen; und
* Wenn Alkohol bei der Veranstaltung serviert wird, sind Sie mindestens 21 Jahre alt oder über das gesetzliche Trinkalter an dem Ort, an dem die Veranstaltung stattfindet.

Wenn Sie aufgefordert werden, Verhalten, das als belästigend oder verboten eingestuft wird, zu beenden, müssen Sie unverzüglich Folge leisten. Wenn Sie gegen den [Verhaltenskodex für Veranstaltungen](/de/site-policy/github-terms/github-event-code-of-conduct) oder diese Veranstaltungsbedingungen verstoßen, können die Veranstalter alle Maßnahmen ergreifen, die sie nach eigenem Ermessen für angemessen halten, einschließlich Verwarnung oder Ausschluss von der Veranstaltung ohne Anspruch auf Rückerstattung. Sie müssen jederzeit den Anweisungen oder Vorgaben der Veranstaltungsorganisatoren folgen.

[2. Bilder und Videos](#2-pictures-and-videos)
----------

GitHub und seine Partner, Vertreter oder Auftragnehmer machen manchmal Fotos und Videos bei der Veranstaltung. Durch die Teilnahme oder Teilnahme an der Veranstaltung erklären Sie sich damit einverstanden, dass Sie auf einigen dieser Fotos und Videos zu sehen sind, und autorisieren GitHub, diese bei einer Veranstaltung zu verwenden.

Wenn Sie darüber hinaus Fotos oder Videos bei der Veranstaltung machen und GitHub diese zur Verfügung stellen, autorisieren Sie uns, diese auf die gleiche Weise zu verwenden, und erklären, dass die Personen, die auf Ihren Fotos und Videos erscheinen, zugestimmt haben solche Verwendung.

[3. Informationsaustausch](#3-information-sharing)
----------

Veranstaltungssponsoren, Aussteller und andere Dritte können Ihre persönlichen oder sonstigen Informationen direkt an ihren Ausstellungsständen, Hilfsveranstaltungen oder Präsentationen abfragen. Die Bereitstellung von Informationen für sie ist freiwillig und optional, und Sie sollten ihre Datenschutzrichtlinien überprüfen, um zu bestimmen, wie sie Ihre persönlichen Informationen behandeln und ob Sie mit dieser Behandlung einverstanden sind.

Wenn Sie während der Veranstaltung Ihre Daten an einen Sponsor, Aussteller oder Dritte Folgendermaßen übermitteln, einschließlich, aber nicht beschränkt auf (1) RSVPing oder Teilnahme an einer Sitzung oder einem Programm, die von einem anderen Drittanbieter als GitHub gehostet wird, (2) Vorzeigen Ihrer Badge zum Scannen auf einem Ausstellerstand oder einer Breakout-Sitzung, (3) Anfrage, ob ein Sponsor Sie über seine virtuelle Seite auf githubuniverse.com kontaktieren kann oder (4) die Teilnahme an einer Verlosung, Gewinnspielen oder Werbeveranstaltungen, die von anderen Drittanbietern als GitHub durchgeführt werden, verstehen und stimmen Sie zu, dass Ihre Daten an eine Nicht-GitHub-Entität übermittelt werden und GitHub keine Verantwortung dafür übernimmt, wie dieses Unternehmen Ihre personenbezogenen Daten verwendet oder verarbeitet. Sie sollten ihre Datenschutzrichtlinien überprüfen, um zu prüfen, wie sie Ihre personenbezogenen Daten behandeln und ob Sie mit dieser Behandlung einverstanden sind.

Veranstaltungssponsoren und Aussteller sind verpflichtet, die Datenschutzanforderungen von GitHub und alle anwendbaren Gesetze einzuhalten, einschließlich des Schutzes personenbezogener Daten vor unbefugter Nutzung, Zugriff oder Offenlegung.

[4. Risiko, Haftung und Schadenersatz](#4-risk-liability-and-indemnity)
----------

### [Risikoübernahme](#assumption-of-risk) ###

Obwohl wir versuchen, eine sichere Umgebung bei der Veranstaltung zu schaffen, können wir 100% Sicherheit für Teilnehmer nicht garantieren. Bitte tragen Sie Ihren Teil bei, um die Wahrscheinlichkeit zu verringern, dass sie bei der Veranstaltung verletzt werden.

Sie erklären sich damit einverstanden, die Risiken, die mit allen Aktivitäten verbunden sind, an denen Sie bei einer Veranstaltung teilnehmen möchten, sorgfältig abzuwägen und angemessene Vorsichtsmaßnahmen zu treffen, bevor Sie sich entscheiden, an der Veranstaltung teilzunehmen oder daran teilzunehmen. Sie sind für Ihre eigenen Handlungen und alle daraus resultierenden Folgen verantwortlich. Sie erklären sich damit einverstanden, die Verantwortung für Ihre Handlungen und Ihre Teilnahme im gesetzlich zulässigen Umfang zu übernehmen. GitHub ist nicht für Verletzungen oder Unfälle verantwortlich, die Sie bei der Veranstaltung erleiden können.

### [Haftungsfreistellung](#release-of-liability) ###

Sie (für sich selbst, Ihre Erben, persönlichen Vertreter oder Abtretungsempfänger und alle anderen, die in Ihrem Namen einen Anspruch geltend machen könnten) geben hiermit frei, verzichten darauf, entlasten und verpflichten sich, GitHub und seine Muttergesellschaften, Tochtergesellschaften, verbundenen Unternehmen, leitenden Angestellten, Direktoren, Partner, Aktionäre, Mitglieder, Vertreter, Mitarbeiter, Verkäufer, Sponsoren und Freiwillige von allen Ansprüchen, Forderungen, Klagegründen, Schäden, Verlusten oder Ausgaben (einschließlich Gerichtskosten und angemessenen Anwaltsgebühren), die sich daraus ergeben können, resultieren aus oder beziehen sich in irgendeiner Weise auf Ihre Teilnahme an der Veranstaltung unsererseits. Dies gilt nicht, wenn GitHub grob fahrlässig handelt oder sich an vorsätzlichem Fehlverhalten beteiligt.

### [Schadenersatz](#indemnity) ###

Sie erklären sich damit einverstanden, GitHub, seine Muttergesellschaften, Tochtergesellschaften, verbundenen Unternehmen, leitenden Angestellten, Direktoren, Mitarbeiter, Vertreter und Vertreter schadlos zu halten, einschließlich Kosten, Verbindlichkeiten und Anwaltskosten, von allen Ansprüchen oder Forderungen Dritter, die fällig sind zu, im Zusammenhang mit oder in Verbindung mit Ihrer Teilnahme oder Ihrem Verhalten bei der Veranstaltung.

[5. Kündigung](#5-termination)
----------

GitHub behält sich das Recht vor, Ihre Erlaubnis zur Teilnahme an der Veranstaltung zu widerrufen oder Ihre Teilnahme an der Veranstaltung aus irgendeinem oder keinem Grund ohne vorherige Ankündigung oder Haftung jeglicher Art zu verbieten oder einzuschränken. Der gesamte Abschnitt 4 dieser Veranstaltungsbedingungen gilt weiterhin, wenn Ihre Teilnahme an der Veranstaltung beendet wird.

[6. Rechtswahl und Gerichtsstand](#6-choice-of-law-and-venue)
----------

Diese Veranstaltungsbedingungen sowie alle Ansprüche, Klagegründe oder Streitigkeiten, die zwischen Ihnen und GitHub entstehen könnten (ein „Anspruch“), unterliegen kalifornischem Recht, ohne Rücksicht auf Kollisionsnormen. FÜR JEGLICHE ANSPRÜCHE, DIE VON DEN PARTEIEN ERHOBEN WERDEN, ERKLÄREN SIE SICH DAMIT EINVERSTANDEN, DIE PERSÖNLICHE UND AUSSCHLIESSLICHE GERICHTSBARKEIT UND DER AUSSCHLIESSLICHE GERICHTSSTAND DER STAATS- UND BUNDESGERICHTE IN SAN FRANCISCO COUNTY, KALIFORNIEN, ZU UNTERSTELLEN UND ZUSTIMMEN.

[7. Verschiedenes](#7-miscellaneous-terms)
----------

Sie stimmen zu, dass Sie sich nicht als Mitarbeiter, Vertreter oder Vertreter von GitHub ausgeben werden (es sei denn, Sie sind tatsächlich bei GitHub beschäftigt).

Wir behalten uns das Recht vor, die Veranstaltung oder eine damit verbundene Veranstaltung jederzeit aus beliebigem Grund und ohne Haftung oder Schadensersatz abzusagen.

Falls GitHub ein Recht oder eine Bestimmung aus diesen Bedingungen nicht ausübt bzw. nicht durchsetzt, stellt dies keinen Verzicht auf das betreffende Recht bzw. die betreffende Bestimmung dar. Sollte sich herausstellen, dass eine Bestimmung dieser Bedingungen nicht durchsetzbar oder ungültig ist, wird diese Bestimmung auf das erforderliche Mindestmaß beschränkt oder aufgehoben, damit die Veranstaltungsbedingungen ansonsten in vollem Umfang in Kraft und wirksam und durchsetzbar bleiben.

Die Ansichten, die von einem Ereignisteilnehmer, Sprecher, Aussteller oder Sponsor ausgedrückt werden, entsprechen nicht unbedingt den Ansichten von GitHub. Alle Teilnehmer, Referenten, Aussteller und Sponsoren sind allein für den Inhalt aller Präsentationen und sonstigen Materialien verantwortlich, die bei der Veranstaltung verwendet werden.

GitHub behält sich das Recht vor, diese Veranstaltungsbedingungen nach eigenem Ermessen und ohne vorherige Ankündigung zu aktualisieren. Diese Veranstaltungsbedingungen gelten für alle Veranstaltungsteilnehmer (Teilnehmer, Redner, Sponsoren, Aussteller, Mitarbeiter und Crew). Es wird Ihnen empfohlen, diese Veranstaltungsbedingungen regelmäßig zu überprüfen.

Diese Veranstaltungsbedingungen wurden am 7. Februar 2024 zuletzt aktualisiert.
