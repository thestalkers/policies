GitHub-Richtlinien zur akzeptablen Nutzung - GitHub Dokumente(function(){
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
4. GitHub-Richtlinien zur akzeptablen Nutzung

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Richtlinien zur akzeptablen Nutzung
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/acceptable-use-policies/github-acceptable-use-policies)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Facceptable-use-policies%2Fgithub-acceptable-use-policies.md)

In diesem Artikel
----------

* [1. Einhaltung von Gesetzen und Vorschriften](#1-compliance-with-laws-and-regulations)

* [2. Benutzersicherheit](#2-user-safety)

* [3. Geistiges Eigentum, Authentizität und private Informationen](#3-intellectual-property-authenticity-and-private-information)

* [4. Spam und nicht authentische Aktivitäten auf GitHub](#4-spam-and-inauthentic-activity-on-github)

* [5. Website-Zugriff und -Sicherheit](#5-site-access-and-safety)

* [6. Nutzungsbeschränkungen für Dienste](#6-services-usage-limits)

* [7. Einschränkungen der Informationsnutzung](#7-information-usage-restrictions)

* [8. Datenschutz](#8-privacy)

* [9. Übermäßige Bandbreitennutzung](#9-excessive-service-use)

* [10. Werbung auf GitHub](#10-advertising-on-github)

* [11. Schutz der Benutzer](#11-user-protection)

**Kurzfassung:***Wir hosten eine Vielzahl von Kooperationsprojekten aus der ganzen Welt, und diese Zusammenarbeit funktioniert nur, wenn unsere Benutzer in gutem Glauben zusammenarbeiten können. Bei der Nutzung des Dienstes müssen Sie unsere Richtlinien zur akzeptablen Nutzung einhalten, die einige Einschränkungen für Inhalt und Verhalten auf GitHub in Bezug auf Benutzersicherheit, geistiges Eigentum, Datenschutz, Authentizität und andere Einschränkungen enthalten. Kurz gesagt, wir wünschen uns einen hervorragenden Umgang miteinander.*

Großgeschriebene Begriffe, die in diesen Richtlinien zur akzeptablen Nutzung verwendet werden, jedoch nicht definiert sind, haben die ihnen in Ihrer Hauptvereinbarung mit uns zugewiesenen Bedeutungen – die [GitHub-Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service), die GitHub-Kundenvereinbarung, die [GitHub-Nutzungsbedingungen für Unternehmen](/de/site-policy/github-terms/github-corporate-terms-of-service) oder ein älterer GitHub-Vertrag bzw. ein Microsoft-Volumenlizenzvertrag. Für Kunden, die den älteren Nutzungsbedingungen für Unternehmen unterliegen, beziehen sich „Sie“ und „Ihr“ auf „Kunde“ oder „Benutzer“. „Wir“, „uns“ und „unser“ beziehen sich auf „GitHub“.

[1. Einhaltung von Gesetzen und Vorschriften](#1-compliance-with-laws-and-regulations)
----------

Sie sind dafür verantwortlich, den Dienst in Übereinstimmung mit allen anwendbaren Gesetzen, Vorschriften und allen unseren Richtlinien zur akzeptablen Nutzung zu nutzen. Diese Richtlinien können von Zeit zu Zeit aktualisiert werden und werden nachfolgend bereitgestellt.

[2. Benutzersicherheit](#2-user-safety)
----------

Wir gestatten keine Inhalte oder Aktivitäten auf GitHub, die:

* Rechtswidrig sind oder rechtswidrige Aktivitäten fördern;

* [Sexuell obszön](/de/site-policy/acceptable-use-policies/github-sexually-obscene-content) sind oder sich auf sexuelle Ausbeutung oder sexuellen Missbrauch beziehen, einschließlich von Minderjährigen;

* Verleumderisch oder betrügerisch sind;

* [Diskriminierend oder missbräuchlich](/de/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination) gegenüber einer Person oder Gruppe sind;

* [Falsche, ungenaue oder absichtlich irreführende Informationen](/de/site-policy/acceptable-use-policies/github-misinformation-and-disinformation) darstellen und wahrscheinlich das öffentliche Interesse negativ beeinflussen (einschließlich Gesundheit, Sicherheit, Wahlintegrität und Bürgerbeteiligung);

* Eine andere Person oder Gruppe [belästigen oder beleidigen](/de/site-policy/acceptable-use-policies/github-bullying-and-harassment), einschließlich unserer Mitarbeiter, leitenden Angestellten und Vertreter oder anderer Benutzer;

* Einer Person oder Gruppe [Gewalt androhen oder dazu aufrufen](/de/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content), insbesondere auf der Grundlage dessen, wer sie sind;

* [Unnötigerweise Gewalt darstellen oder verherrlichen](/de/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content), einschließlich gewalttätiger Bilder; oder

* Nicht zum Thema gehören oder auf eine Weise mit Plattformfunktionen interagieren, die in erheblichem Maße oder wiederholt [die Erfahrung anderer Benutzer stören](/de/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users).

[3. Geistiges Eigentum, Authentizität und private Informationen](#3-intellectual-property-authenticity-and-private-information)
----------

Wir gestatten keine Inhalte oder Aktivitäten auf GitHub, die:

* Ein Eigentumsrecht einer Partei verletzen, einschließlich Patente, Warenzeichen, Geschäftsgeheimnisse, Urheberrechte, Veröffentlichungsrechte oder andere Rechte;

* Unrechtmäßig nicht autorisierte Produktlizenzschlüssel, Software zum Generieren nicht autorisierter Produktlizenzschlüssel oder Software zum Umgehen von Prüfungen auf Produktlizenzschlüssel weitergeben, einschließlich der Verlängerung einer kostenlosen Lizenz über den Testzeitraum hinaus;

* [eine andere natürliche oder juristische Person imitieren](/de/site-policy/acceptable-use-policies/github-impersonation), einschließlich unserer Mitarbeiter oder Vertreter, einschließlich durch falsche Verbindung mit GitHub oder durch betrügerische Falschdarstellung Ihrer Identität oder des Zwecks der Website; oder

* [die Privatsphäre Dritter verletzen](/de/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy), z. B. durch das Posten der personenbezogenen Daten einer anderen Person ohne deren Zustimmung.

[4. Spam und nicht authentische Aktivitäten auf GitHub](#4-spam-and-inauthentic-activity-on-github)
----------

Die folgenden Inhalte oder Aktivitäten sind auf GitHub nicht zulässig:

* Automatisierte übermäßige Massenaktivität und koordinierte nicht authentische Aktivität, wie
  * Spammen;
  * Kryptowährungs-Mining;

* Massenverteilung von Werbeaktionen und Werbung, die durch die Bedingungen und Richtlinien von GitHub verboten sind;
* Nicht authentische Interaktionen wie gefälschte Konten und automatisierte nicht authentische Aktivitäten;
* Rangmissbrauch, wie z. B. automatisches Markieren oder Folgen;
* Schaffung von oder Teilnahme an Sekundärmärkten zum Zwecke der Verbreitung nicht echter Aktivitäten;
* Nutzung von GitHub als Plattform zur Verbreitung von Missbrauch auf anderen Plattformen;
* Phishing oder versuchtes Phishing; oder
* Nutzung unserer Server für jede Form von übermäßiger automatisierter Massenaktivität, um unsere Server durch automatisierte Verfahren übermäßig zu belasten oder um jede Form von unerwünschter Werbung oder Aufforderung über unsere Server weiterzuleiten, wie z. B. Programme, die schnellen Reichtum versprechen;
* Anreize (oder Anreize zur nicht authentischen Interaktion) in Form von Prämien, z. B. Kryptowährungs-Airdrops, Token, Gutschriften, Geschenke oder andere Give-Aways.

[5. Website-Zugriff und -Sicherheit](#5-site-access-and-safety)
----------

Wir gestatten keine Inhalte oder Aktivitäten auf GitHub, die:

* Unmittelbar [rechtswidrige aktive Angriffs- oder Malware-Kampagnen](/de/site-policy/acceptable-use-policies/github-active-malware-or-exploits) unterstützen, die technische Schäden verursachen – wie die Nutzung unserer Plattform zur Bereitstellung bösartiger ausführbarer Dateien oder als Angriffsinfrastruktur, beispielsweise durch die Organisation von Denial-of-Service-Angriffen oder die Verwaltung von Command-and-Control-Servern – ohne impliziten oder expliziten Dual-Use-Zweck vor dem Auftreten des Missbrauchs; oder
* Unsere Server verwenden, um Dienste, Geräte, Daten, Konten oder Netzwerke zu unterbrechen oder zu versuchen, unbefugten Zugriff darauf zu erlangen oder zu versuchen, unbefugten Zugriff darauf zu erlangen. Beachten Sie, dass im Rahmen von Bug-Bounty-Programmen (z. B. das [GitHub Bug-Bounty-Programm](https://bounty.github.com)) zulässige Aktivitäten nicht als „nicht autorisiert“ gelten, jedoch nur die Organisation betreffen dürfen, von deren Bug-Bounty-Programm sie autorisiert wurden.

[6. Nutzungsbeschränkungen für Dienste](#6-services-usage-limits)
----------

Ohne unsere ausdrückliche schriftliche Genehmigung dürfen Sie keinen Teil des Dienstes, die Nutzung des Dienstes oder den Zugriff auf den Dienst reproduzieren, vervielfältigen, kopieren, verkaufen, weiterverkaufen oder verwerten.

[7. Einschränkungen der Informationsnutzung](#7-information-usage-restrictions)
----------

Sie können Informationen von unserem Service aus den folgenden Gründen verwenden, unabhängig davon, ob die Informationen ausgelesen, über unsere API gesammelt oder anderweitig erhalten wurden:

* Wissenschaftler dürfen öffentliche, nicht personenbezogene Informationen aus dem Dienst nur dann zu Forschungszwecken verwenden, wenn die aus dieser Forschung resultierenden Veröffentlichungen [Open-Access-Bedingungen](https://en.wikipedia.org/wiki/Open_access) unterliegen.
* Archivare können öffentliche Informationen aus dem Dienst für Archivierungszwecke verwenden.

Scraping bezieht sich auf das Extrahieren von Informationen aus unserem Service über einen automatisierten Prozess, wie z. B. einen Bot oder Webcrawler. Scraping bezieht sich nicht auf das Sammeln von Informationen über unsere API. Unsere API-Bedingungen finden Sie in Abschnitt H unserer [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service#h-api-terms).

Informationen aus dem Dienst (egal ob ausgelesen, über unsere API erfasst oder anderweitig erhalten) dürfen nicht für Spamming-Zwecke verwendet werden. Dies schließt auch das Versenden unerwünschter E-Mails an Benutzer sowie den Verkauf personenbezogener Daten an Personalvermittler, Headhunter, Jobbörsen und Ähnliches ein.

Ihre Nutzung von Informationen aus dem Dienst muss im Einklang mit der [GitHub-Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) erfolgen.

[8. Datenschutz](#8-privacy)
----------

Der Missbrauch personenbezogener Daten ist verboten.

Natürliche Personen, juristische Personen oder Dienste, die Daten aus dem Dienst erfassen, müssen sich an die [GitHub-Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) halten, insbesondere in Bezug auf die Erfassung personenbezogener Daten. Wenn Sie personenbezogene Daten aus dem Dienst erfassen, erklären Sie sich damit einverstanden, dass Sie diese personenbezogenen Daten nur für den Zweck verwenden, für den der betreffende Benutzer sie freigegeben hat. Sie verpflichten sich, alle personenbezogenen Daten, die Sie aus dem Dienst erfasst haben, angemessen zu schützen und unverzüglich auf Beschwerden, Entfernungsanträge und Kontaktverbotsanfragen von uns oder von anderen Benutzern zu reagieren.

[9. Übermäßige Bandbreitennutzung](#9-excessive-service-use)
----------

Die Bandbreitenbeschränkungen des Dienstes variieren je nach den von Ihnen verwendeten Funktionen. Wenn wir feststellen, dass Ihre Bandbreitennutzung im Vergleich zu anderen Benutzern ähnlicher Funktionen erheblich übermäßig ist, behalten wir uns das Recht vor, Ihr Konto zu sperren, Ihr Datei-Hosting zu drosseln oder Ihre Aktivitäten anderweitig einzuschränken, bis Sie Ihre Bandbreitennutzung reduzieren können. Wir behalten uns außerdem das Recht vor, Repositories nach Vorankündigung zu löschen, wenn wir feststellen, dass sie unsere Infrastruktur übermäßig belasten. Eine Anleitung zur akzeptablen Verwendung von Objektspeicher in Repositorys finden Sie unter [Informationen zu großen Dateien auf GitHub](/de/repositories/working-with-files/managing-large-files/about-large-files-on-github). Weitere Einzelheiten zu den Bandbreitenbeschränkungen bestimmter Funktionen finden Sie unter [Zusätzliche Produktbestimmungen von GitHub](/de/site-policy/github-terms/github-terms-for-additional-products-and-features).

[10. Werbung auf GitHub](#10-advertising-on-github)
----------

**Kurzversion:***Wir verbieten die Nutzung von GitHub für Werbezwecke nicht grundsätzlich. Wir erwarten jedoch, dass unsere Benutzer bestimmte Einschränkungen befolgen, damit GitHub kein Spam-Paradies wird. Das will niemand.*

Obwohl wir verstehen, dass Sie möglicherweise Ihre Inhalte bewerben möchten, indem Sie die Namen oder Logos von Unterstützern in Ihrem Konto posten, sollte der Hauptfokus der Inhalte, die in oder über Ihr Konto für den Dienst gepostet werden, nicht auf Werbung oder verkaufsförderndem Marketing liegen. Dies umfasst Inhalte, die in oder über Seiten, Pakete, Repositories und alle anderen Teile des Dienstes gepostet werden. Sie können statische Bilder, Links und Werbetexte in die mit Ihrem Konto verknüpften README-Dokumente oder Projektbeschreibungsabschnitte einfügen, aber sie müssen sich auf das Projekt beziehen, das Sie auf GitHub hosten. Sie dürfen nicht in den Konten anderer Benutzer werben, z. B. durch das Posten von monetarisiertem oder exzessivem Masseninhalt in Ausgaben.

Sie dürfen keine Inhalte oder Aktivitäten fördern oder verbreiten, die illegal oder anderweitig durch unsere [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) oder [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) untersagt sind, darunter übermäßige automatisierte Massenaktivitäten (z. B. Spamming), Programme, die schnellen Reichtum versprechen, und Falschdarstellungen oder Täuschung im Zusammenhang mit Ihrer Werbeaktion.

Wenn Sie sich entscheiden, Werbematerialien in Ihrem Konto zu veröffentlichen, sind Sie allein verantwortlich für die Einhaltung aller geltenden Gesetze und Vorschriften, einschließlich, aber nicht beschränkt auf die Richtlinien der US Federal Trade Commission zu Empfehlungen und Testimonials. Wir behalten uns das Recht vor, Werbematerialien oder Anzeigen zu entfernen, die nach unserem alleinigen Ermessen gegen GitHub-Bedingungen oder -Richtlinien verstoßen.

[11. Schutz der Benutzer](#11-user-protection)
----------

Sie dürfen sich nicht an Aktivitäten beteiligen, die anderen Benutzern erheblichen Schaden zufügen.

Wir legen unsere Richtlinien aus und lösen Streitigkeiten zugunsten des Schutzes der Benutzer als Ganzes.

---

**Durchsetzung.** GitHub behält sich vor, nach eigenem Ermessen [Maßnahmen zu ergreifen](/de/site-policy/github-terms/github-community-guidelines#what-happens-if-someone-violates-githubs-policies), wenn gegen diese Richtlinien verstoßen wird, darunter Aussetzung des Kontos, [Kündigung](/de/site-policy/github-terms/github-terms-of-service#3-github-may-terminate) des Kontos oder [Entfernen](/de/site-policy/github-terms/github-terms-of-service#2-github-may-remove-content) von Inhalten. In unseren [Community-Richtlinien](/de/site-policy/github-terms/github-community-guidelines) erfahren Sie außerdem, welche Maßnahmen Sie ergreifen können, wenn etwas oder jemand Sie beleidigt.

**Einspruch und Wiederherstellung.** Wenn Ihre Inhalte oder Ihr Konto deaktiviert oder eingeschränkt wurden und Sie die Wiederherstellung beantragen oder Einspruch einlegen möchten, finden Sie auf unserer [Einspruchs- und Wiederherstellungsseite](/de/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) Informationen über die Vorgehensweise. Nutzen Sie unser [Einspruchs- und Wiederherstellungsformular](https://support.github.com/contact/reinstatement), um eine entsprechende Anfrage zu stellen.
