GitHub-Nutzungsbedingungen für zusätzliche Produkte und Funktionen - GitHub Dokumente(function(){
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
4. GitHub-Nutzungsbedingungen für zusätzliche Produkte und Funktionen

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Nutzungsbedingungen für zusätzliche Produkte und Funktionen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-terms-for-additional-products-and-features)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-terms-for-additional-products-and-features.md)

In diesem Artikel
----------

* [Aktionen](#actions)

* [Erweiterte Sicherheit](#advanced-security)

* [Beratungsdatenbank](#advisory-database)

* [Codespaces](#codespaces)

* [Wettbewerbsbenchmarking](#competitive-benchmarking)

* [Verbinden](#connect)

* [GitHub Copilot](#github-copilot)

* [GitHub Enterprise Importer](#github-enterprise-importer)

* [npm](#npm)

* [Packages](#packages)

* [Pages](#pages)

* [Vorschauen](#previews)

* [Sponsors Programm](#sponsors-program)

* [SQL Server-Images](#sql-server-images)

Gültigkeitsdatum der Version: 27. August 2026

Wenn Sie GitHub verwenden, erhalten Sie möglicherweise Zugriff auf viele zusätzliche Produkte und Funktionen („Zusätzliche Produkte und Funktionen“). Da viele der zusätzlichen Produkte und Funktionen unterschiedliche Funktionen bieten, können zusätzlich zu Ihrer Vereinbarung mit uns (die „Vereinbarung) spezifische Bedingungen für dieses Produkt oder diese Funktion in Kombination mit Ihrer Hauptvereinbarung gelten – die GitHub-Nutzungsbedingungen, die GitHub-Kundenvereinbarung, die GitHub-Vertragsbedingungen für Unternehmen oder ein anderer älterer GitHub-Vertrag bzw. eine Microsoft-Volumenlizenzierung. Nachfolgend haben wir diese Produkte und Funktionen zusammen mit den entsprechenden zusätzlichen Bedingungen aufgelistet, die für Ihre Verwendung gelten.

Durch die Nutzung der zusätzlichen Produkte und Funktionen stimmen Sie auch den anwendbaren GitHub-Bedingungen für zusätzliche Produkte und Funktionen zu, die unten aufgeführt sind. Ein Verstoß gegen diese GitHub-Nutzungsbedingungen für zusätzliche Produkte und Funktionen stellt auch einen Verstoß gegen die Vereinbarung dar. Die verwendeten Begriffe, die hierin nicht definiert sind, haben dieselbe Bedeutung wie in der Vereinbarung.

**Für Unternehmensbenutzer**

* Benutzende von **GitHub Enterprise Cloud** haben möglicherweise Zugriff auf die folgenden zusätzlichen Produkte und Funktionen: Actions, Advanced Security (einschließlich Code Security und Secret Protection), Advisory Database, Codespaces, Dependabot, GitHub Enterprise Importer, Packages und Pages.

* Benutzende von **GitHub Enterprise Server** haben möglicherweise Zugriff auf die folgenden zusätzlichen Produkte und Funktionen: Actions, Advanced Security (einschließlich Code Security und Secret Protection), Advisory Database, Connect, Dependabot, GitHub Enterprise Importer, Packages, Pages und SQL Server-Images.

[Aktionen](#actions)
----------

Mit GitHub Actions können Sie benutzerdefinierte Lebenszyklus-Workflows für die Softwareentwicklung direkt in Ihrem GitHub-Repository erstellen. Actions wird nutzungsbasiert abgerechnet. Die [Action-Dokumentation](/de/actions) enthält Details, einschließlich Informationen zu Compute- und Speichermengen (abhängig von Ihrem Kontoplan) sowie dazu, wie Sie die Nutzung Ihrer Actions-Minuten überwachen und Grenzwerte für die Nutzung festlegen können.

Actions und alle Elemente des Actions-Produkts oder -Dienstes dürfen nicht unter Verstoß gegen die Vereinbarung, die [GitHub-Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) oder die Einschränkungen des GitHub Actions-Dienstes erfolgen, die in der [Actions-Dokumentation](/de/actions/concepts/billing-and-usage) dargelegt sind. Unabhängig davon, ob eine Aktion selbst gehostete Runner verwendet, sollten Aktionen außerdem nicht für Folgendes verwendet werden:

* Krypto-Mining;
* Unterbrechung, Erlangung oder Versuch der Erlangung unbefugten Zugriffs auf Dienste, Geräte, Daten, Konten oder Netzwerke (außer denen, die vom [GitHub Bug Bounty-Programm](https://bounty.github.com) autorisiert wurden);
* Die Bereitstellung einer eigenständigen oder integrierten Anwendung oder eines Dienstes, der das Actions-Produkt oder den Actions-Dienst oder Elemente des Actions-Produkts oder -Dienstes für kommerzielle Zwecke anbietet;
* Jede Aktivität, die unsere Server belastet, wenn diese Belastung in keinem Verhältnis zu den Vorteilen steht, die den Benutzern geboten werden (wenn z. B. Actions nicht als Content-Delivery-Network oder als Teil einer serverlosen Anwendung verwendet wird, aber eine Action mit geringen Vorteile könnte in Ordnung sein, wenn auch die Belastung gering ist); oder
* Bei Verwendung von GitHub-gehosteten Runnern jede andere Aktivität, die nichts mit der Produktion, dem Testen, der Bereitstellung oder der Veröffentlichung des Softwareprojekts zu tun hat, das mit dem Repository verbunden ist, in dem GitHub-Aktionen verwendet werden.

Um Verstöße gegen diese Einschränkungen und Missbrauch von GitHub-Aktionen zu verhindern, kann GitHub Ihre Nutzung von GitHub-Aktionen überwachen. Der Missbrauch von GitHub-Aktionen kann zur Beendigung von Jobs, zu Einschränkungen Ihrer Möglichkeiten zur Nutzung von GitHub-Aktionen, zur Deaktivierung von Repositories führen, die zur Ausführung von Aktionen auf eine Weise erstellt wurden, die gegen diese Bedingungen verstößt, oder in einigen Fällen zur Aussetzung oder Kündigung Ihres GitHub-Kontos.

*Verwendung zu Entwicklungs- und Testzwecken*

Sie dürfen auf GitHub Actions nur zugreifen und diese verwenden, um Ihre Anwendungen zu entwickeln und zu testen. Auf einen von Actions bereitgestellten virtuellen Computer darf immer nur ein lizenzierter Benutzer zugreifen.

*Autorisierter Entwickler*

Sie ernennen GitHub zu Ihrem autorisierten Entwickler in Bezug auf Apple-Software, die in Actions enthalten ist. GitHub ist für die Einhaltung der Bestimmungen für solche in Actions enthaltene Software verantwortlich und wird alle vertraulichen Informationen von Apple, auf die im Rahmen von Actions zugegriffen wird, vertraulich behandeln.

*Zugriff auf Drittanbieter-Repositorydienst*

Wenn Sie GitHub Zugriff auf Ihre Repository-Dienstkonten von Drittanbietern gewähren, autorisieren Sie GitHub, die Konten, einschließlich der Inhalte Ihrer öffentlichen und privaten Repositorys, zum Zweck der Bereitstellung von GitHub-Aktionen zu scannen.

*Selbst gehostete Runner auf GitHub Actions*

Wenn Sie selbst gehostete Runner verwenden, haben Sie die Möglichkeit, automatische Updates zu deaktivieren, aber GitHub behält sich das Recht vor, Ihre Auswahl für kritische Sicherheitsupdates außer Kraft zu setzen.

[Erweiterte Sicherheit](#advanced-security)
----------

GitHub stellt Kunden mit Advanced Security-Lizenzen zusätzliche Sicherheitsfeatures zur Verfügung. Ab dem 1. April 2025 stehen Features, die zuvor nur mit einer einzigen GitHub Advanced Security-Lizenz verfügbar waren, alternativ unter zwei separaten Lizenzen zur Verfügung: GitHub Code Security (Code-Scan- und Abhängigkeitsscanfeatures) und GitHub Secret Protection (Features für die Geheimnisüberprüfung). Die [Dokumentation über erweiterte Sicherheit](/de/get-started/learning-about-github/about-github-advanced-security) liefert weitere Einzelheiten.

Advanced Security-Funktionen werden für die Lizenz „Individueller Software-Entwickler“ angeboten. Ein „individueller Software-Entwickler“ ist eine lizenzierte Person, die GitHub Team, GitHub Enterprise, GitHub Enterprise Cloud oder GitHub Enterprise Server nutzt und die in den letzten 90 Tagen einen Commit an ein beliebiges Repository mit aktivierter GitHub Advanced Security-Funktionalität vorgenommen hat. Sie müssen für jede individuelle Person, die Software entwickelt, eine geeignete GitHub Advanced Security-Benutzerlizenz erwerben. Sie dürfen GitHub Advanced Security-Funktionen nur bei Codebasen verwenden, die von Ihnen oder für Sie entwickelt wurden. Für GitHub Team- und GitHub Enterprise Cloud-Benutzende ist bei einigen Advanced Security-Funktionen möglicherweise auch die Verwendung von GitHub Actions erforderlich.

Wenn Sie automatische Gültigkeitsprüfungen für Partnermuster aktiviert haben, werden bei der Geheimnisüberprüfung mit GitHub Advanced Security oder GitHub Secret Protection verfügbar gemachte Drittanbietertoken u. U. für den relevanten Partner freigegeben, um Ihnen weitere Informationen zur Gültigkeit des Tokens bereitzustellen. Nicht alle Partner sind in den USA ansässig. In der [Dokumentation zu Mustern für die Identifizierung von Geheimnissen](/de/enterprise-cloud@latest/code-security/reference/secret-security/supported-secret-scanning-patterns) finden Sie weitere Details dazu, welche Partner die Gültigkeitsprüfung unterstützen.

[Beratungsdatenbank](#advisory-database)
----------

Die GitHub Advisory Database ermöglicht Ihnen das Durchsuchen oder Suchen nach Schwachstellen, die Open-Source-Projekte auf GitHub betreffen.

*Lizenzgewährung an uns*

Wir müssen befugt sein, Ihre Beiträge zu GitHub Advisory Database an gemeinfreie Datensätzen (etwa [National Vulnerability Database](https://nvd.nist.gov/)) zu übermitteln und GitHub Advisory Database unter offenen Bedingungen zur Nutzung durch Sicherheitsexperten, die Open-Source-Community, die Branche und die Öffentlichkeit zu lizenzieren. Sie erklären sich damit einverstanden, Ihre Beiträge in GitHub Advisory Database unter der [Creative Commons Zero-Lizenz](https://creativecommons.org/publicdomain/zero/1.0/) zu veröffentlichen.

*Lizenz für die GitHub Advisory Database*

Die GitHub Advisory Database ist unter der [Creative Commons Attribution 4.0-Lizenz](https://creativecommons.org/licenses/by/4.0/) lizenziert. Die Zuordnungsbedingung kann durch Verlinkung auf die GitHub Advisory Database unter <https://github.com/advisories> erfüllt werden, oder durch Verlinkung auf einzelne verwendete Datensätze der GitHub Advisory Database, denen das Präfix von <https://github.com/advisories> angehängt wird.

[Codespaces](#codespaces)
----------

*Hinweis: Der Dienst github.dev, der per Klick auf „.“ für ein Repository oder per direkter Navigation zu github.dev verfügbar ist, unterliegt den Beta-Nutzungsbedingungen von GitHub.*

Mit GitHub Codespaces können Sie Code direkt in Ihrem Browser entwickeln, indem Sie den Code in Ihrem GitHub-Repository verwenden. Codespaces und alle Elemente des Codespaces-Dienstes dürfen nicht unter Verstoß gegen die Vereinbarung oder die Richtlinien zur akzeptablen Nutzung verwendet werden. Darüber hinaus sollten Codespaces nicht verwendet werden für:

* Krypto-Mining;
* Die Nutzung unserer Server für Unterbrechungen oder um sich unbefugten Zugriff auf Dienste, Geräte, Daten, Konten oder Netzwerke zu verschaffen oder dies zu versuchen (mit Ausnahme derjenigen, die vom GitHub Bug Bounty-Programm autorisiert sind);
* Die Bereitstellung einer eigenständigen oder integrierten Anwendung oder Dienstleistung, die Codespaces oder Elemente von Codespaces für kommerzielle Zwecke anbietet;
* Aktivitäten, die unsere Server belasten, wenn diese Belastung in keinem Verhältnis zu den Vorteilen steht, die den Benutzern geboten werden (z. B. werden Codespaces nicht als Netzwerk zur Bereitstellung von Inhalten, als Teil einer serverlosen Anwendung oder zum Hosten jeglicher Art von Produktionsanwendungen verwendet); oder
* Jede andere Aktivität, die nichts mit der Entwicklung oder dem Testen des Softwareprojekts im Zusammenhang mit dem Repository zu tun hat, in dem GitHub Codespaces initiiert wird.

Um Verstöße gegen diese Einschränkungen und den Missbrauch von GitHub-Codespaces zu verhindern, kann GitHub Ihre Nutzung von GitHub-Codespaces überwachen. Der Missbrauch von GitHub-Codespaces kann zur Beendigung Ihres Zugriffs auf Codespaces, zu Einschränkungen Ihrer Möglichkeiten zur Nutzung von GitHub-Codespaces oder zur Deaktivierung von Repositories führen, die erstellt wurden, um Codespaces auf eine Weise auszuführen, die gegen diese Bedingungen verstößt.

Mit Codespaces können Sie Erweiterungen aus dem Microsoft Visual Studio Marketplace („Marketplace Extensions“) zur Verwendung in Ihrer Entwicklungsumgebung laden, um beispielsweise die Programmiersprachen zu verarbeiten, in denen Ihr Code geschrieben ist. Marketplace Extensions werden unter ihren eigenen separaten Nutzungsbedingungen lizenziert, wie im Visual Studio Marketplace angegeben, und unterliegen den Nutzungsbedingungen auf <https://aka.ms/vsmarketplace-ToU>. GitHub übernimmt keinerlei Gewährleistung in Bezug auf Marketplace Extensions und haftet nicht für Handlungen von Drittautoren von Marketplace Extensions, denen Zugriff auf Ihre Inhalte gewährt wird. Codespaces ermöglicht es Ihnen auch, Software über devcontainer-Funktionen in Ihre Umgebung zu laden. Diese Software wird unter den ihr beigefügten gesonderten Nutzungsbedingungen bereitgestellt. Ihre Nutzung von Anwendungen Dritter erfolgt auf Ihr alleiniges Risiko.

Die allgemein verfügbare Version von Codespaces ist derzeit nicht für Kunden der US-Regierung verfügbar. Kunden der US-Regierung können die Beta-Vorschau von Codespaces weiterhin unter separaten Bedingungen nutzen. Siehe [Bedingungen für die Beta-Vorschau](/de/site-policy/github-terms/github-terms-of-service#k-beta-previews).

[Wettbewerbsbenchmarking](#competitive-benchmarking)
----------

Wenn Sie ein Produkt oder einen Dienst anbieten, das bzw. der im Wettbewerb zu einem GitHub-Produkt oder -Dienst steht, stimmen Sie mit Ihrer Verwendung dieses GitHub-Produkts oder -Dienstes zu, auf jegliche Einschränkungen in Bezug auf GitHub bei der Verwendung im Wettbewerb und bei Benchmarktests in den Bestimmungen, die für das bzw. den konkurrierende(n) Produkt oder Dienst gelten, zu verzichten. Wenn Sie nicht beabsichtigen, auf solche Einschränkungen in Ihren Nutzungsbedingungen zu verzichten, dürfen Sie dieses GitHub-Produkt bzw. diesen GitHub-Dienst nicht verwenden.

[Verbinden](#connect)
----------

Mit GitHub Connect können Sie bestimmte Features und Daten zwischen Ihrer GitHub Enterprise Server-Bereitstellung und Ihrer GitHub Enterprise Cloud-Organisation oder Ihrem Unternehmenskonto auf GitHub.com teilen. Zum Aktivieren von GitHub Connect müssen Sie über mindestens ein (1) Konto auf GitHub Enterprise Cloud oder GitHub.com und eine (1) lizenzierte Bereitstellung von GitHub Enterprise Server verfügen. Ihre Nutzung von GitHub Enterprise Cloud oder GitHub.com über Connect unterliegt den Bedingungen, unter denen Sie GitHub Enterprise Cloud oder GitHub.com lizenzieren. Die Nutzung personenbezogener Daten unterliegt der [GitHub Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement).

[GitHub Copilot](#github-copilot)
----------

Für Inhaber von GitHub Copilot Business- und Copilot Enterprise-Lizenzen, die diese direkt bei GitHub erwerben, unterliegt die Nutzung von GitHub Copilot den [Bedingungen für generative KI-Services von GitHub](https://github.com/customer-terms/github-generative-ai-services-terms).

Beim Erwerb über Microsoft unterliegt Ihre Nutzung von GitHub Copilot den [Produktbedingungen von Microsoft](https://www.microsoft.com/licensing/terms).

Für alle anderen GitHub Copilot-Benutzer unterliegt die Nutzung von GitHub Copilot [Abschnitt J (KI-Funktionen) der GitHub-Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service#j-ai-features-training-and-your-data).

[GitHub Enterprise Importer](#github-enterprise-importer)
----------

Importer ist ein Framework zum Exportieren von Daten aus anderen Quellen, die in die GitHub-Plattform importiert werden sollen. Importer wird „wie besehen” zur Verfügung gestellt.

[npm](#npm)
----------

npm ist ein Hosting-Service für Softwarepakete, mit dem Sie Ihre Softwarepakete privat oder öffentlich hosten und Pakete als Abhängigkeiten in Ihren Projekten verwenden können. npm ist die Registrierungsstelle für das JavaScript-Ökosystem. Die öffentliche npm-Registrierung kann kostenlos verwendet werden, Kunden werden jedoch in Rechnung gestellt, wenn sie private Pakete veröffentlichen oder private Pakete mithilfe von Teams verwalten möchten. Die [npm-Dokumentation](https://docs.npmjs.com/) enthält Details zur Beschränkung von Kontotypen und zur Verwaltung von [privaten Paketen](https://docs.npmjs.com/about-private-packages) und [Organisationen](https://docs.npmjs.com/organizations). Die akzeptable Nutzung der npm-Registrierung ist in den [Open-Source-Bedingungen](https://www.npmjs.com/policies/open-source-terms) beschrieben. Sowohl für npm [solo](https://www.npmjs.com/policies/solo-plan) als auch für [org](https://www.npmjs.com/policies/orgs-plan) gibt es zusätzliche Bedingungen. Die [npm-Nutzungsbedingungen](https://www.npmjs.com/policies/terms) gelten für Ihre Nutzung von npm.

[Packages](#packages)
----------

GitHub Packages ist ein Hosting-Service für Softwarepakete, mit dem Sie Ihre Softwarepakete privat oder öffentlich hosten und Pakete als Abhängigkeiten in Ihren Projekten verwenden können. GitHub Packages werden auf Nutzungsbasis abgerechnet. Die [Packages-Dokumentation](/de/packages/learn-github-packages/introduction-to-github-packages) enthält Details, einschließlich Informationen zu Bandbreite und Speichermengen (abhängig von Ihrem Kontoplan) sowie dazu, wie Sie die Nutzung Ihrer Pakete überwachen und Grenzwerte für die Nutzung festlegen können. Die Bandbreitennutzung von Packages wird durch die [GitHub-Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) beschränkt.

[Pages](#pages)
----------

Jedes Konto bietet Zugriff auf den [statischen Hosting-Dienst GitHub Pages](/de/pages/getting-started-with-github-pages/what-is-github-pages). GitHub Pages soll statische Webseiten hosten, dient aber in erster Linie als Schaufenster für persönliche und organisatorische Projekte.

GitHub Pages ist nicht dafür bestimmt bzw. darf nicht als kostenloser Webhosting-Service verwendet werden, um Ihr Online-Geschäft, Ihre E-Commerce-Website oder eine andere Website zu betreiben, die hauptsächlich darauf abzielt, entweder kommerzielle Transaktionen zu erleichtern oder kommerzielle Software als Service (SaaS) bereitzustellen ). Einige Monetarisierungsbemühungen sind in Pages erlaubt, wie z. B. Spendenschaltflächen und Crowdfunding-Links.

*Bandbreite und Nutzungsgrenzen*

GitHub Pages unterliegen einigen spezifischen Bandbreiten- und Nutzungsbeschränkungen und sind möglicherweise nicht für einige Anwendungen mit hoher Bandbreite geeignet. Weitere Informationen zu Grenzwerten in GitHub Pages finden Sie [hier](/de/pages/getting-started-with-github-pages/github-pages-limits).

*Verbotene Nutzungsarten*

GitHub Pages darf nicht unter Verstoß gegen die Vereinbarung, die [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) von GitHub oder die in der [Pages-Dokumentation](/de/pages/getting-started-with-github-pages/github-pages-limits#usage-limits) dargelegten Einschränkungen des GitHub Pages-Dienstes verwendet werden.

Wenn Sie Fragen dazu haben, ob Ihre Nutzung oder beabsichtigte Nutzung in diese Kategorien fällt, kontaktieren Sie uns über das [GitHub-Support-Portal](https://support.github.com/). GitHub behält sich jederzeit das Recht vor, jede GitHub-Subdomain ohne Haftung zurückzufordern.

*Lernübungen*

Die Verwendung von GitHub-Seiten zum Erstellen einer Kopie einer vorhandenen Website als Lernübung ist nicht untersagt. Allerdings müssen Sie den Code selbst schreiben, die Website darf keine Benutzerdaten sammeln, und die Website muss einen deutlichen Haftungsausschluss enthalten, dass das Projekt nicht mit dem Original verknüpft ist und nur für Lernzwecke erstellt wurde.

[Vorschauen](#previews)
----------

Vorschauen bezeichnet Software, Online-Dienste und zusätzliche Produkte und Funktionen, die für Vorschau-, Evaluierungs-, Demonstrations- oder Testzwecke bereitgestellt werden, oder Vorabversionen davon, wie z. B. Alpha, Beta oder Early Access. Wenn Ihre Vereinbarung keine Bedingungen enthält, die sich auf Vorschauen beziehen, gelten die folgenden Bedingungen. GitHub gewährt ein eingeschränktes Recht zur Nutzung einer Nicht-Produktionsinstanz der Vorschau. Die Vorschauversionen werden „wie besehen“, „mit allen Fehlern“ und „wie verfügbar“ bereitgestellt. GitHub behält sich vor, Vorschauversionen jederzeit ohne vorherige Ankündigung zu ändern oder einzustellen. Alle Informationen, die wir Ihnen über eine private Vorschau geben, gelten als vertrauliche Informationen von GitHub. Wenn Sie Kommentare oder Vorschläge zu einer Vorschau abgeben, können wir dieses Feedback für jeden Zweck ohne jegliche Verpflichtung verwenden. Die maximale Haftung von GitHub ist auf direkte Schäden bis zu 500 USD beschränkt. GitHub ist nicht verpflichtet, Sie für Ansprüche Dritter, die sich aus Ihrer Nutzung von Vorschauen ergeben, zu verteidigen, zu entschädigen oder schadlos zu halten.

[Sponsors Programm](#sponsors-program)
----------

GitHub-Sponsoren ermöglichen es der Entwickler-Community, direkt auf GitHub die Personen und Organisationen finanziell zu unterstützen, die die Open-Source-Projekte entwerfen, erstellen und warten, auf die sie angewiesen sind. Um Sponsored Developer zu werden, müssen Sie den [zusätzlichen Bedingungen für das GitHub-Sponsorenprogramm](/de/site-policy/github-terms/github-sponsors-additional-terms) zustimmen.

[SQL Server-Images](#sql-server-images)
----------

Sie können Microsoft SQL Server Standard Edition-Container-Image für Linux-Dateien („SQL Server-Images“) herunterladen. Sie müssen die SQL Server-Images deinstallieren, wenn Ihre Berechtigung zur Nutzung der Software endet. Die Microsoft Corporation kann SQL Server-Images jederzeit deaktivieren.
