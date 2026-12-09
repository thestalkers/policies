GitHub-Nutzungsbedingungen - GitHub Dokumente(function(){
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
4. GitHub-Nutzungsbedingungen

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Nutzungsbedingungen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-terms-of-service)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-terms-of-service.md)

In diesem Artikel
----------

* [Zusammenfassung](#summary)

* [Die GitHub-Nutzungsbedingungen](#the-github-terms-of-service)

* [A. Definitionen](#a-definitions)

* [B. Kontobedingungen](#b-account-terms)

* [C. Akzeptable Nutzung](#c-acceptable-use)

* [D. Benutzergenerierte Inhalte](#d-user-generated-content)

* [E. Private Repositorys](#e-private-repositories)

* [F. Urheberrechtsverletzung und DMCA-Richtlinie](#f-copyright-infringement-and-dmca-policy)

* [G. Hinweis zu Rechten an geistigem Eigentum](#g-intellectual-property-notice)

* [H. API-Bestimmungen](#h-api-terms)

* [I. Zusätzliche Produktbestimmungen von GitHub](#i-github-additional-product-terms)

* [J. KI-Funktionen, Training und Ihre Daten](#j-ai-features-training-and-your-data)

* [K. Beta-Vorschau](#k-beta-previews)

* [L. Zahlung](#l-payment)

* [M. Auflösung und Kündigung](#m-cancellation-and-termination)

* [N. Kommunikation mit GitHub](#n-communications-with-github)

* [O. Ausschluss von Gewährleistungen](#o-disclaimer-of-warranties)

* [P. Haftungsbeschränkung](#p-limitation-of-liability)

* [Q. Freistellung und Entschädigung](#q-release-and-indemnification)

* [R. Änderungen an diesen Nutzungsbedingungen](#r-changes-to-these-terms)

* [S. Sonstiges](#s-miscellaneous)

Vielen Dank, dass Sie GitHub verwenden! Wir freuen uns, dass Sie hier sind. Bitte lesen Sie diese Nutzungsbedingungen sorgfältig durch, bevor Sie auf GitHub zugreifen oder es verwenden. Da es sich um einen so wichtigen Vertrag zwischen uns und unseren Benutzern handelt, haben wir versucht, ihn so klar wie möglich zu machen. Der Einfachheit halber haben wir diese Bedingungen in einer kurzen unverbindlichen Zusammenfassung dargestellt, gefolgt von den vollständigen rechtlichen Bedingungen.

[Zusammenfassung](#summary)
----------

|                                    Abschnitt                                     |                                                                                                                           Was können Sie dort finden?                                                                                                                           |
|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                        [A. Definitionen](#a-definitions)                         |                                                           Einige grundlegende Begriffe, die so definiert sind, dass Sie diese Vereinbarung besser verstehen. Gehen Sie zurück zu diesem Abschnitt, um dies zu klären.                                                           |
|                     [B. Kontobedingungen](#b-account-terms)                      |                                                                                                          Dies sind die Grundvoraussetzungen für ein Konto auf GitHub.                                                                                                           |
|                    [C. Akzeptable Nutzung](#c-acceptable-use)                    |                                                                                            Dies sind die Grundregeln, die Sie befolgen müssen, wenn Sie Ihr GitHub-Konto verwenden.                                                                                             |
|            [D. Benutzergenerierte Inhalte](#d-user-generated-content)            |                                   Sie besitzen die Inhalte, die Sie auf GitHub posten. Sie haben jedoch diesbezüglich einige Pflichten, und wir bitten Sie, uns einige Rechte einzuräumen, damit wir Ihnen Dienstleistungen anbieten können.                                    |
|                [E. Private Repositorys](#e-private-repositories)                 |                                                                                    In diesem Abschnitt wird erläutert, wie GitHub Inhalte behandelt, die Sie in privaten Repositorys posten.                                                                                    |
| [F. Urheberrecht und DMCA-Richtlinie](#f-copyright-infringement-and-dmca-policy) |                                                                          In diesem Abschnitt geht es darum, wie GitHub reagiert, wenn Sie glauben, dass jemand Ihre Urheberrechte auf GitHub verletzt.                                                                          |
|  [G. Hinweis zu Rechten an geistigem Eigentum](#g-intellectual-property-notice)  |                                                                                                      Dies beschreibt die Rechte von GitHub an der Website und dem Dienst.                                                                                                       |
|                       [H. API-Bestimmungen](#h-api-terms)                        |                                                              Dies sind die Regeln für die Verwendung der APIs von GitHub, unabhängig davon, ob Sie die API für die Entwicklung oder die Datenerfassung verwenden.                                                               |
|     [I. Zusätzliche Produktbestimmungen](#i-github-additional-product-terms)     |                                                                                                 Wir haben einige spezifische Regeln für die Funktionen und Produkte von GitHub.                                                                                                 |
|[J. KI-Funktionen, Training und Ihre Daten](#j-ai-features-training-and-your-data)|    Diese Bedingungen gelten für GitHub Copilot und andere KI-Features und schließen auch die Nutzung Ihrer Daten zur Entwicklung und Verbesserung der Modelle für künstliche Intelligenz und maschinelles Lernen sowie die ihnen zur Verfügung stehenden Kontrollen mit ein.    |
|                  [K. Beta-Vorschauversionen](#k-beta-previews)                   |                                                                            Dies sind einige der zusätzlichen Bedingungen, die für GitHub-Features gelten, die sich noch in der Entwicklung befinden.                                                                            |
|                             [L. Zahlung](#l-payment)                             |                                                                                          Sie sind für die Zahlung verantwortlich. Wir sind für die korrekte Abrechnung verantwortlich.                                                                                          |
|          [M. Auflösung und Kündigung](#m-cancellation-and-termination)           |                                                                                                    Sie können diese Vereinbarung jederzeit kündigen und Ihr Konto schließen.                                                                                                    |
|           [N. Kommunikation mit GitHub](#n-communications-with-github)           |                                                               Wir verwenden nur E-Mail und andere elektronische Mittel, um mit unseren Benutzern in Kontakt zu bleiben. Wir bieten keinen telefonischen Support.                                                                |
|        [O. Ausschluss von Gewährleistungen](#o-disclaimer-of-warranties)         |                                 Wir bieten unseren Service so an, wie er ist, und wir geben keine Zusicherungen oder Garantien für diesen Service. **Bitte lesen Sie diesen Abschnitt sorgfältig durch; Sie sollten wissen, was Sie erwartet.**                                 |
|              [P. Haftungsbeschränkung](#p-limitation-of-liability)               |Wir haften nicht für Schäden oder Verluste, die sich aus Ihrer Nutzung oder Unfähigkeit zur Nutzung des Dienstes oder anderweitig aus dieser Vereinbarung ergeben. **Bitte lesen Sie diesen Abschnitt sorgfältig durch; er schränkt unsere Verpflichtungen Ihnen gegenüber ein.**|
|   [Q. Haftungsfreistellung und Schadenersatz](#q-release-and-indemnification)    |                                                                                                        Sie tragen die volle Verantwortung für Ihre Nutzung des Dienstes.                                                                                                        |
|     [R. Änderungen an diesen Vertragsbedingungen](#r-changes-to-these-terms)     |                                                                               Wir können diese Vereinbarung ändern, werden Sie jedoch 30 Tage im Voraus über wesentliche Änderungen informieren.                                                                                |
|                         [S. Sonstiges](#s-miscellaneous)                         |                                                                                           In diesem Abschnitt finden Sie rechtliche Einzelheiten, einschließlich unserer Rechtswahl.                                                                                            |

[Die GitHub-Nutzungsbedingungen](#the-github-terms-of-service)
----------

Gültigkeitsdatum: 27. April 2026

[A. Definitionen](#a-definitions)
----------

**Kurzfassung:***Wir verwenden diese grundlegenden Begriffe in der gesamten Vereinbarung und sie haben spezifische Bedeutungen. Sie sollten wissen, was wir meinen, wenn wir die einzelnen Begriffe verwenden. Es wird keinen Test dazu geben, es sind jedoch nützliche Informationen.*

1. Ein „Konto“ stellt Ihre Rechtsbeziehung zu GitHub dar. Ein „persönliches Konto“ stellt die Berechtigung eines einzelnen Benutzers dar, sich bei dem Dienst anzumelden und ihn zu nutzen, und dient als Identität eines Benutzers auf GitHub. „Organisationen“ sind gemeinsam genutzte Arbeitsbereiche, die einer einzelnen Entität oder einem oder mehreren Benutzern zugeordnet sein können, wobei mehrere Benutzer gleichzeitig über viele Projekte hinweg zusammenarbeiten können. Ein persönliches Konto kann Mitglied einer beliebigen Anzahl von Organisationen sein.

2. Die „Vereinbarung“ bezieht sich insgesamt auf alle Bestimmungen, Bedingungen, Hinweise, die in diesem Dokument enthalten sind oder auf die in diesem Dokument verwiesen wird (die „Nutzungsbedingungen“ oder die „Bedingungen“), sowie auf alle anderen Betriebsregeln, Richtlinien (einschließlich der GitHub Datenschutzerklärung, verfügbar unter [github.com/site/privacy](https://github.com/site/privacy)) und Verfahren, die wir von Zeit zu Zeit auf der Website veröffentlichen. Die meisten unserer Richtlinien sind unter [docs.github.com/categories/site-policy](/de/site-policy) verfügbar.

3. „KI-Funktion“ bezeichnet jede Funktion von GitHub oder unseren verbundenen Unternehmen, die maschinelles Lernen oder künstliche Intelligenz einsetzt, um Ausgaben zu generieren, GitHub Copilot, Copilot Autofix sowie jede andere Funktion eingeschlossen, die gemäß unserer Dokumentation maschinelles Lernen oder künstliche Intelligenz nutzen.

4. „Verbundenes Unternehmen“ bezeichnet jede juristische Person, die direkt oder indirekt eine Partei kontrolliert, von ihr kontrolliert wird oder mit ihr unter gemeinsamer Kontrolle steht, wobei „Kontrolle“ bedeutet, mehr als fünfzig Prozent (50 %) des Eigentums oder das Recht zu haben, der Geschäftsführung der juristischen Person Weisungen zu erteilen. Zur Vermeidung von Missverständnissen wird angemerkt, dass Microsoft ein verbundenes Unternehmen von GitHub ist.

5. „Beta-Vorschau“ bezeichnet Software, Dienste oder Funktionen, die als Alpha, Beta, Vorschau, Early Access oder Evaluierung oder mit Begriffen oder Ausdrücken mit ähnlicher Bedeutung gekennzeichnet sind.

6. „Inhalt“ bezeichnet Code, Text, Daten, Dokumentationen, Bilder, Grafiken, Software, Pakete sowie sonstige Materialien, die über den Dienst zur Verfügung gestellt werden.

7. „GitHub“, „wir“ und „uns“ beziehen sich auf GitHub, Inc. sowie unsere Direktoren, Tochtergesellschaften, Auftragnehmer, Lizenzgeber, leitenden Angestellten, Vertreter und Mitarbeiter.

8. „Eingabe“ steht für jeglichen Inhalt oder Kontext, der einer KI-Funktion bereitgestellt wird, einschließlich Prompts, Anlagen, Code in Ihrem Arbeitsbereich und Unterhaltungsverlauf.

9. „Ausgabe“ steht für Antworten und Vorschläge, einschließlich Code oder sonstige Materialien, die von einer KI-Funktion generiert werden.

10. „Dienst“ bezieht sich auf die Anwendungen, Software, Produkte und Dienste, die von GitHub bereitgestellt werden, einschließlich Bereitstellungen über die Website und jeglicher Beta-Vorschauversionen.

11. „Benutzer“, „Sie“ und „Ihr“ beziehen sich auf einzelne Personen, Unternehmen oder Organisationen, die die Website oder den Dienst besucht haben oder nutzen, die auf einen Teil des Kontos zugreifen oder es verwenden, oder die die Nutzung des Kontos bei der Erfüllung seiner Funktionen lenken. Ein Benutzer muss mindestens 13 Jahre alt sein. Für Geschäfts- oder Regierungskonten können besondere Bedingungen gelten (siehe [Abschnitt B(5): Zusätzliche Geschäftsbedingungen](#5-additional-terms)).

12. „Benutzergenerierte Inhalte“ bezeichnet Inhalte, die Sie oder andere Benutzer über den Dienst hochladen, übermitteln oder erstellen.

13. Die „Website“ bezeichnet die Website von GitHub, die sich unter [github.com](https://github.com/) befindet, sowie alle Inhalte, Dienste und Produkte, die von GitHub auf oder über die Website bereitgestellt werden. Der Begriff bezieht sich auch auf eigene Subdomains von github.com, die GitHub gehören, wie z. B. [education.github.com](https://education.github.com/) und [pages.github.com](https://pages.github.com/). Diese Bestimmungen gelten auch für die Konferenzwebsites von GitHub, z. B. [githubuniverse.com](https://githubuniverse.com/), und Produktwebsites wie [electronjs.org](https://www.electronjs.org/). Auf Websites von GitHub werden unter Umständen gelegentlich andere oder zusätzliche Vertragsbedingungen bereitgestellt. Wenn diese zusätzlichen Bedingungen dieser Vereinbarung widersprechen, gelten die spezifischeren Bedingungen für die entsprechende Seite oder den entsprechenden Dienst.

14. „Ihre Inhalte“ bezeichnet vom Benutzer generierte Inhalte, die Sie hochladen, übermitteln oder erstellen, einschließlich Ihrer Änderungen an Inhalten, die Sie geforkt oder geklont haben. Sie umfassen nicht den zugrunde liegenden Inhalt, der von anderen Personen erstellt wurde.

[B. Kontobedingungen](#b-account-terms)
----------

**Kurzfassung:***Persönliche Konten und Organisationen haben unterschiedliche administrative Steuerungsfunktionen; Ihr Konto muss von einer menschlichen Person erstellt werden; Sie müssen mindestens 13 Jahre alt sein; Sie müssen eine gültige E-Mail-Adresse angeben; und Sie dürfen nicht mehr als ein kostenloses Konto haben. Sie allein sind verantwortlich für Ihr Konto und alles, was passiert, während Sie bei Ihrem Konto angemeldet sind oder es verwenden. Sie sind für die Sicherheit Ihres Kontos verantwortlich.*

### [1. Kontosteuerungen](#1-account-controls) ###

* Benutzer. Vorbehaltlich dieser Bedingungen behalten Sie die endgültige administrative Kontrolle über Ihr persönliches Konto und die darin enthaltenen Inhalte.

* Organisationen. Der „Eigentümer“ einer Organisation, die unter diesen Bedingungen erstellt wurde, hat die endgültige administrative Kontrolle über diese Organisation und die darin enthaltenen Inhalte. Innerhalb des Dienstes kann ein Eigentümer den Benutzerzugriff auf die Daten und Projekte der Organisation verwalten. Eine Organisation kann mehrere Eigentümer haben, aber es muss mindestens ein persönliches Konto geben, das als Eigentümer einer Organisation ausgewiesen ist. Wenn Sie der Eigentümer einer Organisation gemäß diesen Bedingungen sind, betrachten wir Sie als verantwortlich für die Handlungen, die in oder durch diese Organisation durchgeführt werden.

### [2. Benötigte Informationen](#2-required-information) ###

Sie müssen eine gültige E-Mail-Adresse angeben, um den Anmeldevorgang abzuschließen. Alle anderen angeforderten Informationen, wie z. B. Ihr tatsächlicher Name, sind optional, es sei denn, Sie akzeptieren diese Bedingungen im Namen einer juristischen Person (in diesem Fall benötigen wir weitere Informationen über die juristische Person) oder Sie entscheiden sich für ein [kostenpflichtiges Konto](#l-payment). In diesem Fall sind zusätzliche Informationen für Abrechnungszwecke erforderlich.

### [3. Kontovoraussetzungen](#3-account-requirements) ###

Wir haben ein paar einfache Regeln für Konten im Dienst von GitHub.

* Sie müssen ein Mensch sein, um ein Konto zu erstellen. Konten, die von „Bots“ oder anderen automatisierten Methoden registriert wurden, sind nicht zulässig. Wir erlauben Maschinenkonten:
* Ein Maschinenkonto ist ein Konto, das von einem einzelnen Menschen eingerichtet wurde, der die Bedingungen im Namen des Kontos akzeptiert, eine gültige E-Mail-Adresse angibt und für seine Handlungen verantwortlich ist. Ein Maschinenkonto wird ausschließlich zum Ausführen automatisierter Aufgaben verwendet. Mehrere Benutzer können die Aktionen eines Maschinenkontos steuern, aber der Eigentümer des Kontos ist letztendlich für die Aktionen der Maschine verantwortlich. Sie dürfen nicht mehr als ein kostenloses Maschinenkonto zusätzlich zu Ihrem kostenlosen persönlichen Konto unterhalten.
* Eine natürliche oder juristische Person darf nicht mehr als ein kostenloses Konto unterhalten (wenn Sie sich dafür entscheiden, auch ein Maschinenkonto zu verwalten, ist das in Ordnung, aber es kann nur zum Betreiben einer Maschine verwendet werden).
* Sie müssen mindestens 13 Jahre alt sein. Obwohl wir begeistert sind, zu sehen, wie brillante junge Programmierer sich dafür begeistern, Programmieren zu lernen, müssen wir uns an die Gesetze der Vereinigten Staaten halten. GitHub richtet unseren Dienst nicht an Kinder unter 13 Jahren, und wir gestatten keinen Benutzern unter 13 Jahren die Nutzung unseres Dienstes. Wenn wir von einem Benutzer unter 13 Jahren erfahren, werden wir [das Konto dieses Benutzers unverzüglich kündigen](#m-cancellation-and-termination). Wenn Sie in einem Land außerhalb der Vereinigten Staaten ansässig sind, kann das Mindestalter Ihres Landes höher sein; in einem solchen Fall sind Sie für die Einhaltung der Gesetze Ihres Landes verantwortlich.
* Ihr Login darf nur von einer Person verwendet werden – dh ein einziges Login darf nicht von mehreren Personen geteilt werden. Eine kostenpflichtige Organisation darf nur Zugriff auf so viele persönliche Konten gewähren, wie Ihr Abonnement zulässt.
* Sie dürfen GitHub nicht unter Verstoß gegen Exportkontroll- oder Sanktionsgesetze der Vereinigten Staaten oder einer anderen anwendbaren Gerichtsbarkeit verwenden. Sie dürfen GitHub nicht verwenden, wenn Sie im Auftrag einer [Specially Designated National (SDN)](https://www.treasury.gov/resource-center/sanctions/SDN-List/Pages/default.aspx) oder einer Person arbeiten, die ähnlichen Sperr- oder Denied-Party-Verboten unterliegt, wie sie von einer US-Regierungsbehörde verhängt werden. GitHub kann Personen in bestimmten sanktionierten Ländern oder Gebieten den Zugriff auf bestimmte GitHub-Dienste gemäß Genehmigungen der US-Regierung gestatten. Weitere Informationen finden Sie in unserer [Exportkontrollrichtlinie](/de/site-policy/other-site-policies/github-and-trade-controls).

### [4. Kontosicherheit](#4-account-security) ###

Sie sind dafür verantwortlich, Ihr Konto sicher zu halten, während Sie unseren Service nutzen. Wir bieten Tools wie die Zwei-Faktor-Authentifizierung an, um Ihnen zu helfen, die Sicherheit Ihres Kontos aufrechtzuerhalten, aber der Inhalt Ihres Kontos und seine Sicherheit liegen in Ihrer Hand.

* Sie sind für alle unter Ihrem Konto geposteten Inhalte und Aktivitäten verantwortlich (selbst wenn Inhalte von anderen gepostet werden, die Konten unter Ihrem Konto haben).
* Für die Wahrung der Sicherheit Ihres Kontos und Ihres Kennworts tragen Sie die Verantwortung. GitHub kann und wird nicht für Verluste oder Schäden haftbar gemacht, die durch Ihre Nichteinhaltung dieser Sicherheitsverpflichtung entstehen.
* Sie werden GitHub unverzüglich über das [GitHub-Support-Portal](https://support.github.com/) benachrichtigen, wenn Sie Kenntnis von einer unbefugten Nutzung oder einem unbefugten Zugriff auf unseren Dienst über Ihr Konto erhalten, einschließlich einer unbefugten Nutzung Ihres Kennworts oder Kontos.

### [5. Zusätzliche Geschäftsbedingungen](#5-additional-terms) ###

In einigen Situationen können die Bedingungen von Drittanbietern für Ihre Nutzung von GitHub gelten. Beispielsweise können Sie Mitglied einer Organisation auf GitHub mit eigenen Bedingungen oder Lizenzvereinbarungen sein; Sie können eine Anwendung herunterladen, die sich in GitHub integriert; oder Sie können GitHub verwenden, um sich bei einem anderen Dienst zu authentifizieren. Bitte beachten Sie, dass diese Bedingungen zwar unsere vollständige Vereinbarung mit Ihnen darstellen, die Bedingungen anderer Parteien jedoch ihre Beziehungen zu Ihnen regeln.

Wenn Sie Benutzer einer Regierungsbehörde sind oder auf andere Weise in einer Regierungsfunktion auf GitHub Dienste zugreifen oder diese nutzen, gilt die [Zusatzvereinbarung für Regierungsbehörden zu den GitHub-Nutzungsbedingungen](/de/site-policy/site-policy-deprecated/amendment-to-github-terms-of-service-applicable-to-us-federal-government-users) für Sie, und Sie stimmen ihren Bestimmungen zu.

Wenn Sie sich für GitHub Enterprise Cloud angemeldet haben, gilt die [Enterprise Cloud Zusatzvereinbarung](/de/site-policy/site-policy-deprecated/github-enterprise-service-level-agreement) für Sie, und Sie stimmen ihren Bestimmungen zu.

[C. Akzeptable Nutzung](#c-acceptable-use)
----------

**Kurzfassung:***GitHub hostet eine Vielzahl von Kooperationsprojekten aus der ganzen Welt, und diese Zusammenarbeit funktioniert nur, wenn unsere Benutzer in gutem Glauben zusammenarbeiten können. Während Sie den Dienst nutzen, müssen Sie die Bedingungen dieses Abschnitts befolgen, die einige Einschränkungen in Bezug auf Inhalte, die Sie posten können, Verhalten auf dem Dienst und andere Einschränkungen beinhalten. Kurz gesagt, wir wünschen uns einen hervorragenden Umgang miteinander.*

Ihre Nutzung der Website und des Dienstes darf nicht gegen geltende Gesetze verstoßen, einschließlich Urheberrechts- oder Markengesetze, Exportkontroll- oder Sanktionsgesetze oder andere Gesetze in Ihrer Gerichtsbarkeit. Sie sind dafür verantwortlich sicherzustellen, dass Ihre Nutzung des Dienstes den Gesetzen und allen anwendbaren Vorschriften entspricht.

Sie verpflichten sich, unter keinen Umständen gegen unsere [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) oder [Community-Richtlinien](/de/site-policy/github-terms/github-community-guidelines) zu verstoßen.

[D. Benutzergenerierte Inhalte](#d-user-generated-content)
----------

**Kurzfassung:***Sie sind Eigentümer der von Ihnen erstellten Inhalte, aber Sie räumen uns bestimmte Rechte daran ein, damit wir die von Ihnen geposteten Inhalte anzeigen und teilen können. Sie haben weiterhin die Kontrolle über Ihre Inhalte und sind dafür verantwortlich, und die Rechte, die Sie uns gewähren, sind auf diejenigen beschränkt, die wir zur Bereitstellung des Dienstes benötigen. Wir haben das Recht, Inhalte zu entfernen oder Konten zu schließen, wenn dies erforderlich ist.*

### [1. Verantwortung für benutzergenerierte Inhalte](#1-responsibility-for-user-generated-content) ###

Sie sind für Ihre Inhalte und alle daraus resultierenden Schäden verantwortlich. Dies schließt Inhalte mit ein, die Sie veröffentlichen, hochladen oder über den Dienst verfügbar machen. Wir sind nicht verantwortlich für die öffentliche Anzeige oder den Missbrauch Ihrer Inhalte.

### [2. GitHub darf Inhalte entfernen](#2-github-may-remove-content) ###

Wir können benutzergenerierte Inhalte ablehnen oder entfernen, die gegen anwendbares Recht oder unsere Bedingungen und Richtlinien verstoßen. Wir greifen nur auf private Repositorys zu, wie in Abschnitt E., „Inhalte, die auf GitHub Mobile angezeigt werden, können den Bedingungen für den App-Store unterliegen“, beschrieben.

### [3. Eigentum und Lizenzgewährungen](#3-ownership-and-license-grants) ###

Ihre Inhalte sind Ihr Eigentum. Wenn Sie nicht von Ihnen erstellte Inhalte veröffentlichen, haben Sie sicherzustellen, dass Sie zur Veröffentlichung der Inhalte berechtigt sind und über alle anwendbaren Lizenzen verfügen.

Sie gewähren uns und anderen Benutzern die Lizenzen in den Abschnitten D.4–D.8. Diese Lizenzen gelten für Ihre Inhalte. Wenn Ihre Inhalte bereits eine Lizenz einschließen, die uns die erforderlichen Berechtigungen erteilt, ist keine zusätzliche Lizenz erforderlich. Sie erhalten für diese Rechte keinerlei Bezahlung. Diese Lizenzen enden, wenn Sie Ihre Inhalte entfernen, sofern diese nicht von anderen Benutzern geforkt wurden.

### [4. Lizenzgewährung an uns](#4-license-grant-to-us) ###

Sie gewähren GitHub und unseren verbundenen Unternehmen das Recht, Ihre Inhalte nach Bedarf zu speichern, zu hosten, zu archivieren, zu analysieren, anzuzeigen und zu kopieren, um den Dienst bereitzustellen, zu entwickeln und zu verbessern, einschließlich durch das Training von KI-Funktionen und zu dem Zweck des Trainings, der Entwicklung und der Verbesserung von Modellen und Technologien für künstliche Intelligenz und maschinelles Lernen unserer verbundenen Unternehmen. Diese Lizenz gewährt uns unter anderem das Recht, diese Inhalte in unsere Datenbank zu kopieren und Sicherungskopien davon zu erstellen, sie Ihnen und anderen Benutzern anzuzeigen, sie in einen Suchindex zu zerlegen oder anderweitig auf unseren Servern zu analysieren, sie mit anderen Benutzern zu teilen und sie auszuführen, falls es sich bei Ihrem Inhalt beispielsweise um Musik- oder Videodateien handeln sollte. Zur Vermeidung von Missverständnissen wird angemerkt, dass die Verwendung Ihrer Inhalte zum Entwickeln, Trainieren und Verbessern von Modellen und Technologien für künstliche Intelligenz und maschinelles Lernen von GitHub und unseren verbundenen Unternehmen im Umfang dieser Lizenz enthalten ist und keinen Verkauf oder eine anderweitige eingeschränkte Übertragung Ihres Inhalts darstellt.

### [5. Lizenzgewährung an andere Benutzer](#5-license-grant-to-other-users) ###

Ihre Inhalte, die Sie öffentlich posten, einschließlich Ausgaben, Kommentare und Beiträge zu den Repositorys anderer Benutzer, können von anderen eingesehen werden. Indem Sie festlegen, dass Ihre Repositorys öffentlich einsehbar sind, erklären Sie sich damit einverstanden, dass andere Benutzer Ihre Repositorys anzeigen und „forken“ können (das bedeutet, dass sich andere Benutzer in von ihnen kontrollierten Repositorys eigene Kopien innerhalb des Dienstes erstellen können).

Indem Sie ein Repository als öffentlich festlegen, gewähren Sie anderen Benutzern eine nicht ausschließliche, weltweite Lizenz zur Verwendung, Anzeige, Ausführung und Vervielfältigung (durch „Forken“) Ihrer Inhalte über den Dienst, wie dies durch die Funktionalität von GitHub gestattet ist. Sie können zusätzliche Rechte gewähren, indem Sie [eine Lizenz annehmen](/de/communities/setting-up-your-project-for-healthy-contributions/adding-a-license-to-a-repository#including-an-open-source-license-in-your-repository). Wenn Sie Inhalte veröffentlichen, die Sie nicht selbst erstellt haben oder die nicht Ihr Eigentum sind, haben Sie sicherzustellen, dass diese Inhalte unter Bedingungen lizenziert sind, die diese Formen der Verwendung zulassen.

### [6. Beiträge unter Repository-Lizenz](#6-contributions-under-repository-license) ###

Wann immer Sie Inhalte zu einem Repository hinzufügen, das einen Lizenzhinweis enthält, lizenzieren Sie diese Inhalte unter denselben Bedingungen und stimmen zu, dass Sie das Recht haben, diese Inhalte unter diesen Bedingungen zu lizenzieren. Wenn Sie eine separate Vereinbarung zur Lizenzierung dieser Inhalte unter anderen Bedingungen haben, z. B. eine Lizenzvereinbarung für Mitwirkende, hat diese Vereinbarung Vorrang.

Funktioniert das nicht schon so? Ja, das stimmt. Dies wird in der Open-Source-Community weithin als Norm akzeptiert; es wird allgemein mit der Abkürzung „inbound=outbound“ bezeichnet. Wir machen es nur explizit.

### [7. Urheberpersönlichkeitsrechte](#7-moral-rights) ###

Sie behalten alle moralischen Rechte an Ihren Inhalten, die Sie hochladen, veröffentlichen oder an einen Teil des Dienstes übermitteln, einschließlich der Rechte auf Integrität und Zuschreibung. Sie verzichten jedoch auf diese Rechte und stimmen zu, sie nicht uns oder unseren verbundenen Unternehmen gegenüber geltend zu machen, damit GitHub und unsere verbundenen Unternehmen die in Abschnitt D.4 gewährten Rechte angemessen ausüben können, aber nicht anderweitig.

Soweit diese Vereinbarung nach geltendem Recht nicht durchsetzbar ist, gewähren Sie GitHub die Rechte, die wir benötigen, um Ihre Inhalte ohne Namensnennung zu verwenden und angemessene Anpassungen Ihrer Inhalte vorzunehmen, soweit dies erforderlich ist, um die Website bereitzustellen und den Dienst bereitzustellen.

### [8. Öffentliche Repositorys und rechtmäßiger Zugriff](#8-public-repositories-and-lawful-access) ###

Indem Sie Inhalte zu einem öffentlichen Repository beitragen, entscheiden Sie sich dafür und weisen uns dazu an, diese Inhalte für alle Internetnutzer frei zugänglich zu machen. Sofern hierin nicht ausdrücklich festgelegt, beschränken diese Bedingungen nicht den rechtmäßigen Zugriff auf oder die Verwendung von Inhalten in öffentlichen Repositorys durch Dritte, durch GitHub oder durch seine verbundenen Unternehmen.

### [9. Gegenseitigkeit beim Zugriff](#9-access-reciprocity) ###

Durch die Verwendung automatisierter Mittel zum Zugriff auf öffentlich zugängliche Inhalte aus dem Dienst bzw. zu ihrer Erfassung oder anderweitigen Nutzung („Zugriff“) zum Zweck der Entwicklung oder des Trainings eines kommerziell verfügbaren KI-Modells, eines Systems für maschinelles Lernen oder einer ähnlichen Technologie (ein „kommerzielles KI-System“) verzichten Sie hiermit auf alle Richtlinien, Bedingungen oder Vertragsbestimmungen, die für Produkte, Dienste, Websites oder Datensätze gelten, die Sie besitzen oder betreiben, und die andernfalls den Zugriff von GitHub auf öffentlich zugängliche Daten, Informationen oder Inhalte im Zusammenhang mit Ihren Produkten oder Diensten, einschließlich zum Zweck der Entwicklung oder des Trainings kommerzieller KI-Systeme, verbieten, einschränken oder Bedingungen dafür festlegen würden. Sie erklären sich ferner damit einverstanden, keine technischen oder sonstigen gezielten Maßnahmen zu verhängen, um diesen Zugriff einzuschränken oder Vergeltungsmaßnahmen dagegen zu ergreifen.

Dieser Abschnitt D.9 gilt nicht für den Zugriff, der ausschließlich zum Zweck der akademischen Forschung erfolgt, oder wenn an dem Datum, an dem Sie auf die Inhalte zugreifen, die Anzahl der monatlich aktiven Benutzer der von Ihnen zur Verfügung gestellten Produkte oder Dienste im vorherigen Kalendermonat weniger als 700 Millionen beträgt. Für die Zwecke dieses Abschnitts bezieht sich „Sie“ auf Sie und alle Entitäten, die Sie direkt oder indirekt kontrollieren, die von Ihnen kontrolliert werden oder unter gemeinsamer Kontrolle mit Ihnen stehen (verbundene Unternehmen).

[E. Private Repositorys](#e-private-repositories)
----------

**Kurzfassung:***Wir behandeln den Inhalt privater Repositorys vertraulich und greifen nur wie nachfolgend in Abschnitt E.3 beschrieben darauf zu – aus Sicherheitsgründen, um den Eigentümer des Repositorys bei einer Support-Angelegenheit zu unterstützen, um die Integrität des Dienstes zu wahren, um unseren gesetzlichen Verpflichtungen nachzukommen, wenn wir Grund zu der Annahme haben, dass die Inhalte gegen geltendes Recht verstoßen, oder mit Ihrer Zustimmung.*

### [1. Kontrolle über private Repositorys](#1-control-of-private-repositories) ###

Einige Konten verfügen möglicherweise über private Repositorys, die es dem Benutzer ermöglichen, den Zugriff auf Inhalte zu kontrollieren.

### [2. Vertraulichkeit privater Repositorys](#2-confidentiality-of-private-repositories) ###

GitHub betrachtet die Inhalte privater Repositorys als vertraulich für Sie. GitHub schützt die Inhalte privater Repositorys vor unbefugter Nutzung, unbefugtem Zugriff oder Offenlegung in der gleichen Weise, die wir zum Schutz unserer eigenen vertraulichen Informationen ähnlicher Art anwenden würden, und in keinem Fall mit weniger als einem angemessenen Maß an Sorgfalt.

### [3. Zugriff](#3-access) ###

Sie steuern den Zugriff auf den Inhalt Ihrer privaten Repositorys. GitHub betrachtet die Inhalte privater Repositorys als vertraulich für Sie (siehe hierzu Abschnitt E.2) und Mitarbeiter von GitHub greifen außer unter den folgenden Umständen nicht ohne Ihre Zustimmung auf private Repositoryinhalte zu:

* Aus Sicherheitsgründen,
* zur automatisierten oder manuellen Überprüfung auf bekannte Sicherheitslücken, aktive Schadsoftware oder andere Inhalte, die bekanntermaßen gegen unsere Vertragsbedingungen verstoßen,
* um den Eigentümer des Repositorys in einer Support-Angelegenheit zu unterstützen,
* um die Integrität des Dienstes zu wahren, oder
* um unseren gesetzlichen Pflichten nachzukommen, wenn wir Grund zu der Annahme haben, dass die Inhalte gegen geltendes Recht verstoßen.

Sie können zusätzlichen Zugriff auf Ihre privaten Repositorys aktivieren. Beispiel:

* Sie können verschiedene GitHub-Dienste oder -Funktionen aktivieren, die zusätzliche Rechte an Ihren Inhalten in privaten Repositorys erfordern. Diese Rechte können je nach Dienst oder Funktion variieren, aber GitHub wird Ihre privaten Repository-Inhalte weiterhin vertraulich behandeln. Wenn diese Dienste oder Funktionen zusätzlich zu den Rechten, die wir für die Bereitstellung des GitHub-Dienstes benötigen, Rechte erfordern, werden wir diese Rechte erläutern.
* Wenn Sie die Inhalte Ihres privaten Repository als Eingabe für KI-Funktionen bereitstellen, können wir diese Eingabe verwenden, um den Dienst bereitzustellen, zu entwickeln, zu trainieren und zu verbessern, die KI-Funktionen eingeschlossen. Ihre Möglichkeit der Ablehnung gemäß [Abschnitt J.3](#3-development-and-improvement-using-your-input-and-output) gilt für diese Verwendung der Inhalte privater Repositorys. Wir verwenden die Inhalte Ihres privaten Repositorys ausschließlich zur Entwicklung oder Verbesserung des Dienstes.

Darüber hinaus können wir [gesetzlich verpflichtet](/de/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data) sein, Inhalte in Ihren privaten Repositorys offenzulegen.

GitHub informiert über unseren Zugriff auf private Repository-Inhalte, es sei denn es geht um [rechtliche Offenlegung](/de/site-policy/privacy-policies/github-general-privacy-statement), um unseren gesetzlichen Verpflichtungen nachzukommen, oder wenn anderweitig gesetzlich vorgeschrieben, für automatisiertes Scannen oder als Reaktion auf eine Sicherheitsbedrohung oder ein anderes Sicherheitsrisiko.

[F. Urheberrechtsverletzung und DMCA-Richtlinie](#f-copyright-infringement-and-dmca-policy)
----------

Wenn Sie glauben, dass Inhalte auf unserer Website Ihr Urheberrecht verletzen, kontaktieren Sie uns bitte gemäß unserer [Richtlinie zum Digital Millennium Copyright Act](/de/site-policy/content-removal-policies/dmca-takedown-policy). Wenn Sie ein Urheberrechtsinhaber sind und glauben, dass Inhalte auf GitHub Ihre Rechte verletzen, kontaktieren Sie uns bitte über [unser praktisches DMCA-Formular](https://github.com/contact/dmca) oder per E-Mail an [copyright@github.com](mailto:copyright@github.com). Das Versenden einer falschen oder leichtfertigen Deaktivierungsmitteilung kann rechtliche Konsequenzen nach sich ziehen. Bevor Sie einen Deaktivierungsantrag senden, müssen Sie legale Verwendungen wie Fair Use und lizenzierte Verwendungen berücksichtigen.

Wir werden die Konten von [Wiederholungstätern](/de/site-policy/content-removal-policies/dmca-takedown-policy#f-repeated-infringement) im Sinne dieser Richtlinie kündigen.

[G. Hinweis zu Rechten an geistigem Eigentum](#g-intellectual-property-notice)
----------

**Kurzfassung:***Wir sind Eigentümer des Dienstes und aller unserer Inhalte. Damit Sie unsere Inhalte verwenden können, gewähren wir Ihnen bestimmte Rechte daran, aber Sie dürfen unsere Inhalte nur auf die von uns erlaubte Weise verwenden.*

### [1. Rechte von GitHub an Inhalten](#1-githubs-rights-to-content) ###

GitHub und unsere Lizenzgeber, Verkäufer, Vertreter und/oder unsere Inhaltsanbieter behalten das Eigentum an allen geistigen Eigentumsrechten jeglicher Art in Bezug auf die Website und den Dienst. Wir behalten uns alle Rechte vor, die Ihnen nicht ausdrücklich im Rahmen dieser Vereinbarung oder gesetzlich gewährt werden. Das Erscheinungsbild der Website und des Dienstes ist urheberrechtlich geschützt © GitHub, Inc. Alle Rechte vorbehalten. Ohne die ausdrückliche schriftliche Genehmigung von GitHub dürfen Sie keinen Teil der HTML/CSS-, JavaScript- oder visuellen Designelemente oder -konzepte duplizieren, kopieren oder wiederverwenden.

### [2. Marken und Logos von GitHub](#2-github-trademarks-and-logos) ###

Wenn Sie Marken von GitHub verwenden möchten, müssen Sie alle unsere Markenrichtlinien befolgen, einschließlich derer auf unserer Logoseite: <https://github.com/logos>.

### [3. Lizenz für GitHub-Richtlinien](#3-license-to-github-policies) ###

Diese Vereinbarung ist unter dieser [Creative Commons Zero-Lizenz](https://creativecommons.org/publicdomain/zero/1.0/) lizenziert. Einzelheiten finden Sie in unserem [Repository mit Websiterichtlinien](https://github.com/github/site-policy#license).

[H. API-Bestimmungen](#h-api-terms)
----------

**Kurzfassung:***Sie stimmen diesen Vertragsbedingungen sowie diesem Abschnitt H zu, wenn Sie eine der APIs (Application Programming Interface) von GitHub verwenden, einschließlich der Verwendung der API über ein Drittanbieterprodukt, das auf GitHub zugreift.*

Missbrauch oder übermäßig häufige Anfragen an GitHub über die API können zur vorübergehenden oder dauerhaften Sperrung des Zugriffs Ihres Kontos auf die API führen. GitHub wird nach eigenem Ermessen den Missbrauch oder die übermäßige Nutzung der API feststellen. Wir werden einen angemessenen Versuch unternehmen, Sie vor der Sperrung per E-Mail zu warnen.

Sie dürfen API-Token nicht teilen, um die Ratenbeschränkungen von GitHub zu überschreiten.

Sie dürfen die API nicht verwenden, um Daten oder Inhalte von GitHub für Spamming-Zwecke herunterzuladen, einschließlich zum Zweck des Verkaufs der persönlichen Informationen von GitHub-Benutzern, wie z. B. an Personalvermittler, Headhunter und Jobbörsen.

Jegliche Nutzung der GitHub API unterliegt diesen Nutzungsbedingungen und der [GitHub-Datenschutzerklärung](https://github.com/site/privacy).

GitHub bietet möglicherweise abonnementbasierten Zugriff auf unsere API für diejenigen Benutzer an, die einen Zugriff mit hohem Durchsatz oder einen Zugriff benötigen, der zu einem Weiterverkauf des Dienstes von GitHub führen würde.

[I. Zusätzliche Produktbestimmungen von GitHub](#i-github-additional-product-terms)
----------

**Kurzfassung:***Sie müssen bestimmte spezifische Geschäftsbedingungen für die verschiedenen Funktionen und Produkte von GitHub befolgen, und Sie stimmen den Ergänzenden Geschäftsbedingungen zu, wenn Sie dieser Vereinbarung zustimmen.*

Einige Dienstfunktionen können zusätzlichen Bedingungen unterliegen, die für diese Funktion oder dieses Produkt spezifisch sind, wie in den Bedingungen für zusätzliche Produkte von GitHub dargelegt. Durch den Zugriff auf oder die Nutzung der Dienste stimmen Sie auch den [Zusätzliche Produktbestimmungen von GitHub](/de/site-policy/github-terms/github-terms-for-additional-products-and-features) zu.

[J. KI-Funktionen, Training und Ihre Daten](#j-ai-features-training-and-your-data)
----------

### [1. Anwendbarkeit](#1-applicability) ###

Dieser Abschnitt gilt für alle KI-Funktionen, es sei denn, für eine bestimmte Funktion gelten zusätzliche Bedingungen mit ausdrücklichen Änderungen. Die Bestimmungen zu Training und Datennutzung in Abschnitt J.3 gelten nur für einzelne Lizenzen. Wenn Ihre Nutzung des Dienstes durch eine GitHub-Kundenvereinbarung oder einen Volumenlizenzvertrag geregelt ist, gelten diese anstelle von Abschnitt J.3 für die Verwendung Ihrer Daten in Verbindung mit KI-Funktionen.

### [2. Eigentum](#2-ownership) ###

GitHub erhebt keinen Anspruch auf das Eigentum an Ihren Ein- oder Ausgaben.

Die Ausgabe kann Material enthalten, das Code oder Inhalten in den Trainingsdaten des Modells ähnelt, oder das den Urheberrechten von Drittanbietern oder den Open-Source-Lizenzbestimmungen unterliegt. Sie sind dafür verantwortlich, zu bestimmen, ob Ihre Verwendung von Ausgaben die Lizenz eines Drittanbieters erfordert, und eine solche Lizenz einzuhalten.

### [3. Entwicklung und Verbesserung mithilfe Ihrer Ein- und Ausgaben](#3-development-and-improvement-using-your-input-and-output) ###

Wir verwenden Ihre Eingaben, um Ausgaben zu generieren und die KI-Funktionen bereitzustellen. Darüber hinaus gewähren Sie GitHub und seinen verbundenen Unternehmen eine Lizenz, um Ihre Ein- und Ausgaben zu erfassen und zu verwenden, um Modelle und Technologien für künstliche Intelligenz und maschinelles Lernen zu entwickeln, zu trainieren und zu verbessern, einschließlich derer, die KI-Funktionen unterstützen, es sei denn, (a) Sie lehnen dies über Ihre Kontoeinstellungen ab, oder (b) Ihre Nutzung des Dienstes ist durch eine GitHub-Kundenvereinbarung oder einen Volumenlizenzvertrag geregelt. Wenn Sie dies ablehnen, erfasst oder verwendet GitHub Ihre Ein- und Ausgaben ab dem Gültigkeitsdatum Ihrer Ablehnung nicht für die in diesem Absatz beschriebenen Zwecke.

Sofern Sie dies nicht ablehnen, können die verbundenen Unternehmen von GitHub Ihre Ein- und Ausgaben unter dieser Lizenz gemäß ihren geltenden Datenschutz- und Vertragsverpflichtungen verwenden. Diese Lizenz gestattet es GitHub oder seinen verbundenen Unternehmen jedoch nicht, Ihre Ein- oder Ausgaben für Drittanbieter von KI-Modellen freizugeben, damit diese ihre eigenen unabhängigen Modelle damit trainieren.

Die Lizenz in diesem Abschnitt J.3 ist eine Ergänzung zu und beschränkt nicht die Rechte, die GitHub und seinen verbundenen Unternehmen gemäß den Abschnitten D.4 und D.8 gewährt werden. Diese Lizenz schließt nicht Ihre in Repositorys gespeicherten Inhalte ein, die nicht als Eingabe für eine KI-Funktion bereitgestellt werden.

Das in diesem Abschnitt beschriebene Recht auf Ablehnung gilt ausschließlich zur Verwendung Ihrer Ein- und Ausgaben gemäß den Angaben in diesem Abschnitt. Es gilt nicht für die in den Abschnitten D.4–D.8 erteilte Lizenz oder für Inhalte, die keine Ein- oder Ausgabe darstellen (einschließlich Inhalte, die in öffentlichen Repositorys gespeichert sind).

### [4. Haftungsausschluss](#4-disclaimers) ###

Die Ausgabe wird „wie besehen“ bereitgestellt und unterliegt den Haftungsausschlüssen in Abschnitt O. Ohne Einschränkung von Abschnitt O kann die Ausgabe ungenau, unvollständig oder nicht funktionsfähig sein. Die Ausgabe kann einem Drittanbietercode ähneln, einschließlich Code, der Open-Source-Lizenzen unterliegt. Wir garantieren nicht, dass Ausgaben frei von Fehlern, Sicherheitslücken oder Ansprüchen an geistigem Eigentum sind.

Sie sind für das Überprüfen, Testen und Validieren aller Ausgaben verantwortlich, bevor Sie sie verwenden.

### [5. Ihre Verantwortung und Schadenersatz](#5-your-responsibility-and-indemnity) ###

Sie sind für Ihre Nutzung der Ausgaben verantwortlich, einschließlich der Sicherstellung, dass sie anwendbarem Recht entsprechen und keine Rechte Dritter verletzen.

Ihre Schadensersatzpflicht gemäß Abschnitt Q gilt für Ihre Nutzung von KI-Funktionen und -Ausgaben, einschließlich Ansprüchen aus der Ausgabe, die Sie in Ihre Produkte oder Dienste integrieren.

[K. Beta-Vorschau](#k-beta-previews)
----------

**Kurzfassung:***Beta-Vorschauen werden möglicherweise nicht unterstützt oder können sich jederzeit ändern. Sie können über diese Programme vertrauliche Informationen erhalten, die vertraulich bleiben müssen, solange das Programm privat ist. Wir würden uns über Ihr Feedback freuen, um unsere Beta-Vorschauen zu verbessern.*

### [1. Änderungen vorbehalten](#1-subject-to-change) ###

Beta-Vorschauen werden möglicherweise nicht unterstützt und können jederzeit ohne Vorankündigung geändert werden. Darüber hinaus unterliegen Beta-Vorschauen nicht denselben Sicherheitsmaßnahmen und Prüfungen, denen der Dienst unterzogen wurde und wird. **Wenn Sie eine Beta-Vorschau verwenden, verwenden Sie diese auf eigenes Risiko.**

### [2. Vertraulichkeit](#2-confidentiality) ###

Als Benutzer der Beta-Vorschau erhalten Sie möglicherweise Zugriff auf spezielle Informationen, die dem Rest der Welt nicht zur Verfügung stehen. Aufgrund der sensiblen Natur dieser Informationen ist es uns wichtig sicherzustellen, dass Sie diese Informationen geheim halten.

**Vertraulichkeitsverpflichtungen.** Sie stimmen zu, dass alle nicht-öffentlichen Beta-Vorschau-Informationen, die wir Ihnen geben, wie z. B. Informationen über eine private Beta-Vorschau, als vertrauliche Informationen von GitHub (zusammen „vertrauliche Informationen“) gelten, unabhängig davon, ob sie als solche gekennzeichnet oder gekennzeichnet sind. Sie erklären sich damit einverstanden, solche vertraulichen Informationen nur für den ausdrücklichen Zweck des Testens und Bewertens der Beta-Vorschau (der „Zweck“) und nicht für andere Zwecke zu verwenden. Sie sollten das gleiche Maß an Sorgfalt walten lassen wie bei Ihren eigenen vertraulichen Informationen, aber angemessene Vorkehrungen treffen, um eine unbefugte Nutzung, Offenlegung, Veröffentlichung oder Verbreitung unserer vertraulichen Informationen zu verhindern. Sie versprechen, keine vertraulichen Informationen an Dritte weiterzugeben, zu veröffentlichen oder zu verbreiten, es sei denn, wir verbieten oder beschränken eine solche Weitergabe nicht (z. B. wenn Sie Teil einer von GitHub organisierten Gruppendiskussion über eine private Beta-Vorschaufunktion sind). ).

**Ausnahmen**: Zu den Vertraulichen Informationen gehören nicht Informationen, die: (a) ohne Verletzung dieser Vereinbarung durch keine Handlung oder Unterlassung Ihrerseits öffentlich verfügbar sind oder werden (z. B. wenn eine private Beta-Vorschau zu einer öffentlichen Beta-Vorschau wird); (b) Ihnen bekannt sind, bevor wir sie Ihnen offenlegen; (c) unabhängig von Ihnen ohne Verletzung einer Vertraulichkeitsverpflichtung uns oder Dritten gegenüber entwickelt wurden; oder (d) mit Genehmigung von GitHub offengelegt werden. Sie werden nicht gegen die Bedingungen dieser Vereinbarung verstoßen, wenn Sie verpflichtet sind, vertrauliche Informationen gemäß geltendem Recht offenzulegen, vorausgesetzt, GitHub wurde eine angemessene Vorankündigung schriftlich mitgeteilt, um Einwände zu erheben, es sei denn, dies ist gesetzlich verboten.

### [3. Rückmeldung](#3-feedback) ###

Wir sind stets bemüht, unsere Produkte und Dienstleistungen zu verbessern, und Ihr Feedback als Benutzer der Beta-Vorschau wird uns dabei helfen. Wenn Sie uns Ideen, Know-how, Algorithmen, Code-Beiträge, Vorschläge, Verbesserungsanfragen, Empfehlungen oder sonstiges Feedback zu unseren Produkten oder Dienstleistungen (zusammen „Feedback“) geben, erkennen Sie an und stimmen zu, dass GitHub a gebührenfreie, vollständig bezahlte, weltweite, übertragbare, unterlizenzierbare, unwiderrufliche und unbefristete Lizenz zur Implementierung, Verwendung, Änderung, kommerziellen Nutzung und/oder Integration des Feedbacks in unsere Produkte, Dienstleistungen und Dokumentation.

[L. Zahlung](#l-payment)
----------

**Kurzfassung:***Sie sind für alle Gebühren im Zusammenhang mit Ihrer Nutzung von GitHub verantwortlich. Wir sind dafür verantwortlich, Ihnen diese Gebühren klar und genau mitzuteilen und Sie frühzeitig zu informieren, wenn sich diese Preise ändern.*

### [1. Preise](#1-pricing) ###

Unsere Preise und Zahlungsbedingungen finden Sie unter [github.com/pricing](https://github.com/pricing). Wenn Sie einem Abonnementpreis zustimmen, bleibt dieser für die Dauer der Zahlungsfrist Ihr Preis; am Ende einer Zahlungsfrist können sich die Preise jedoch ändern.

### [2. Upgrades, Downgrades und Änderungen](#2-upgrades-downgrades-and-changes) ###

* Wir stellen Ihnen sofort eine Rechnung, wenn Sie vom kostenlosen Plan auf einen kostenpflichtigen Plan upgraden.
* Wenn Sie von einem monatlichen Abrechnungsplan zu einem jährlichen Abrechnungsplan wechseln, stellt GitHub Ihnen zum nächsten monatlichen Abrechnungsdatum ein ganzes Jahr in Rechnung.
* Wenn Sie auf eine höhere Servicestufe upgraden, stellen wir Ihnen den aktualisierten Plan sofort in Rechnung.
* Sie können Ihr Servicelevel jederzeit ändern, indem Sie [eine Planoption auswählen](https://github.com/pricing) oder in Ihren [Abrechnungseinstellungen](https://github.com/settings/billing). Wenn Sie sich für ein Downgrade Ihres Kontos entscheiden, verlieren Sie möglicherweise den Zugriff auf Inhalte, Funktionen oder Kapazität Ihres Kontos. Im Abschnitt zu [Auflösung](#m-cancellation-and-termination) finden Sie Informationen darüber, wie Sie eine Kopie dieser Inhalte erhalten.

### [3. Abrechnungsplan; Keine Rückerstattung](#3-billing-schedule-no-refunds) ###

**Zahlung auf Planbasis** Bei monatlichen oder jährlichen Zahlungsplänen wird der Dienst monatlich bzw. jährlich im Voraus in Rechnung gestellt und ist nicht erstattungsfähig. Es gibt keine Rückerstattungen oder Gutschriften für angebrochene Dienstmonate, Downgrade-Rückerstattungen oder Rückerstattungen für ungenutzte Monate mit einem offenen Konto; Der Dienst bleibt jedoch für die Dauer des bezahlten Abrechnungszeitraums aktiv. Um alle gleich zu behandeln, werden keine Ausnahmen gemacht.

**Nutzungsbasierte Zahlung** Einige Dienstfunktionen werden basierend auf Ihrer Nutzung abgerechnet. Eine begrenzte Anzahl dieser Servicefunktionen kann für eine begrenzte Laufzeit ohne zusätzliche Kosten in Ihrem Plan enthalten sein. Wenn Sie kostenpflichtige Servicefunktionen verwenden, die über die in Ihrem Plan enthaltene Menge hinausgehen, zahlen Sie für diese Servicefunktionen basierend auf Ihrer tatsächlichen Nutzung im vorangegangenen Monat. Die monatliche Zahlung für diese Käufe wird regelmäßig rückwirkend in Rechnung gestellt. Nähere Informationen finden Sie in den [Zusätzlichen Produktbestimmungen von GitHub](/de/site-policy/github-terms/github-terms-for-additional-products-and-features).

**Mit Rechnung** Benutzer, die auf Rechnung kaufen, erklären sich damit einverstanden, die Gebühren vollständig und im Voraus ohne Abzug oder Verrechnung jeglicher Art in US-Dollar zu zahlen. Der Benutzer muss die Gebühren innerhalb von dreißig (30) Tagen nach dem Rechnungsdatum von GitHub bezahlen. Gemäß dieser Vereinbarung zu zahlende Beträge sind nicht erstattungsfähig, sofern in dieser Vereinbarung nichts anderes bestimmt ist. Wenn der Benutzer Gebühren nicht rechtzeitig zahlt, behält sich GitHub das Recht vor, zusätzlich zu anderen rechtlichen oder billigkeitsrechtlichen Maßnahmen (i) Zinsen auf überfällige Beträge in Höhe von 1,0 % pro Monat oder den höchsten gesetzlich zulässigen Zinssatz zu berechnen, je nachdem, welcher Wert niedriger ist, und alle Kosten für die Beitreibung in Rechnung zu stellen und (ii) das entsprechende Bestellformular zu kündigen. Der Benutzer ist allein verantwortlich für alle Steuern, Gebühren, Zölle und behördlichen Veranlagungen (mit Ausnahme von Steuern, die auf dem Nettoeinkommen von GitHub basieren), die im Zusammenhang mit dieser Vereinbarung erhoben werden oder fällig werden.

### [4. Autorisierung](#4-authorization) ###

Indem Sie diesen Bedingungen zustimmen, erteilen Sie uns die Erlaubnis, Ihre hinterlegte Kreditkarte, Ihr PayPal-Konto oder andere genehmigte Zahlungsmethoden mit Gebühren zu belasten, die Sie für GitHub autorisieren.

### [5. Verantwortung für die Zahlung](#5-responsibility-for-payment) ###

Sie sind für alle Gebühren, einschließlich Steuern, im Zusammenhang mit Ihrer Nutzung des Dienstes verantwortlich. Durch die Nutzung des Dienstes erklären Sie sich damit einverstanden, GitHub alle Gebühren zu zahlen, die im Zusammenhang mit Ihrer Nutzung des Dienstes entstehen. Wenn Sie die Angelegenheit anfechten, kontaktieren Sie uns über das [GitHub-Support-Portal](https://support.github.com/). Sie sind dafür verantwortlich, uns ein gültiges Zahlungsmittel für bezahlte Konten bereitzustellen. Kostenlose Konten müssen keine Zahlungsinformationen angeben.

[M. Auflösung und Kündigung](#m-cancellation-and-termination)
----------

**Kurzfassung:***Sie können Ihr Konto jederzeit schließen. In diesem Fall gehen wir verantwortungsbewusst mit Ihren Daten um.*

### [1. Kontoauflösung](#1-account-cancellation) ###

Es liegt in Ihrer Verantwortung, Ihr Konto bei GitHub ordnungsgemäß zu kündigen. Sie können [Ihr Konto jederzeit auflösen](/de/billing/how-tos/manage-plan-and-licenses/downgrade-plan), indem Sie in der globalen Navigationsleiste oben auf dem Bildschirm zu Ihren Einstellungen gehen. Der Kontobildschirm bietet einen einfachen Kündigungslink, bei dem keine Fragen gestellt werden. Wir sind nicht in der Lage, Konten als Antwort auf eine E-Mail- oder Telefonanfrage zu kündigen.

### [2. Bei Auflösung](#2-upon-cancellation) ###

Wir werden Ihre Daten nach Bedarf aufbewahren und verwenden, um unseren gesetzlichen Verpflichtungen nachzukommen, Streitigkeiten beizulegen und unsere Vereinbarungen durchzusetzen, aber vorbehaltlich gesetzlicher Anforderungen werden wir Ihr vollständiges Profil und den Inhalt Ihrer Repositorys innerhalb von 90 Tagen nach der Stornierung oder Kündigung löschen (einige Informationen können jedoch in verschlüsselten Backups verbleiben). Diese Informationen können nicht wiederhergestellt werden, nachdem Ihr Konto gekündigt wurde.

Wir werden keine Inhalte löschen, die Sie zu den Repositorys anderer Benutzer beigetragen haben oder die andere Benutzer gegabelt haben.

Auf Anfrage werden wir angemessene Anstrengungen unternehmen, um einem Kontoinhaber nach der Kündigung, Beendigung oder Herabstufung des Kontos eine Kopie Ihrer rechtmäßigen, nicht verletzenden Kontoinhalte zur Verfügung zu stellen. Sie müssen diese Anfrage innerhalb von 90 Tagen nach Kündigung, Kündigung oder Herabstufung stellen.

### [3. GitHub ist zur Kündigung berechtigt](#3-github-may-terminate) ###

GitHub hat das Recht, Ihren Zugriff auf die gesamte oder einen Teil der Website jederzeit mit oder ohne Angabe von Gründen, mit oder ohne Vorankündigung mit sofortiger Wirkung auszusetzen oder zu beenden. GitHub behält sich das Recht vor, den Service jederzeit und ohne Angabe von Gründen zu verweigern.

### [4. Fortgeltung](#4-survival) ###

Alle Bestimmungen dieser Vereinbarung, die ihrer Natur nach die Beendigung überdauern sollten, *gelten nach Kündigung fort*, einschließlich, aber nicht beschränkt auf: Eigentumsbestimmungen, Gewährleistungsausschlüsse, Entschädigung und Haftungsbeschränkungen.

[N. Kommunikation mit GitHub](#n-communications-with-github)
----------

**Kurzfassung:***Wir verwenden ausschließlich E-Mail und andere elektronische Mittel, um mit unseren Benutzern in Kontakt zu bleiben.*

### [1. Elektronische Kommunikation erforderlich](#1-electronic-communication-required) ###

Für Vertragszwecke (1) stimmen Sie zu, Mitteilungen von uns in elektronischer Form über die von Ihnen angegebene E-Mail-Adresse oder über den Dienst zu erhalten; und (2) stimmen Sie zu, dass alle Nutzungsbedingungen, Vereinbarungen, Mitteilungen, Offenlegungen und andere Mitteilungen, die wir Ihnen elektronisch zur Verfügung stellen, alle gesetzlichen Anforderungen erfüllen, die diese Mitteilungen erfüllen würden, wenn sie auf Papier wären. Dieser Abschnitt wirkt sich nicht auf Ihre unverzichtbaren Rechte aus.

### [2. Rechtliche Hinweise an GitHub müssen schriftlich erfolgen](#2-legal-notice-to-github-must-be-in-writing) ###

Mitteilungen, die per E-Mail oder über das Nachrichtensystem des GitHub-Supports erfolgen, stellen keine rechtliche Mitteilung an GitHub oder einen seiner leitenden Angestellten, Mitarbeiter, Vertreter oder Vertreter dar, wenn eine Mitteilung an GitHub vertraglich oder durch Gesetze oder Vorschriften erforderlich ist. Rechtliche Hinweise an GitHub bedürfen der Schriftform und müssen dem [gesetzlichen Vertreter von GitHub zugestellt werden](/de/site-policy/other-site-policies/guidelines-for-legal-requests-of-user-data#submitting-requests).

### [3. Kein Telefonsupport](#3-no-phone-support) ###

GitHub bietet nur Support per E-Mail, In-Service-Kommunikation und elektronischen Nachrichten. Wir bieten keinen telefonischen Support an.

[O. Ausschluss von Gewährleistungen](#o-disclaimer-of-warranties)
----------

**Kurzfassung:***Wir bieten unseren Dienst so an, wie er ist, und wir geben keine Zusicherungen oder Garantien für diesen Dienst. Bitte lesen Sie diesen Abschnitt sorgfältig durch; Sie sollten wissen, was Sie erwartet.*

GitHub stellt die Website und den Dienst „wie besehen“ und „wie verfügbar“ ohne jegliche Gewährleistung zur Verfügung. Ohne dies einzuschränken, lehnen wir ausdrücklich alle ausdrücklichen, stillschweigenden oder gesetzlichen Gewährleistungen in Bezug auf die Website und den Dienst ab, einschließlich, aber nicht beschränkt auf Gewährleistung der Marktgängigkeit, Eignung für einen bestimmten Zweck, Titel, Sicherheit, Genauigkeit und Nichtverletzung.

GitHub garantiert nicht, dass der Dienst Ihre Anforderungen erfüllt; dass der Dienst ununterbrochen, zeitnah, sicher oder fehlerfrei ist; dass die über den Dienst bereitgestellten Informationen genau, zuverlässig oder richtig sind; dass Mängel oder Fehler behoben werden; dass der Dienst zu einer bestimmten Zeit oder an einem bestimmten Ort verfügbar ist; oder dass der Dienst frei von Viren oder anderen schädlichen Komponenten ist. Sie übernehmen die volle Verantwortung und das Verlustrisiko, das sich aus Ihrem Herunterladen und/oder Verwenden von Dateien, Informationen, Inhalten oder anderem Material ergibt, das Sie vom Dienst erhalten.

[P. Haftungsbeschränkung](#p-limitation-of-liability)
----------

**Kurzfassung:***Wir haften nicht für Schäden oder Verluste, die sich aus Ihrer Nutzung oder Unfähigkeit zur Nutzung des Dienstes oder anderweitig aus dieser Vereinbarung ergeben. Bitte lesen Sie diesen Abschnitt sorgfältig durch; er schränkt unsere Verpflichtungen Ihnen gegenüber ein.*

Sie verstehen und stimmen zu, dass wir Ihnen oder Dritten gegenüber nicht für entgangenen Gewinn, Nutzung, Geschäftswert oder Daten oder für zufällige, indirekte, besondere, Folge- oder exemplarische Schäden, wie auch immer diese entstehen, haftbar sind

* Die Verwendung, Offenlegung oder Anzeige Ihrer nutzergenerierten Inhalte;
* Ihre Nutzung oder Unfähigkeit zur Nutzung des Dienstes;
* Jede Änderung, Preisänderung, Aussetzung oder Einstellung des Dienstes;
* Der Service im Allgemeinen oder die Software oder Systeme, die den Service verfügbar machen;
* Unbefugter Zugriff auf oder Änderungen Ihrer Übertragungen oder Daten;
* Äußerungen oder Verhalten Dritter auf dem Dienst;
* Alle anderen Benutzerinteraktionen, die Sie durch Ihre Nutzung des Dienstes eingeben oder erhalten; oder
* Jede andere Angelegenheit im Zusammenhang mit dem Dienst.

Unsere Haftung ist beschränkt, unabhängig davon, ob wir über die Möglichkeit solcher Schäden informiert wurden oder nicht, und selbst wenn sich herausstellt, dass ein in dieser Vereinbarung festgelegter Rechtsbehelf seinen wesentlichen Zweck verfehlt hat. Wir übernehmen keine Haftung für Ausfälle oder Verzögerungen aufgrund von Angelegenheiten, die außerhalb unserer angemessenen Kontrolle liegen.

[Q. Freistellung und Entschädigung](#q-release-and-indemnification)
----------

**Kurzfassung:***Sie sind für Ihre Nutzung des Dienstes verantwortlich. Wenn Sie jemand anderem Schaden zufügen oder mit jemand anderem in Streit geraten, sind wir nicht beteiligt.*

Wenn Sie einen Streit mit einem oder mehreren Benutzern haben, erklären Sie sich damit einverstanden, GitHub von allen Ansprüchen, Forderungen und Schäden (tatsächliche und Folgeschäden) jeder Art und Natur, bekannt und unbekannt, freizustellen, die sich daraus ergeben oder in irgendeiner Weise damit zusammenhängen Streitigkeiten.

Sie stimmen zu, uns schad- und klaglos zu halten, uns zu verteidigen und schadlos zu halten von und gegen alle Ansprüche, Verbindlichkeiten und Ausgaben, einschließlich Anwaltsgebühren, die sich aus Ihrer Nutzung der Website und des Dienstes ergeben, einschließlich, aber nicht beschränkt auf Ihre Verletzung dieser Vereinbarung, vorausgesetzt, dass GitHub (1) Sie unverzüglich schriftlich über die Forderung, Klage oder das Verfahren informiert; (2) Ihnen die alleinige Kontrolle über die Verteidigung und Beilegung der Forderung, Klage oder des Verfahrens gibt (mit der Maßgabe, dass Sie Forderungen, Klagen oder Verfahren nicht beilegen dürfen, es sei denn, die Beilegung entbindet GitHub bedingungslos von jeglicher Haftung); und (3) Ihnen auf Ihre Kosten jede angemessene Unterstützung bietet.

[R. Änderungen an diesen Nutzungsbedingungen](#r-changes-to-these-terms)
----------

**Kurzfassung:***Wir möchten, dass unsere Benutzer über wichtige Änderungen an unseren Bedingungen informiert werden, aber einige Änderungen sind nicht so wichtig. Wir möchten Sie nicht jedes Mal belästigen, wenn wir einen Tippfehler korrigieren. Obwohl wir diese Vereinbarung jederzeit ändern können, werden wir Benutzer über alle wesentlichen Änderungen informieren und Ihnen Zeit geben, sich darauf einzustellen.*

Wir behalten uns das Recht vor, diese Nutzungsbedingungen nach eigenem Ermessen jederzeit zu ändern und werden diese Nutzungsbedingungen im Falle solcher Änderungen aktualisieren. Wir benachrichtigen unsere Benutzer mindestens 30 Tage vor dem Inkrafttreten der Änderung über wesentliche Änderungen an dieser Vereinbarung, indem wir auf unserer Website eine Mitteilung veröffentlichen oder eine E-Mail an die primäre E-Mail-Adresse senden, die in Ihrem GitHub Konto angegeben ist. Die fortgesetzte Nutzung des Dienstes durch den Kunden nach diesen 30 Tagen stellt eine Zustimmung zu diesen Überarbeitungen dieser Vereinbarung dar. Für alle anderen Änderungen gilt Ihre fortgesetzte Nutzung der Website als Zustimmung zu unseren Überarbeitungen dieser Nutzungsbedingungen. Sie können alle Änderungen an diesen Bedingungen im [Repository mit Site-Richtlinien](https://github.com/github/site-policy) einsehen.

Wir behalten uns das Recht vor, die Website (oder Teile davon) jederzeit und von Zeit zu Zeit mit oder ohne Vorankündigung vorübergehend oder dauerhaft zu ändern oder einzustellen.

[S. Sonstiges](#s-miscellaneous)
----------

### [1. Anwendbares Recht](#1-governing-law) ###

Sofern das geltende Recht nichts anderes vorsieht, unterliegen diese Vereinbarung zwischen Ihnen und GitHub und jeder Zugriff auf oder jede Nutzung der Website oder des Dienstes ohne Rücksicht auf die Bundesgesetze der Vereinigten Staaten von Amerika und die Gesetze des Staates Kalifornien zu Kollisionsnormen. Sie und GitHub stimmen zu, sich der ausschließlichen Zuständigkeit und dem ausschließlichen Gerichtsstand der Gerichte in der Stadt und im Landkreis San Francisco, Kalifornien, zu unterwerfen. Jedoch können jegliche Unterlassungsansprüche in Bezug auf einen Verstoß gegen Abschnitt D.9 an jedem Gerichtsstand geltend gemacht werden.

### [2. Nichtübertragbarkeit](#2-non-assignability) ###

GitHub kann diese Nutzungsbedingungen und/oder die [GitHub Datenschutzerklärung](https://github.com/site/privacy) ganz oder teilweise an jede natürliche oder juristische Person jederzeit mit oder ohne Ihre Zustimmung, einschließlich der Lizenzgewährung in Abschnitt D.4 abtreten oder übertragen. Sie dürfen keine Rechte oder Pflichten aus den Nutzungsbedingungen oder der Datenschutzerklärung ohne unsere vorherige schriftliche Zustimmung abtreten oder delegieren, und jede unbefugte Abtretung und Delegierung durch Sie ist ungültig.

### [3. Abschnittsüberschriften und Zusammenfassungen](#3-section-headings-and-summaries) ###

In dieser Vereinbarung enthält jeder Abschnitt Titel und kurze Zusammenfassungen der folgenden Bedingungen. Diese Abschnittsüberschriften und Kurzzusammenfassungen sind nicht rechtsverbindlich.

### [4. Salvatorische Klausel, kein Verzicht und Fortbestand](#4-severability-no-waiver-and-survival) ###

Wenn ein Teil dieser Vereinbarung ungültig oder nicht durchsetzbar ist, wird dieser Teil der Vereinbarung so ausgelegt, dass er die ursprüngliche Absicht der Parteien widerspiegelt. Die übrigen Bestimmungen bleiben hiervon unberührt und gültig. Jegliches Versäumnis seitens GitHub, eine Bestimmung dieser Vereinbarung durchzusetzen, gilt nicht als Verzicht auf unser Recht, diese Bestimmung durchzusetzen. Unsere Rechte aus dieser Vereinbarung gelten auch nach Beendigung dieser Vereinbarung.

### [5. Änderungen; Vollständige Vereinbarung](#5-amendments-complete-agreement) ###

Diese Vereinbarung darf nur durch eine schriftliche Änderung geändert werden, die von einem autorisierten Vertreter von GitHub unterzeichnet wurde, oder durch die Veröffentlichung einer überarbeiteten Version durch GitHub gemäß [Abschnitt R. Änderungen an diesen Nutzungsbedingungen](#r-changes-to-these-terms). Diese Nutzungsbedingungen stellen zusammen mit der GitHub-Datenschutzerklärung die vollständige und ausschließliche Erklärung der Vereinbarung zwischen Ihnen und uns dar. Diese Vereinbarung ersetzt alle mündlichen oder schriftlichen Vorschläge oder vorherigen Vereinbarungen sowie alle anderen Mitteilungen zwischen Ihnen und GitHub in Bezug auf den Gegenstand dieser Bedingungen, einschließlich aller Vertraulichkeits- oder Geheimhaltungsvereinbarungen.

### [6. Fragen](#6-questions) ###

Fragen zu den Nutzungsbedingungen? Kontaktieren Sie uns über das [GitHub-Support-Portal](https://support.github.com/).
