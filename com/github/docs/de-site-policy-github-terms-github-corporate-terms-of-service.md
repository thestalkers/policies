GitHub-Vertragsbedingungen für Unternehmen - GitHub Dokumente(function(){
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
4. GitHub-Vertragsbedingungen für Unternehmen

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Vertragsbedingungen für Unternehmen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-corporate-terms-of-service)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-corporate-terms-of-service.md)

In diesem Artikel
----------

* [GitHub-Vertragsbedingungen für Unternehmen](#github-corporate-terms-of-service)

* [A. Definitionen](#a-definitions)

* [B. Kontobedingungen](#b-account-terms)

* [C. Einhaltung von Gesetzen; Akzeptable Nutzung; Privatsphäre](#c-compliance-with-laws-acceptable-use-privacy)

* [D. Inhaltliche Verantwortung; Eigentum; Lizenzrechte](#d-content-responsibility-ownership-license-rights)

* [E. Private Repositories](#e-private-repositories)

* [F. Hinweis zu Rechten an geistigem Eigentum](#f-intellectual-property-notice)

* [G. Zusätzliche Produktbestimmungen von GitHub](#g-github-additional-product-terms)

* [H. Übertragung von Abonnementlizenzen](#h-subscription-licenses)

* [I. Verbundene Unternehmen](#i-affiliates)

* [J. Zahlung](#j-payment)

* [K. Laufzeit, Kündigung; Aussetzung](#k-term-termination-suspension)

* [L. Kommunikation mit GitHub](#l-communications-with-github)

* [M. Beschränkte Garantie; Gewährleistungsausschluss](#m-limited-warranty-disclaimer)

* [N. Haftungsbeschränkungen](#n-limitations-of-liability)

* [O. Verteidigung gegen Ansprüche; Freistellung](#o-defense-of-claims-release)

* [P. Vertraulichkeit](#p-confidentiality)

* [Q. Professional Services](#q-professional-services)

* [R. Änderungen des Dienstes oder der Bedingungen](#r-changes-to-the-service-or-terms)

* [S. Support](#s-support)

* [T. Sonstiges](#t-miscellaneous)

Hinweis

Die GitHub-Vertragsbedingungen für Unternehmen wurden am 30. November 2021 eingestellt und werden nicht mehr für neue Kunden verwendet. Die nachstehenden Bedingungen gelten *nur* für die GitHub-Kunden mit ausgeführten Vereinbarungen, die explizit auf die Vertragsbedingungen für Unternehmen verweisen. Alle anderen Geschäfts- oder Einrichtungskunden werden an die Bedingungen des GitHub-Kundenvertrags weitergeleitet, die unter [github.com/customer-terms](https://github.com/customer-terms) verfügbar sind.

[GitHub-Vertragsbedingungen für Unternehmen](#github-corporate-terms-of-service)
----------

Version/Datum des Inkrafttretens: 16. November 2020

Diese Vereinbarung gilt für die folgenden GitHub-Angebote, wie unten näher definiert (zusammen die **„Produkte“**):

* Den Dienst;
* Alle Beta-Vorschauen;
* Jeglichen damit verbundenen Support; und
* Alle damit verbundenen Professional Services.

[A. Definitionen](#a-definitions)
----------

**„Verbundenes Unternehmen“** bezeichnet jede juristische Person, die direkt oder indirekt eine Partei kontrolliert, von ihr kontrolliert wird oder mit ihr unter gemeinsamer Kontrolle steht, wobei „Kontrolle“ bedeutet, mehr als fünfzig Prozent (50 %) des Eigentums oder das Recht zu haben, der Geschäftsführung der juristischen Person Weisungen zu erteilen.

**„Vereinbarung“** bezeichnet zusammenfassend alle Bedingungen, Bestimmungen, Hinweise, die in diesem Dokument enthalten sind oder auf die in diesem Dokument verwiesen wird, sowie alle anderen Betriebsvorschriften, Richtlinien und Verfahren, die GitHub von Zeit zu Zeit im Dienst veröffentlichen kann. Die Richtlinien für die Website von GitHub sind unter [https://docs.github.com/categories/site-policy](/de/site-policy) verfügbar.

**„Alle Benutzer“** bezeichnet zusammenfassend Benutzer des Kunden und externe Benutzer, die den Dienst nutzen.

**„Amerika“** bezeichnet die Vereinigten Staaten, Kanada, Mexiko oder ein Land in Mittel- oder Südamerika oder der Karibik.

**„Beta-Vorschau“** bezeichnet Software, Dienste oder Funktionen, die als Alpha, Beta, Vorschau, Early Access oder Evaluierung oder mit Begriffen oder Ausdrücken mit ähnlicher Bedeutung gekennzeichnet sind.

**„Vertrauliche Informationen“** bezeichnet alle nicht öffentlichen Informationen, die von einer Partei an die andere weitergegeben werden, sei es schriftlich, mündlich oder auf andere Weise, die als vertraulich bezeichnet werden oder die die empfangende Partei unter den Umständen der Weitergabe und der Art der Informationen als für die offenlegende Partei vertraulich erkennt oder erkennen sollte. Zur Klarstellung wird darauf hingewiesen, dass keine in dem Dienst veröffentlichten Inhalte als vertrauliche Informationen gelten, mit Ausnahme von Kundeninhalten, die ausschließlich in den privaten Repositories des Kunden gespeichert sind. Vertrauliche Informationen umfassen keine Informationen, die (i) ohne Verschulden der empfangenden Partei öffentlich bekannt waren oder werden; (ii) der empfangenden Partei ohne Vertraulichkeits- oder Eigentumsbeschränkung aus einer anderen Quelle als der offenlegenden Partei, die zur Offenlegung berechtigt ist, rechtmäßig bekannt war oder bekannt wird; (iii) von der offenlegenden Partei zur uneingeschränkten Offenlegung in einem schriftlichen Dokument genehmigt wurde, das von einem ordnungsgemäß bevollmächtigten leitenden Angestellten dieser offenlegenden Partei unterzeichnet ist; (iv) die empfangende Partei entwickelt, unabhängig und ohne Zugriff auf oder Nutzung der vertraulichen Informationen der anderen Partei; oder (v) auf dem Service und außerhalb der privaten Repositories des Kunden gespeichert oder veröffentlicht werden oder wurden.

**„Inhalt(e)“** bezeichnet, ohne Einschränkung, Code, Text, Daten, Artikel, Bilder, Pakete, Fotografien, Grafiken, Software, Anwendungen, Designs, Funktionen und andere Materialien, die durch den Dienst hervorgehoben, angezeigt oder anderweitig verfügbar gemacht werden.

**„Unternehmenskonto“** bezeichnet ein Konto, das von einem Benutzer im Namen einer juristischen Person erstellt wurde.

**„Kunde“** bezeichnet das Unternehmen oder die Organisation, das bzw. die diese Vereinbarung mit GitHub abgeschlossen hat, indem es bzw. sie auf die Schaltfläche „ICH STIMME ZU“ oder eine ähnliche Schaltfläche geklickt oder auf die Produkte zugegriffen hat.

**„Kundeninhalte“** bezeichnet Inhalte, die der Kunde erstellt, besitzt oder an denen der Kunde die Rechte hält.

**„Dokumentation“** bezeichnet alle Handbücher, Dokumentationen und andere unterstützende Materialien in Bezug auf die Produkte, die GitHub dem Kunden bereitstellt oder zur Verfügung stellt.

**„Datum des Inkrafttretens“** ist das Datum, an dem der Kunde (i) auf „Ich stimme zu“ für die Bedingungen dieser Vereinbarung klickt oder (ii) zum ersten Mal eine Bestellung für die Produkte aufgibt, wobei das frühere Datum maßgeblich ist.

**„Externer Benutzer“** bezeichnet eine Einzelperson, ausgenommen die Benutzer des Kunden, die den Dienst besucht oder nutzt.

**„Feedback“** bezeichnet alle Ideen, Know-how, Algorithmen, Codebeiträge, Vorschläge, Verbesserungswünsche, Empfehlungen oder sonstiges Feedback zu Produkten oder Diensten von GitHub.

**„Gebühren“** bezeichnet die Gebühren, die der Kunde an GitHub zahlen muss, um (i) die Produkte während der jeweiligen Laufzeit zu nutzen oder (ii) Professional Services zu erhalten, wie auf einem Bestellformular oder in einer Leistungsbeschreibung angegeben.

**„Forken“ oder „Abspalten“** bedeutet, den Inhalt eines Repositories in ein anderes Repository zu kopieren.

**„GitHub“** bezeichnet GitHub, Inc., seine verbundenen Unternehmen und seine Vertreter.

**„GitHub-Inhalte“** bezeichnet Inhalte, die GitHub erstellt, besitzt oder an denen es die Rechte hält.

**„Maschinenkonto“** bezeichnet ein Konto, das von einem einzelnen Menschen registriert wurde, der die geltenden Vertragsbedingungen im Namen des Maschinenkontos akzeptiert, eine gültige E-Mail-Adresse angibt und für seine Handlungen verantwortlich ist. Ein Maschinenkonto wird ausschließlich zum Ausführen automatisierter Aufgaben verwendet. Mehrere Benutzer können die Aktionen eines Maschinenkontos steuern, aber der Eigentümer des Kontos ist letztendlich für die Aktionen der Maschine verantwortlich.

**„Bestellformular“** bezeichnet die schriftliche oder elektronische Dokumentation (einschließlich eines Angebots), die die Parteien verwenden können, um die Produkte zu bestellen.

**„Organisation“** bezeichnet einen gemeinsam genutzten Arbeitsbereich, der mit einer einzelnen juristischen Person oder mit einem oder mehreren Benutzern verknüpft sein kann, wobei mehrere Benutzer gleichzeitig über viele Projekte hinweg zusammenarbeiten können. Ein Benutzer kann Mitglied von mehr als einer Organisation sein.

**„Privates Repository“** bezeichnet ein Repository, das es einem Benutzer ermöglicht, den Zugriff auf Inhalte zu kontrollieren.

**„Professional Services“** bezeichnet Schulungs-, Beratungs- oder Implementierungsdienste, die GitHub dem Kunden gemäß einer gemeinsam unterzeichneten Leistungsbeschreibung bereitstellt. In Professional Services ist kein Support enthalten.

**„Öffentliches Repository“** bezeichnet ein Repository, dessen Inhalt für alle Benutzer sichtbar ist.

**„Vertreter“** bezeichnet die Mitarbeiter, leitenden Angestellten, Vertreter, unabhängigen Auftragnehmer, Berater sowie Rechts- und Finanzberater einer Partei.

**„Scraping“** bezeichnet das Extrahieren von Daten aus dem Dienst über einen automatisierten Prozess, wie z. B. einen Bot oder Webcrawler, und umfasst nicht das Sammeln von Informationen über die API von GitHub.

**„Dienst“** bezeichnet den gehosteten Dienst von GitHub und jegliche anwendbare Dokumentation.

**„Leistungsbeschreibung“ oder „SOW“** bezeichnet eine gemeinsam unterzeichnete Leistungsbeschreibung, in der die von GitHub zu erbringenden Professional Services alle damit verbundenen Gebühren und die damit verbundenen Verpflichtungen jeder Partei aufgeführt sind.

**„Abonnementlizenz“** bezeichnet die jedem Benutzer zugewiesene Lizenz zum Installieren, Betreiben, Zugreifen und Verwenden des Dienstes im Namen des Kunden. Der Kunde darf nur eine Abonnementlizenz pro Benutzer in seinen Organisationen zuweisen. Zur Klarstellung: Sobald der Kunde einem Benutzer eine Abonnementlizenz zuweist, ist es dem Kunden untersagt, die Abonnementlizenz aufzuteilen, sodass ein Benutzer eine Abonnementlizenz für eine Organisation verwenden kann, während ein anderer Benutzer dieselbe Abonnementlizenz für eine andere Organisation verwendet.

**„Support“** bezeichnet technischen Support für den Dienst, den GitHub unter Umständen bereitstellt.

**„Benutzer“** bezeichnet ein einzelnes oder Maschinenkonto, das (a) auf den Dienst zugreift oder ihn nutzt, (b) auf einen Teil des Kundenkontos zugreift oder es nutzt; oder (c) die Nutzung des Kundenkontos bei der Ausführung von Funktionen anweist, jeweils im Namen des Kunden. Die Anzahl der Benutzer sollte die Anzahl der Abonnementlizenzen, die der Kunde erworben hat, nicht überschreiten.

**„Benutzergenerierte Inhalte“** bezeichnet Inhalte, die von einem Dritten oder externen Benutzer erstellt wurden oder dessen Eigentum sind.

[B. Kontobedingungen](#b-account-terms)
----------

### [1. Kontosteuerungen.](#1-account-controls) ###

* *Benutzer*. Der Kunde erkennt an, dass die Benutzer die endgültige administrative Kontrolle über ihre individuellen Konten und die darin enthaltenen Inhalte behalten. [Die Standard-Nutzungsbedingungen von GitHub](/de/site-policy/github-terms/github-terms-of-service) regeln die Nutzung des Dienstes durch die Benutzer, außer in Bezug auf die Aktivitäten der Benutzer gemäß diesem Abschnitt B.

* *Organisationen.* Der Kunde behält die endgültige administrative Kontrolle über alle im Namen des Kunden erstellten Organisationen und benutzergenerierten Inhalte, die in den Repositories innerhalb seiner Organisationen veröffentlicht werden, vorbehaltlich dieses Abschnitts B. Dieser Abschnitt B regelt die Nutzung der Organisationen des Kunden.

### [2. Kontovoraussetzungen](#2-account-requirements) ###

Um ein Konto zu erstellen, muss der Kunde Folgendes beachten:

* Der Kunde darf kein Konto zur Nutzung durch Personen unter 13 Jahren erstellen. Wenn GitHub von einem Benutzer unter 13 Jahren erfährt, wird es das Konto dieses Benutzers unverzüglich kündigen. Wenn sich der Kunde oder seine Benutzer in einem Land außerhalb der Vereinigten Staaten befinden, kann das Mindestalter dieses Landes höher sein; in einem solchen Fall ist der Kunde für die Einhaltung der Gesetze dieses Landes verantwortlich.

* Das Login eines Benutzers darf nicht von mehreren Personen geteilt werden.

* Der Kunde darf die Produkte in folgenden Fällen nicht verwenden: (a) unter Verstoß gegen Exportkontroll- oder Sanktionsgesetze der Vereinigten Staaten oder einer anderen anwendbaren Rechtsordnung; (b) wenn er sich in einem Land oder Gebiet befindet oder seinen gewöhnlichen Aufenthalt in einem Land oder Gebiet hat, das umfassenden Sanktionen unterliegt, die vom US Office of Foreign Assets Control (OFAC) verhängt werden; oder (c) wenn er im Auftrag eines [Specially Designated National (SDN)](https://www.treasury.gov/resource-center/sanctions/SDN-List/Pages/default.aspx) oder einer Person arbeitet, die ähnlichen Sperr- oder Denied-Party-Verboten unterliegt. Weitere Informationen finden Sie in unserer [Exportkontrollrichtlinie](/de/site-policy/other-site-policies/github-and-trade-controls).

### [3. Kontosicherheit](#3-account-security) ###

Der Kunde trägt die Verantwortung für: (i) alle veröffentlichten Inhalte und Aktivitäten unter seinem Unternehmenskonto, (ii) die Aufrechterhaltung der Sicherheit seiner Kontoanmeldeinformationen und (iii) die unverzügliche [Benachrichtigung von GitHub](https://github.com/contact), wenn er Kenntnis von einer unbefugten Nutzung oder einem unbefugten Zugriff auf den Dienst über sein Konto erlangt. GitHub haftet nicht für Verluste oder Schäden, die durch die Nichteinhaltung dieses Abschnitts B durch den Kunden entstehen.

### [4. Bedingungen Dritter](#4-third-party-terms) ###

In einigen Situationen können die Bedingungen Dritter für die Nutzung von GitHub durch den Kunden gelten. Beispielsweise kann der Kunde Mitglied einer Organisation mit eigenen Bedingungen oder Lizenzvereinbarungen sein; Der Kunde kann eine Anwendung herunterladen, die sich in den Dienst integriert; oder der Kunde kann den Dienst verwenden, um sich bei einem anderen Dienst zu authentifizieren. Während diese Vereinbarung die vollständige Vereinbarung von GitHub mit dem Kunden darstellt, regeln die Bedingungen anderer Parteien ihre Beziehungen mit dem Kunden.

### [5. Bedingungen der US-Bundesregierung](#5-us-federal-government-terms) ###

Wenn der Kunde eine US-Regierungsbehörde ist oder auf andere Weise in einer Regierungsfunktion auf den Dienst zugreift oder diesen nutzt, gilt die [Zusatzvereinbarung für die US-Bundesregierung](/de/site-policy/site-policy-deprecated/amendment-to-github-terms-of-service-applicable-to-us-federal-government-users), und der Kunde stimmt ihren Bestimmungen zu.

### [6. Enterprise Cloud-Vereinbarung zum Servicelevel](#6-enterprise-cloud-service-level-agreement) ###

Die vierteljährliche Verfügbarkeitszusage von GitHub für GitHub Enterprise Cloud finden Sie in der [Enterprise-Vereinbarung zum Servicelevel](/de/site-policy/site-policy-deprecated/github-enterprise-service-level-agreement). Wenn sich der Kunde für GitHub Enterprise Cloud angemeldet hat, hat der Kunde Anspruch auf eine Servicegutschrift, wenn GitHub sein Servicelevel nicht erfüllt.

[C. Einhaltung von Gesetzen; Akzeptable Nutzung; Privatsphäre](#c-compliance-with-laws-acceptable-use-privacy)
----------

### [1. Einhaltung von Gesetzen und Vorschriften](#1-compliance-with-laws-and-regulations) ###

Die Nutzung der Produkte durch den Kunden darf nicht gegen geltende Gesetze verstoßen, einschließlich Urheber- oder Markengesetze, Exportkontrollgesetze oder Vorschriften in seiner Gerichtsbarkeit.

### [2. Akzeptable Nutzung](#2-acceptable-use) ###

Die Nutzung des Dienstes durch den Kunden muss den [Richtlinien zur akzeptablen Nutzung von GitHub](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) sowie den [Community-Richtlinien von GitHub](/de/site-policy/github-terms/github-community-guidelines) entsprechen. Der Kunde darf den Dienst in keiner Gerichtsbarkeit für rechtswidrige, obszöne, anstößige oder betrügerische Inhalte oder Aktivitäten nutzen, wie z. oder irreführende Nachrichten, Viren oder schädliche Codes oder die Verletzung von Rechten Dritter.

### [3. Datenschutz](#3-privacy) ###

Die [GitHub Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) und die [GitHub Datenschutzvereinbarung](https://github.com/customer-terms) enthalten ausführliche Hinweise zu den Datenschutz- und Datennutzungspraktiken von GitHub sowie zu den Verarbeitungs- und Sicherheitsverpflichtungen von GitHub in Bezug auf personenbezogene Kundendaten. Jede natürliche oder juristische Person oder jeder Dienst, die bzw. der Daten aus dem Dienst erfasst, muss die GitHub-Datenschutzerklärung einhalten, insbesondere in Bezug auf die Erfassung personenbezogener Daten (wie in der GitHub-Datenschutzerklärung definiert). Wenn der Kunde personenbezogene Daten aus GitHub erfasst, verwendet der Kunde diese nur für den Zweck, für den der externe Benutzer sie freigegeben hat. Der Kunde sichert solche personenbezogenen Daten angemessen und reagiert unverzüglich auf Beschwerden, Entfernungsanfragen und „Nicht-Kontaktieren“-Anfragen von GitHub oder externen Benutzern.

[D. Inhaltliche Verantwortung; Eigentum; Lizenzrechte](#d-content-responsibility-ownership-license-rights)
----------

### [1. Verantwortung für von Benutzern generierte Inhalte](#1-responsibility-for-user-generated-content) ###

Der Kunde kann während der Nutzung des Dienstes benutzergenerierte Inhalte erstellen oder hochladen. Der Kunde ist allein verantwortlich für alle benutzergenerierten Inhalte, die er postet, hochlädt, verlinkt oder anderweitig über den Dienst verfügbar macht, unabhängig von der Form dieser benutzergenerierten Inhalte. GitHub ist nicht verantwortlich für die öffentliche Anzeige oder den Missbrauch von benutzergenerierten Inhalten.

### [2. Eigentum an Inhalten, Recht zur Veröffentlichung und Lizenzgewährung](#2-ownership-of-content-right-to-post-and-license-grants) ###

Der Kunde behält das Eigentum an Kundeninhalten, die der Kunde erstellt oder besitzt. Der Kunde erkennt an, dass er: (a) für Kundeninhalte verantwortlich ist, (b) nur Kundeninhalte übermittelt, zu deren Veröffentlichung der Kunde berechtigt ist (einschließlich Inhalten von Drittanbietern oder benutzergenerierten Inhalten), und (c) alle diesbezüglichen Lizenzen von Drittanbietern in Bezug auf Kundeninhalte, die der Kunde postet, uneingeschränkt einhält.
Der Kunde gewährt die in den Abschnitten D.3 bis D.6 dargelegten Rechte kostenlos und für die in diesen Abschnitten angegebenen Zwecke, bis der Kunde Kundeninhalte von GitHub-Servern entfernt, mit Ausnahme von Inhalten, die der Kunde öffentlich gepostet hat und die externe Benutzer verwenden Fork haben, in diesem Fall ist die Lizenz unbefristet, bis alle Forks von Kundeninhalten von den GitHub-Servern entfernt wurden. Wenn der Kunde Kundeninhalte hochlädt, die bereits mit einer Lizenz geliefert werden, die GitHub die erforderlichen Berechtigungen zum Ausführen des Dienstes erteilt, ist keine zusätzliche Lizenz erforderlich.

### [3. Lizenzgewährung an uns](#3-license-grant-to-us) ###

Der Kunde gewährt GitHub das Recht, Kundeninhalte zu speichern, zu archivieren, zu analysieren und anzuzeigen und gelegentliche Kopien anzufertigen, sofern dies zur Bereitstellung des Dienstes erforderlich ist, einschließlich der Verbesserung des Dienstes im Laufe der Zeit. Diese Lizenz beinhaltet das Recht, Kundeninhalte in die Datenbank von GitHub zu kopieren und Sicherungskopien zu erstellen; Anzeigen von Kundeninhalten für den Kunden und diejenigen, denen der Kunde sie zeigt; Kundeninhalte in einen Suchindex zerlegen oder anderweitig auf den Servern von GitHub analysieren; Kundeninhalte mit externen Benutzern teilen, mit denen der Kunde sie teilen möchte; und Kundeninhalte ausführen, falls es sich um Musik oder Videos handelt. Diese Rechte gelten sowohl für öffentliche als auch für private Repositories. Diese Lizenz gewährt GitHub nicht das Recht, Kundeninhalte zu verkaufen. Es gewährt GitHub auch nicht das Recht, Kundeninhalte außerhalb unserer Bereitstellung des Dienstes anderweitig zu verteilen oder zu verwenden, mit der Ausnahme, dass GitHub im Rahmen des Rechts zur Archivierung von Kundeninhalten unseren Partnern gestatten kann, Kundeninhalte in öffentlichen Repositories zu speichern und zu archivieren Verbindung mit dem GitHub Arctic Code Vault und dem GitHub Archive Program. Der Kunde gewährt GitHub die Rechte, die er benötigt, um Kundeninhalte ohne Namensnennung zu verwenden und angemessene Anpassungen der Kundeninhalte vorzunehmen, soweit dies für die Bereitstellung des Dienstes erforderlich ist.

### [4. Lizenzgewährung an externe Benutzer](#4-license-grant-to-external-users) ###

Alle Inhalte, die der Kunde öffentlich veröffentlicht, einschließlich Probleme, Kommentare und Beiträge zu den Repositories externer Benutzer, können von anderen eingesehen werden. Indem der Kunde festlegt, dass seine Repositories öffentlich einsehbar sind, willigt er ein, dass externe Benutzer die Repositories des Kunden einsehen und verzweigen können.
Wenn der Kunde seine Seiten und Repositories öffentlich einsehbar einstellt, gewährt der Kunde externen Benutzern eine nicht ausschließliche, weltweite Lizenz zur Nutzung, Anzeige und Ausführung von Kundeninhalten über den Service und zur Reproduktion von Kundeninhalten ausschließlich auf dem Service, wie dies durch die von GitHub bereitgestellten Funktionen zulässig ist (z. B. durch Forking). Der Kunde kann weitere Rechte an Kundeninhalten gewähren, wenn er eine Lizenz einführt. Wenn der Kunde Kundeninhalte hochlädt, die er nicht erstellt hat oder die er nicht besitzt, ist der Kunde dafür verantwortlich, sicherzustellen, dass die von ihm hochgeladenen Kundeninhalte unter Bedingungen lizenziert sind, die diese Berechtigungen für externe Benutzer gewähren

### [5. Beiträge unter Repository-Lizenz](#5-contributions-under-repository-license) ###

Immer wenn der Kunde Inhalte zu einem Repository hinzufügt, das einen Lizenzhinweis enthält, lizenziert er diese Inhalte unter denselben Bedingungen und stimmt zu, dass er das Recht hat, diese Inhalte unter diesen Bedingungen zu lizenzieren. Wenn der Kunde eine separate Vereinbarung zur Lizenzierung dieser Inhalte unter anderen Bedingungen hat, wie z. B. eine Lizenzvereinbarung für Anbieter, hat diese Vereinbarung Vorrang.

### [6. Urheberpersönlichkeitsrechte](#6-moral-rights) ###

Der Kunde behält alle moralischen Rechte an Kundeninhalten, die er hochlädt, veröffentlicht oder an irgendeinen Teil des Dienstes übermittelt, einschließlich der Rechte auf Integrität und Zuschreibung. Der Kunde verzichtet jedoch auf diese Rechte und erklärt sich damit einverstanden, sie nicht gegenüber GitHub geltend zu machen, nur um GitHub zu ermöglichen, die in Abschnitt D gewährten Rechte angemessen auszuüben, aber nicht anderweitig.

[E. Private Repositories](#e-private-repositories)
----------

### [1. Kontrollieren](#1-control) ###

Der Kunde ist für die Verwaltung des Zugriffs auf seine privaten Repositories verantwortlich, einschließlich Einladungen, administrativer Kontrolle von Organisationen und Teams und des Zugriffs.

### [2. Vertraulichkeit](#2-confidentiality) ###

GitHub betrachtet Kundeninhalte in den privaten Repositories des Kunden als vertrauliche Informationen des Kunden. GitHub wird die Kundeninhalte privater Repositories gemäß Abschnitt P schützen und streng vertraulich behandeln.

### [3. Zugriff](#3-access) ###

GitHub Mitarbeiter dürfen nur in den in unserer [Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement#private-repositories-github-access) beschriebenen Situationen auf Private Repositories des Kunden zugreifen.

Der Kunde kann entscheiden, zusätzlichen Zugriff auf seine privaten Repositories zu ermöglichen. Beispielsweise kann der Kunde verschiedene GitHub-Dienste oder -Funktionen aktivieren, die zusätzliche Rechte an Kundeninhalten in privaten Repositories erfordern. Diese Rechte können je nach Dienst oder Funktion variieren, aber GitHub wird Kundeninhalte in den privaten Repositories des Kunden weiterhin als vertrauliche Informationen des Kunden behandeln. Wenn diese Dienste oder Funktionen zusätzlich zu den für die Bereitstellung des Dienstes erforderlichen Rechten erforderlich sind, wird GitHub eine Erläuterung dieser Rechte bereitstellen.

Darüber hinaus können wir [gesetzlich verpflichtet](/de/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data) sein, Inhalte in Ihren privaten Repositorys offenzulegen.

GitHub informiert über unseren Zugriff auf private Repository-Inhalte, es sei denn es geht um [rechtliche Offenlegung](/de/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data), um unseren gesetzlichen Verpflichtungen nachzukommen, oder wenn anderweitig gesetzlich vorgeschrieben, für automatisiertes Scannen oder als Reaktion auf eine Sicherheitsbedrohung oder ein anderes Sicherheitsrisiko.

[F. Hinweis zu Rechten an geistigem Eigentum](#f-intellectual-property-notice)
----------

### [1. Rechte von GitHub an Inhalten](#1-githubs-rights-to-content) ###

Das Erscheinungsbild des Dienstes ist urheberrechtlich geschützt © GitHub, Inc. Alle Rechte vorbehalten. Der Kunde darf ohne ausdrückliche schriftliche Genehmigung von GitHub keinen Teil der HTML/CSS-, JavaScript- oder visuellen Designelemente oder -konzepte duplizieren, kopieren oder wiederverwenden.

### [2. Marken und Logos von GitHub](#2-github-trademarks-and-logos) ###

Wenn der Kunde die Marken von GitHub verwenden möchte, muss der Kunde alle Markenrichtlinien von GitHub befolgen, einschließlich der Richtlinien auf der [Logos-Seite](https://github.com/logos) von GitHub.

### [3. Lizenz für GitHub-Richtlinien](#3-license-to-github-policies) ###

Diese Vereinbarung ist unter der [Creative Commons Zero-Lizenz](https://creativecommons.org/publicdomain/zero/1.0/) lizenziert. Einzelheiten finden Sie in unserem [Repository mit Websiterichtlinien](https://github.com/github/site-policy#license).

### [4. Urheberrechtsverletzung und DMCA-Richtlinie](#4-copyright-infringement-and-dmca-policy) ###

Wenn der Kunde ein Urheberrechtsinhaber ist und glaubt, dass Inhalte im Dienst das Urheberrecht des Kunden verletzen, kann der Kunde GitHub gemäß den Vorgaben der [Richtlinie zum Digital Millennium Copyright Act](/de/site-policy/content-removal-policies/dmca-takedown-policy) über das [DMCA-Formular](https://github.com/contact/dmca) oder per E-Mail [copyright@github.com](mailto:copyright@github.com) benachrichtigen.

### [5. Rechte an geistigem Eigentum vorbehalten](#5-intellectual-property-rights-reserved) ###

Zwischen den Parteien besitzt GitHub alle Rechte, Titel und Interessen, einschließlich aller geistigen Eigentumsrechte, an und an den Produkten. GitHub behält sich alle Rechte an und an den Produkten vor, die dem Kunden im Rahmen dieser Vereinbarung nicht ausdrücklich gewährt werden.

[G. Zusätzliche Produktbestimmungen von GitHub](#g-github-additional-product-terms)
----------

Einige Funktionen des Dienstes können zusätzlichen Bestimmungen unterliegen, wie in den [Zusätzlichen Produktbestimmungen von GitHub](/de/site-policy/github-terms/github-terms-for-additional-products-and-features) dargelegt. Durch den Zugriff auf oder die Nutzung dieser Funktionen stimmt der Kunde den zusätzlichen Produktbedingungen von GitHub zu.

[H. Übertragung von Abonnementlizenzen](#h-subscription-licenses)
----------

Abonnementlizenzen werden pro Benutzer gewährt und mehrere Benutzer dürfen nicht dieselbe Abonnementlizenz verwenden. Der Kunde darf eine Abonnementlizenz einem neuen Benutzer erst nach neunzig (90) Tagen nach der letzten Neuzuweisung derselben Abonnementlizenz neu zuweisen, es sei denn, die Neuzuweisung ist auf (i) dauerhaften Hardwareausfall oder -verlust, (ii) Beendigung des Arbeitsverhältnisses des Benutzers zurückzuführen oder Vertrag, oder (iii) vorübergehende Neuzuweisung von Abonnementlizenzen, um die Abwesenheit eines Benutzers abzudecken. Wenn der Kunde eine Abonnementlizenz einem anderen Benutzer zuweist, muss der Kunde den Zugriff des früheren Benutzers auf die Abonnementlizenz und die Organisationen des Kunden sperren.

[I. Verbundene Unternehmen](#i-affiliates)
----------

Die Verbundenen Unternehmen des Kunden sind berechtigt, die Produkte in Übereinstimmung mit dieser Vereinbarung zu verwenden, solange der Kunde für ihren Zugriff und ihre Nutzung der Produkte voll verantwortlich bleibt.

[J. Zahlung](#j-payment)
----------

### [1. Preisgestaltung; Gebühren](#1-pricing-fees) ###

**Zahlungsbedingungen** Unsere Preise finden Sie unter [github.com/pricing](https://github.com/pricing) (sofern nicht anders von den Parteien ausgehandelt und in einem Bestellformular angegeben). Der Kunde erklärt sich damit einverstanden, die Gebühren vollständig und im Voraus ohne Abzug oder Verrechnung jeglicher Art in US-Dollar zu zahlen. Der Kunde muss die Gebühren innerhalb von dreißig (30) Tagen nach dem Rechnungsdatum von GitHub bezahlen. Gemäß dieser Vereinbarung zu zahlende Beträge sind nicht erstattungsfähig, sofern in dieser Vereinbarung nichts anderes bestimmt ist. Wenn der Kunde Gebühren nicht rechtzeitig zahlt, behält sich GitHub das Recht vor, zusätzlich zu anderen rechtlichen oder billigkeitsrechtlichen Maßnahmen (i) Zinsen auf überfällige Beträge in Höhe von 1,0 % pro Monat oder dem höchsten gesetzlich zulässigen Zinssatz zu berechnen, je nachdem, welcher Wert niedriger ist, und alle Kosten für die Beitreibung in Rechnung zu stellen und (ii) das entsprechende Bestellformular oder SOW zu kündigen. Der Kunde ist allein verantwortlich für alle Steuern, Gebühren, Zölle und behördlichen Veranlagungen (mit Ausnahme von Steuern, die auf dem Nettoeinkommen von GitHub basieren), die im Zusammenhang mit dieser Vereinbarung erhoben werden oder fällig werden.

**Nutzungsbasierte Abrechnung** Einige Dienstfunktionen werden basierend auf Ihrer Nutzung abgerechnet. Eine begrenzte Anzahl dieser Servicefunktionen kann für eine begrenzte Laufzeit ohne zusätzliche Kosten in Ihrem Plan enthalten sein. Wenn Sie kostenpflichtige Servicefunktionen erwerben, die über die in Ihrem Plan enthaltene Menge hinausgehen, zahlen Sie für diese Servicefunktionen basierend auf Ihrer tatsächlichen Nutzung im vorangegangenen Monat. Die monatliche Zahlung für diese Käufe wird regelmäßig nachträglich in Rechnung gestellt, vorausgesetzt, dass für Kunden mit Rechnung bezahlte Servicefunktionen im Voraus in Rechnung gestellt werden. Nähere Informationen finden Sie in den [Zusätzlichen Produktbestimmungen von GitHub](/de/site-policy/github-terms/github-terms-for-additional-products-and-features).

### [2. Erwerb zusätzlicher Abonnementlizenzen](#2-purchasing-additional-subscription-licenses) ###

Der Kunde kann zusätzliche Abonnementlizenzen im Rahmen dieser Vereinbarung erhalten, indem er eine Anfrage über den Service oder über sein Vertriebsteam stellt. Wenn der Kunde die zusätzlichen Abonnementlizenzen erwirbt, muss der Kunde die dann aktuell geltenden Gebühren dafür bezahlen, anteilig für den Restbetrag der anwendbaren Abonnementlaufzeit. Bei Verlängerung der Abonnementlizenzen des Kunden für eine weitere Abonnementlaufzeit stellt GitHub alle Abonnementlizenzen auf einmal jährlich in Rechnung, sofern in einem Bestellformular nichts anderes angegeben ist.

### [3. Autorisierung](#3-authorization) ###

Der Kunde autorisiert GitHub, die hinterlegte Kreditkarte, das PayPal-Konto oder andere genehmigte Zahlungsmethoden für Gebühren zu belasten.

[K. Laufzeit, Kündigung; Aussetzung](#k-term-termination-suspension)
----------

### [1. Laufzeit](#1-term) ###

Diese Vereinbarung beginnt am Datum des Inkrafttretens und bleibt in Kraft, bis sie von einer Partei gemäß diesem Abschnitt K gekündigt wird.

### [2. Kündigung nach Belieben; Kontoauflösung](#2-termination-for-convenience-account-cancellation) ###

Jede Partei kann ein Bestellformular (falls zutreffend) oder diese Vereinbarung ohne Angabe von Gründen mit einer Frist von mindestens dreißig (30) Tagen schriftlich kündigen. Wenn der Kunde ein Bestellformular oder eine Vereinbarung kündigt, liegt es in der Verantwortung des Kunden, sein Konto bei GitHub ordnungsgemäß zu kündigen, indem er in der globalen Navigationsleiste oben auf dem Bildschirm zu den Einstellungen geht. GitHub kann Konten nicht als Antwort auf eine E-Mail- oder Telefonanfrage kündigen.

### [3. Kündigung aufgrund wesentlicher Verletzung](#3-termination-for-material-breach) ###

Jede Partei kann diese Vereinbarung mit sofortiger Wirkung kündigen, wenn die andere Partei gegen eine wesentliche Verpflichtung aus dieser Vereinbarung verstößt und die Verletzung nicht innerhalb von dreißig (30) Tagen nach Erhalt der Benachrichtigung behebt. GitHub kann diese Vereinbarung kündigen, wenn das Konto des Kunden für mehr als 90 Tage gesperrt wurde.

### [4. Wirkung von Kündigung](#4-effect-of-termination) ###

* *Bestellformulare.* Nach Beendigung dieser Vereinbarung darf der Kunde keine zusätzlichen Bestellformulare (falls zutreffend) ausführen; diese Vereinbarung bleibt jedoch für den Rest aller aktiven Bestellformulare in Kraft. Wenn ein Bestellformular endet oder abläuft, gilt für dieses Bestellformular Folgendes: (i) die Laufzeit endet sofort; (ii) alle Abonnementlizenzen im Bestellformular enden automatisch, und der Kunde hat nicht mehr das Recht, den Dienst zu nutzen; (iii) wenn Gebühren vor der Kündigung geschuldet waren, muss der Kunde diese Gebühren unverzüglich zahlen; (iv) jede Partei wird alle Vertraulichen Informationen, die der anderen gehören, unverzüglich zurückgeben (oder, wenn die andere Partei dies verlangt, vernichten), soweit dies durch den Dienst gestattet ist. Ungeachtet des Vorstehenden wird GitHub angemessene Anstrengungen unternehmen, um dem Kunden auf Anfrage eine Kopie seiner rechtmäßigen, nicht verletzenden Kontoinhalte zur Verfügung zu stellen; vorausgesetzt, dass der Kunde diese Anfrage innerhalb von 90 Tagen nach Beendigung, Aussetzung oder Herabstufung stellt.

* GitHub wird die Informationen des Kunden nach Bedarf aufbewahren und verwenden, um unseren gesetzlichen Verpflichtungen nachzukommen, Streitigkeiten beizulegen und die Vereinbarungen von GitHub durchzusetzen, aber vorbehaltlich gesetzlicher Anforderungen wird GitHub das vollständige Profil des Kunden und den Inhalt seiner Repositories innerhalb von 90 Tagen nach Kündigung oder Ablauf (jedoch einige Informationen können in verschlüsselten Backups verbleiben). Diese Informationen können nicht wiederhergestellt werden, nachdem das Konto des Kunden gekündigt wurde.

* GitHub löscht keine Inhalte, die der Kunde zu den Repositories externer Benutzer beigetragen hat oder die externe Benutzer gegabelt haben.

### [5. Aussetzung](#5-suspension) ###

GitHub hat das Recht, den Zugriff auf den gesamten oder einen Teil des Dienstes, einschließlich des Entfernens von Inhalten, jederzeit wegen Verstoßes gegen diese Vereinbarung oder zum Schutz der Integrität, Funktionsfähigkeit und Sicherheit des Dienstes mit sofortiger Wirkung, mit oder ohne Vorankündigung auszusetzen. Sofern nicht gesetzlich oder gerichtlich verboten oder um unmittelbaren Schaden für den Dienst oder Dritte zu verhindern, stellt GitHub bei oder vor einer solchen Aussetzung normalerweise eine Benachrichtigung in Form eines Banners oder einer E-Mail bereit. GitHub wird nach eigenem Ermessen und in gutem Glauben jede Aussetzung nach Bedarf anpassen, um die Integrität, Funktionsfähigkeit und Sicherheit des Dienstes zu wahren.

### [6. Fortgeltung](#6-survival) ###

Alle Bestimmungen dieser Vereinbarung, die ihrer Natur nach die Beendigung überdauern sollten, bleiben auch nach der Beendigung bestehen, einschließlich, aber nicht beschränkt auf Eigentumsbestimmungen, Gewährleistungsausschlüsse, Entschädigung und Haftungsbeschränkungen.

[L. Kommunikation mit GitHub](#l-communications-with-github)
----------

### [1. Elektronische Kommunikation erforderlich](#1-electronic-communication-required) ###

Für Vertragszwecke stimmt der Kunde (1) zu, Mitteilungen in elektronischer Form über die von ihm angegebene E-Mail-Adresse oder über den Dienst zu erhalten; und (2) stimmt zu, dass alle Nutzungsbedingungen, Vereinbarungen, Mitteilungen, Offenlegungen und andere Mitteilungen, die GitHub elektronisch bereitstellt, alle gesetzlichen Anforderungen erfüllen, die diese Mitteilungen erfüllen würden, wenn sie auf Papier wären. Dieser Abschnitt berührt nicht die unverzichtbaren Rechte des Kunden.

### [2. Rechtliche Hinweise an GitHub müssen schriftlich erfolgen](#2-legal-notice-to-github-must-be-in-writing) ###

Mitteilungen, die per E-Mail oder über das Nachrichtensystem des GitHub-Supports erfolgen, stellen keine rechtliche Mitteilung an GitHub dar, wenn eine Mitteilung an GitHub vertraglich oder durch Gesetze oder Vorschriften erforderlich ist. Rechtliche Hinweise an GitHub bedürfen der Schriftform und müssen dem [gesetzlichen Vertreter von GitHub zugestellt werden](/de/site-policy/other-site-policies/guidelines-for-legal-requests-of-user-data#submitting-requests).

[M. Beschränkte Garantie; Gewährleistungsausschluss](#m-limited-warranty-disclaimer)
----------

*Allgemeine Garantie*. Jede Partei erklärt und garantiert der anderen, dass sie die rechtliche Befugnis und Befugnis hat, diese Vereinbarung abzuschließen, und dass diese Vereinbarung und jedes Bestellformular und jede SOW von einem Mitarbeiter oder Vertreter dieser Partei mit der erforderlichen Befugnis eingegangen wird, diese zu binden Vertragspartei der Bedingungen dieser Vereinbarung.

*Garantie für Professional Services.* Sofern in einer SOW nicht anders angegeben, garantiert GitHub, dass alle im Rahmen dieser Vereinbarung erbrachten professionellen Dienstleistungen auf professionelle und fachmännische Weise von entsprechend qualifiziertem Personal ausgeführt werden. Die einzige Verpflichtung von GitHub und das einzige Rechtsmittel des Kunden bei einer Verletzung dieser Garantie besteht nach Wahl und auf Kosten von GitHub darin, entweder: (i) alle Professional Services, die diese Garantie nicht erfüllen, unverzüglich erneut zu erbringen oder, (ii) wenn der Verstoß nicht behoben werden kann, die Leistungsbeschreibung zu kündigen und die nicht genutzten vorausbezahlten Gebühren zurückzuerstatten.

*Gewährleistungsausschluss für den Dienst.* GitHub stellt den Dienst **„WIE BESEHEN“** und **„WIE VERFÜGBAR“** ohne Gewährleistung jeglicher Art zur Verfügung. Ohne dies einzuschränken, lehnt GitHub ausdrücklich alle Gewährleistungen, ob ausdrücklich, stillschweigend oder gesetzlich, in Bezug auf den Dienst ab, einschließlich, aber nicht beschränkt auf Gewährleistung der Marktgängigkeit, Eignung für einen bestimmten Zweck, Titel, Sicherheit, Genauigkeit und Nichtverletzung. GitHub garantiert nicht, dass der Dienst die Anforderungen des Kunden erfüllt; dass der Dienst ununterbrochen, zeitnah, sicher oder fehlerfrei ist; dass die über den Dienst bereitgestellten Informationen genau, zuverlässig oder korrekt sind; dass Mängel oder Fehler behoben werden; dass der Dienst zu einer bestimmten Zeit oder an einem bestimmten Ort verfügbar ist; oder dass der Dienst frei von Viren oder anderen schädlichen Komponenten ist. GitHub ist nicht verantwortlich für Verlustrisiken, die sich aus dem Herunterladen und/oder der Verwendung von Dateien, Informationen, Inhalten oder anderem Material, das vom Dienst bezogen wird, durch den Kunden ergeben.

*Gewährleistungsausschluss für Beta-Vorschauen.* Der Kunde kann Beta-Vorschauen nach eigenem Ermessen verwenden. Beta-Vorschauen werden möglicherweise nicht unterstützt und können jederzeit ohne Vorankündigung geändert werden. Beta-Vorschauen sind möglicherweise nicht so zuverlässig oder verfügbar wie der Dienst. Beta-Vorschauen unterliegen nicht denselben Sicherheitsmaßnahmen und Prüfungen, denen der Dienst unterzogen wurde und wird. GitHub übernimmt keine Haftung für oder im Zusammenhang mit Beta-Vorschauen. **Der Kunde verwendet Beta-Vorschauen auf eigenes Risiko.**

[N. Haftungsbeschränkungen](#n-limitations-of-liability)
----------

***Indirekte Schäden.* Soweit nach geltendem Recht zulässig, haftet keine der Parteien gegenüber der anderen Partei oder Dritten für indirekte, besondere, zufällige, Straf- oder Folgeschäden (einschließlich entgangener Gewinne, Einnahmen oder Daten) oder für die Kosten für die Beschaffung von Ersatzprodukten, die sich aus oder im Zusammenhang mit dieser Vereinbarung ergeben, wie auch immer verursacht, unabhängig davon, ob sich diese Haftung aus einem Anspruch aus Vertrag, Gewährleistung, unerlaubter Handlung (einschließlich Fahrlässigkeit), verschuldensunabhängiger Haftung oder anderweitig ergibt und ob oder nicht eine Partei auf die Möglichkeit solcher Schäden hingewiesen wurde.**

***Beschränkung der Gesamthaftung.* Soweit nach geltendem Recht zulässig, übersteigt die kumulierte Gesamthaftung einer der Parteien im Rahmen dieser Vereinbarung aus allen Klagegründen und allen Haftungstheorien in keinem Fall die Gebühren, die der Kunde GitHub in den 12 Monaten vor der Entstehung dieses Anspruchs tatsächlich gezahlt hat. Für Produkte und Dienste (einschließlich der Nutzung der Produkte), die kostenlos bereitgestellt werden, ist die Haftung von GitHub auf direkte Schäden bis zu 5.000,00 USD beschränkt. Für Beta-Vorschauen ist die Haftung von GitHub auf direkte Schäden bis zu 500,00 USD beschränkt.**

***Ausschlüsse.* Die in diesem Abschnitt N dargelegten Ausschlüsse und Beschränkungen gelten nicht für die Haftung, die sich aus (1) einer Verletzung der Vertraulichkeitsverpflichtungen einer Partei in Abschnitt P (mit Ausnahme jeglicher Haftung im Zusammenhang mit Inhalten (mit Ausnahme von GitHub Inhalten), die Gegenstand der vorstehenden Beschränkungen und Ausschlüsse bleiben) oder (2) den Verteidigungspflichten einer Partei in Abschnitt O ergibt.**

[O. Verteidigung gegen Ansprüche; Freistellung](#o-defense-of-claims-release)
----------

Die Parteien verteidigen einander gegen die in diesem Abschnitt O beschriebenen Forderungen Dritter im beschriebenen Umfang und zahlen die Summe eines resultierenden rechtskräftigen Urteils oder genehmigten Vergleichs, vorausgesetzt, die verteidigende Partei wird über den Anspruch umgehend schriftlich informiert und ist berechtigt, die Verteidigung zu übernehmen und einen etwaigen Vergleich herbeizuführen. Die verteidigte Partei muss der verteidigenden Partei alle angeforderten Hilfestellungen, Informationen und Vollmachten zur Verfügung stellen. Die verteidigende Partei wird der anderen Partei angemessene Auslagen erstatten, die ihr bei der Bereitstellung von Unterstützung entstehen, und ohne die vorherige schriftliche Zustimmung der anderen Partei keine Vergleiche fällen oder Zugeständnisse in Bezug auf eine Forderung eines Dritten machen, um nicht unangemessen zu sein zurückgehalten oder verzögert. In diesem Abschnitt O sind die einzigen Abhilfen und die gesamte Haftung bezüglich derartiger Ansprüche beschrieben.

### [1. Von GitHub](#1-by-github) ###

GitHub verteidigt den Kunden gegen alle Ansprüche, die von einem nicht verbundenen Dritten geltend gemacht werden, soweit darin behauptet wird, dass die autorisierte Nutzung des Dienstes durch den Kunden ein Urheberrecht, ein Patent oder eine Marke verletzt oder ein Geschäftsgeheimnis eines nicht verbundenen Dritten missbraucht. Wenn GitHub die Regulierung eines solchen Anspruchs zu wirtschaftlich vertretbaren Bedingungen nicht möglich ist, kann GitHub nach eigener Wahl entweder: (a) den Dienst modifizieren, reparieren oder ersetzen (falls zutreffend); oder (b) das Abonnement des Kunden kündigen und alle vorausbezahlten, nicht verwendeten Abonnementgebühren zurückerstatten. GitHub ist gemäß diesem Abschnitt O.1 nicht für solche Ansprüche verpflichtet, die sich ergeben aus: i) der Änderung des Dienstes oder der Kombination, dem Betrieb oder der Nutzung des Dienstes mit Ausrüstung, Geräten, Software, Systemen oder Daten, die nicht ausdrücklich durch diese Vereinbarung (einschließlich der Dokumentation) genehmigt wurden; (ii) dem Versäumnis des Kunden, die Nutzung des Dienstes einzustellen, nachdem er eine entsprechende Benachrichtigung erhalten hat; (iii) Verpflichtungen des Kunden gemäß Abschnitt O.2; (iv) Produkten oder Diensten (einschließlich der Nutzung des Dienstes), die von GitHub kostenlos bereitgestellt werden; oder (v) dem Zugriff auf oder der Nutzung von Beta-Vorschauen. Für die Zwecke der Verpflichtung von GitHub gemäß diesem Abschnitt O.1 enthält der Dienst Open-Source-Komponenten, die von GitHub darin integriert wurden.

### [2. Des Kunden](#2-by-customer) ###

Der Kunde verteidigt GitHub gegen alle Ansprüche, die von einem nicht verbundenen Dritten erhoben werden, die sich aus Folgendem ergeben: (i) Kundeninhalten, die der Kunde in den Dienst hochlädt; (ii) dem Verstoß des Kunden gegen diese Vereinbarung, einschließlich Verstoß des Kunden gegen die Vertraulichkeit oder Verstoß gegen Abschnitt C; oder (iii) Ausrüstung, Geräten, Software, Systemen oder Daten von Dritten, die der Kunde mit dem Dienst kombiniert, betreibt oder verwendet.

### [3. Streitigkeiten mit anderen Benutzern](#3-disputes-with-other-users) ###

Wenn der Kunde einen Streit mit einem oder mehreren Benutzern hat, stellt der Kunde GitHub von allen Ansprüchen, Forderungen und Schäden (tatsächliche und Folgeschäden) jeder Art und Natur, bekannt und unbekannt, frei, die sich aus oder in irgendeiner Weise im Zusammenhang mit solchen Streitigkeiten ergeben.

[P. Vertraulichkeit](#p-confidentiality)
----------

Keine der Parteien wird die vertraulichen Informationen der anderen Partei verwenden, es sei denn, dies ist gemäß dieser Vereinbarung gestattet. Jede Partei verpflichtet sich, die vertraulichen Informationen der anderen Partei vertraulich zu behandeln und zu schützen, indem sie mindestens das gleiche Maß an Sorgfalt anwendet, das sie für ihre eigenen Informationen ähnlicher Art anwendet, aber in jedem Fall mindestens ein angemessenes Maß an Sorgfalt. Jede Partei erklärt sich damit einverstanden, alle angemessenen Vorkehrungen zu treffen, um eine unbefugte Offenlegung der vertraulichen Informationen der anderen Partei zu verhindern, einschließlich, aber nicht beschränkt auf die Offenlegung dieser vertraulichen Informationen nur gegenüber ihren Vertretern, die (i) diese Informationen kennen müssen, (ii) Parteien sind zu entsprechenden Vereinbarungen, die ausreichen, um diesem Abschnitt P zu entsprechen, und (iii) über die in diesem Abschnitt P festgelegten Nutzungs- und Offenlegungsbeschränkungen informiert sind. Jede Partei ist für alle Handlungen und Unterlassungen ihrer Vertreter verantwortlich. Die vorstehenden Verpflichtungen hindern keine der Parteien daran, Vertrauliche Informationen der anderen Partei gemäß der Anordnung oder Anforderung eines Gerichts, einer Verwaltungsbehörde oder einer anderen Regierungsbehörde offenzulegen, *vorausgesetzt*, dass die Partei, die zu einer solchen Offenlegung verpflichtet ist, die andere Partei angemessen benachrichtigt, damit diese Partei diese Anordnung oder Anforderung anfechten kann, es sei denn, eine solche Mitteilung ist gesetzlich verboten. Die in diesem Abschnitt P dargelegten Einschränkungen gelten auch nach Beendigung oder Ablauf dieser Vereinbarung.

[Q. Professional Services](#q-professional-services)
----------

Auf Anfrage des Kunden nach Professional Services stellt GitHub eine SOW bereit, in der diese Professional Services aufgeführt sind. GitHub erbringt die in jeder SOW beschriebenen Professional Services. GitHub kontrolliert die Art und Weise und Mittel, mit denen die Professional Services erbracht werden, und behält sich das Recht vor, das zugewiesene Personal zu bestimmen. GitHub kann Dritte zur Erbringung der Professional Services einsetzen, vorausgesetzt, dass GitHub für deren Handlungen und Unterlassungen verantwortlich bleibt. Der Kunde erkennt an und stimmt zu, dass GitHub alle Rechte, Titel und Interessen an allem behält, was in Verbindung mit der Erbringung der Professional Services verwendet oder entwickelt wird, einschließlich Software, Tools, Spezifikationen, Ideen, Konzepte, Erfindungen, Prozesse, Techniken und Know-how. Soweit GitHub dem Kunden während der Erbringung der professionellen Dienstleistungen etwas liefert, gewährt GitHub dem Kunden eine nicht ausschließliche, nicht übertragbare, weltweite, gebührenfreie, zeitlich begrenzte Lizenz zur Nutzung dieser Leistungen während der Laufzeit dieser Vereinbarung, ausschließlich in Verbindung mit der Nutzung des Dienstes durch den Kunden.

[R. Änderungen des Dienstes oder der Bedingungen](#r-changes-to-the-service-or-terms)
----------

GitHub behält sich das Recht vor, diese Vereinbarung nach eigenem Ermessen jederzeit zu ändern und wird diese Vereinbarung im Falle solcher Änderungen aktualisieren. GitHub benachrichtigt den Kunden mindestens 30 Tage vor dem Inkrafttreten der Änderung über wesentliche Änderungen an dieser Vereinbarung, indem es im Dienst eine Mitteilung veröffentlicht oder eine E-Mail an die primäre E-Mail-Adresse sendet, die in Ihrem GitHub Konto angegeben ist. Die fortgesetzte Nutzung des Dienstes durch den Kunden nach diesen 30 Tagen stellt eine Zustimmung zu diesen Überarbeitungen dieser Vereinbarung dar. Bei allen anderen Änderungen gilt die fortgesetzte Nutzung des Dienstes durch den Kunden als Zustimmung zu unseren Überarbeitungen dieser Vereinbarung. Der Kunde kann alle Änderungen an dieser Vereinbarung in unserem Repository für die [Website-Richtlinie](https://github.com/github/site-policy) einsehen.

GitHub ändert den Dienst durch Updates und Hinzufügen neuer Funktionen. Ungeachtet des Vorstehenden behält sich GitHub das Recht vor, den Dienst (oder einen Teil davon) jederzeit mit oder ohne Vorankündigung vorübergehend oder dauerhaft zu ändern oder einzustellen.

[S. Support](#s-support)
----------

GitHub stellt standardmäßigen technischen Support für den Dienst ohne zusätzliche Kosten vierundzwanzig (24) Stunden pro Tag, fünf (5) Tage pro Woche bereit, ausgenommen Wochenenden und nationale US-Feiertage. Standard-Support wird nur über webbasiertes Ticketing über den GitHub-Support angeboten, und Support-Anfragen müssen von einem Benutzer initiiert werden, mit dem das Support-Team von GitHub interagieren kann. GitHub kann für den Dienst Premium-Support (vorbehaltlich der Bedingungen für [GitHub Premium-Support für Enterprise Cloud](/de/support/learning-about-github-support/about-github-premium-support)) oder dedizierten technischen Support auf der Support-Ebene, zu den Gebühren und der Abonnementlaufzeit bereitstellen, die in einem Bestellformular oder einer Leistungsbeschreibung angegeben sind.

[T. Sonstiges](#t-miscellaneous)
----------

### [1. Anwendbares Recht](#1-governing-law) ###

Wenn sich der Hauptsitz des Kunden in Nord- und Südamerika befindet, unterliegt diese Vereinbarung den Gesetzen des US-Bundesstaates Kalifornien und wird in Übereinstimmung mit diesen ausgelegt, ohne dass die Grundsätze des Kollisionsrechts wirksam werden, alle rechtlichen Schritte oder Verfahren, die sich aus dieser Vereinbarung ergeben ausschließlich vor den Bundes- oder Staatsgerichten im Northern District of California verhandelt werden, und die Parteien stimmen hiermit der persönlichen Gerichtsbarkeit und dem dortigen Gerichtsstand zu. Wenn sich der Hauptsitz des Kunden außerhalb Amerikas befindet, unterliegt diese Vereinbarung den Gesetzen von Irland, alle Klagen oder Verfahren, die sich aus dieser Vereinbarung ergeben, werden ausschließlich vor den Gerichten in Dublin vorgebracht, und die Parteien stimmen hiermit der persönlichen Gerichtsbarkeit und dem Gerichtsstand zu darin. Die Parteien vereinbaren ausdrücklich, dass das Übereinkommen der Vereinten Nationen über Verträge über den internationalen Warenkauf und der Uniform Computer Information Transactions Act auf diese Vereinbarung keine Anwendung finden. Ungeachtet gegenteiliger Bestimmungen im Vorstehenden kann GitHub bei jedem Gericht mit angemessener Zuständigkeit einen Anspruch auf billigkeitsrechtlichen Rechtsschutz geltend machen.

### [2. Feedback](#2-feedback) ###

Der Kunde kann GitHub Feedback zu den Produkten geben. Feedback ist freiwillig und stellt keine vertraulichen Informationen des Kunden dar, auch wenn es als solche gekennzeichnet ist. GitHub kann dieses Feedback vollständig ausüben und nutzen, um (i) den Betrieb, die Funktionalität und die Nutzung der bestehenden und zukünftigen Produktangebote von GitHub zu verbessern und diese Angebote zu kommerzialisieren; und (ii) um aggregierte Statistiken über die Qualität der Produkte zu veröffentlichen, vorausgesetzt, dass keine Daten in einer solchen Veröffentlichung verwendet werden, um den Kunden, seine Mitarbeiter oder den proprietären Softwarecode des Kunden speziell zu identifizieren.

### [3. Nichtübertragbarkeit](#3-non-assignability) ###

Keine Partei darf diese Vereinbarung ganz oder teilweise ohne die vorherige schriftliche Zustimmung der anderen Partei abtreten oder anderweitig übertragen, wobei diese Zustimmung nicht unangemessen verweigert werden darf, und jeder Versuch, dies zu tun, ist null und nichtig, mit der Ausnahme, dass GitHub diese Vereinbarung in seiner Gesamtheit, nach Mitteilung an die andere Partei, aber ohne Zustimmung der anderen Partei, im Zusammenhang mit einer Fusion, einem Erwerb, einer Unternehmensumstrukturierung oder einem Verkauf aller oder im Wesentlichen aller Geschäfte oder Vermögenswerte der übertragenden Partei, abtreten kann.

### [4. Verzicht](#4-waiver) ###

Auf die Verpflichtungen einer Partei aus diesem Vertrag kann nur in schriftlicher Form verzichtet werden, die von einem bevollmächtigten Vertreter der anderen Partei unterzeichnet wurde. Kein Versäumnis oder keine Verspätung durch eine Partei dieser Vereinbarung bei der Ausübung eines Rechts aus dieser Vereinbarung gilt als Verzicht darauf, noch schließt eine einzelne oder teilweise Ausübung davon eine andere oder weitere Ausübung davon oder die Ausübung eines Rechts aus dieser Vereinbarung nach Gesetz oder Billigkeit aus.

### [5. Salvatorische Klausel](#5-severability) ###

Wenn eine Bestimmung dieser Vereinbarung von einem zuständigen Gericht als rechtswidrig, ungültig oder nicht durchsetzbar erachtet wird, ändern oder reformieren die Parteien diese Vereinbarung, um dieser Bestimmung so viel Wirkung wie möglich zu verleihen. Jede Bestimmung, die auf diese Weise nicht geändert oder reformiert werden kann, gilt als gelöscht und die verbleibenden Bestimmungen dieser Vereinbarung bleiben in vollem Umfang in Kraft und wirksam.

### [6. Änderungen; Vollständige Vereinbarung; Rangfolge](#6-amendments-complete-agreement-order-of-precedence) ###

Diese Vereinbarung darf nur durch eine schriftliche Änderung geändert werden, die von einem autorisierten Vertreter von GitHub unterzeichnet wurde, oder indem GitHub eine überarbeitete Version gemäß Abschnitt R veröffentlicht. Diese Vereinbarung stellt die vollständige und ausschließliche Vereinbarung zwischen den Parteien dar. Diese Vereinbarung ersetzt alle mündlichen oder schriftlichen Vorschläge oder vorherigen Vereinbarungen sowie alle anderen Mitteilungen zwischen den Parteien in Bezug auf den Gegenstand dieser Bedingungen, einschließlich aller Vertraulichkeits- oder Geheimhaltungsvereinbarungen. Im Falle eines Konflikts zwischen den Bedingungen dieser Vereinbarung und einem Bestellformular oder SOW haben die Bedingungen des Bestellformulars oder SOW nur in Bezug auf dieses Bestellformular oder SOW Vorrang.

### [7. Publicity](#7-publicity) ###

Wenn der Kunde den Namen seines Unternehmens oder seiner Organisation auf seinem Konto öffentlich anzeigt oder anderweitig seine Marken oder Logos auf seiner Profilseite öffentlich anzeigt, gestattet der Kunde GitHub, den Namen seines Unternehmens oder seiner Organisation zu verwenden, um den Kunden in Werbematerialien als GitHub-Kunden zu identifizieren. Der Kunde kann diese Erlaubnis widerrufen, indem er seinen Firmen- oder Organisationsnamen vor der öffentlichen Anzeige verbirgt und GitHub schriftlich benachrichtigt, den Namen seiner Organisation nicht mehr in Werbematerialien zu verwenden. GitHub ist jedoch nicht verpflichtet, eine frühere Nutzung oder Verteilung der Werbematerialien zu entfernen oder zurückzurufen.

### [8. Höhere Gewalt](#8-force-majeure) ###

GitHub wird von der Haftung befreit, soweit es aus außergewöhnlichen Gründen, die sich seiner angemessenen Kontrolle entziehen, einschließlich höherer Gewalt, Naturkatastrophen, Streiks, Aussperrungen, Unruhen, Kriegshandlungen, Epidemien oder Strom-, Telekommunikations- oder Netzwerkausfälle.

### [9. Unabhängige Vertragspartner](#9-independent-contractors) ###

Jede Partei ist in Bezug auf den Gegenstand dieser Vereinbarung ein unabhängiger Auftragnehmer. Nichts in dieser Vereinbarung wird in irgendeiner Weise so ausgelegt oder ausgelegt, dass es eine rechtliche Vereinigung, Partnerschaft, ein Joint Venture, ein Beschäftigungs-, Vertretungs-, Treuhand- oder ein anderes ähnliches Verhältnis zwischen den Parteien begründet, und keine der Parteien kann die andere vertraglich binden.

### [10. Fragen](#10-questions) ###

Fragen zu den Nutzungsbedingungen? [Kontaktieren Sie uns.](https://github.com/contact/)
