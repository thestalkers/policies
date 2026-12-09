GitHub Marketplace-Nutzungsbedingungen - GitHub Dokumente(function(){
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
4. GitHub Marketplace-Nutzungsbedingungen

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub Marketplace-Nutzungsbedingungen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-marketplace-terms-of-service)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-marketplace-terms-of-service.md)

In diesem Artikel
----------

* [A. Nutzungsbedingungen von GitHub.com](#a-githubcoms-terms-of-service)

* [B. Nutzungsvoraussetzungen](#b-use-requirements)

* [C. Entwicklerprodukte und Produktanbieter](#c-developer-products-and-product-providers)

* [D. Zahlung, Abrechnungszeitplan und Stornierung](#d-payment-billing-schedule-and-cancellation)

* [E. Ihre Daten und die Datenschutzrichtlinie von GitHub](#e-your-data-and-githubs-privacy-policy)

* [F. Rechte an Entwicklerprodukten](#f-rights-to-developer-products)

* [G. Updates für Entwicklerprodukte](#g-updates-to-developer-products)

* [H. Blockierung von Entwicklerprodukten](#h-developer-product-blocking)

* [I. Haftungsausschluss; Haftungsbeschränkung; Freistellung und Entschädigung](#i-disclaimer-limitation-of-liability-release-and-indemnification)

* [J. Verschiedenes](#j-miscellanea)

Willkommen auf dem GitHub Marketplace ("Marktplatz")! Wir freuen uns, dass Sie hier sind. Bitte lesen Sie diese Nutzungsbedingungen („Marketplace-Bedingungen“) sorgfältig durch, bevor Sie auf GitHub Marketplace zugreifen oder ihn verwenden. GitHub Marketplace ist eine Plattform, auf der Sie Entwickler-Apps oder -Aktionen (kostenlos oder kostenpflichtig) auswählen können, die mit Ihrem GitHub.com-Konto verwendet werden können („Entwicklerprodukte“). Obwohl sie von GitHub, Inc. („GitHub“, „wir“, „uns“) angeboten werden, können Entwicklerprodukte entweder von GitHub oder von Drittanbietern von Software entwickelt und gewartet werden. Ihre Auswahl oder Nutzung von Entwicklerprodukten unterliegt diesen Marketplace-Bedingungen und allen anwendbaren Gebühren und erfordert möglicherweise, dass Sie zusätzlichen Bedingungen zustimmen, die vom Drittlizenzgeber dieses Entwicklerprodukts (der „Produktanbieter“) bereitgestellt werden. Ihre Verwendung von GitHub-Modellen unterliegt den [GitHub-Bedingungen für zusätzliche Produkte und Features](/de/site-policy/github-terms/github-terms-for-additional-products-and-features).

Durch die Nutzung von Marketplace stimmen Sie zu, an diese Marketplace-Bedingungen gebunden zu sein.

Gültigkeitsdatum: 27. April 2026

[A. Nutzungsbedingungen von GitHub.com](#a-githubcoms-terms-of-service)
----------

Marketplace wird von GitHub bereitgestellt und unterliegt diesen Marketplace-Bedingungen in Kombination mit Ihrer Hauptvereinbarung mit uns – die [GitHub-Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service), die GitHub-Kundenvereinbarung, die [GitHub-Nutzungsbedingungen für Unternehmen](/de/site-policy/github-terms/github-corporate-terms-of-service) oder ein anderer älterer GitHub-Vertrag bzw. ein Microsoft-Volumenlizenzvertrag. Wenn Sie die Entwicklerprodukte so konfigurieren, dass sie mit einem oder mehreren Konten auf der GitHub.com-Website funktionieren, unterliegt Ihre Nutzung der Entwicklerprodukte auch Ihren geltenden GitHub-Bedingungen. Alle großgeschriebenen Begriffe, die in diesem Dokument nicht definiert sind, werden in Ihren geltenden GitHub-Bedingungen definiert.

Sie dürfen ein Entwicklerprodukt nicht verwenden, um gegen Ihre geltenden GitHub-Bedingungen zu verstoßen. Viele dieser Entwicklerprodukte werden ausschließlich zum Ausführen automatisierter Aufgaben verwendet. Darüber hinaus können mehrere Benutzer die Aktionen eines Entwicklerprodukts steuern. Wenn Sie jedoch ein Entwicklerprodukt für Ihr Konto kaufen und/oder einrichten oder Inhaber eines Kontos mit einem integrierten Entwicklerprodukt sind, dann sind Sie für die Aktionen des Entwicklerprodukts verantwortlich, die auf oder über Ihr Konto ausgeführt werden.

[B. Nutzungsvoraussetzungen](#b-use-requirements)
----------

Um Marketplace nutzen zu können, müssen Sie mindestens 13 Jahre alt sein (wenn Sie in den Vereinigten Staaten leben; wenn Sie in einem anderen Land leben, müssen Sie die Gesetze zum Mindestalter Ihres Landes einhalten), ein gültiges GitHub-Konto haben und Ihren geltenden GitHub-Bedingungen und diesen Marketplace-Bedingungen zugestimmt haben.

Wenn Sie diesen Marketplace-Bedingungen im Namen eines Unternehmens, einer Organisation oder einer anderen juristischen Person zustimmen, erklären Sie, dass Sie befugt sind, diese juristische Person, ihre verbundenen Unternehmen und alle Benutzer, die in ihrem Namen auf den Marketplace zugreifen, an diese Marketplace-Bedingungen zu binden. Wenn Sie keine Befugnis haben, dürfen Sie diese Marketplace-Bedingungen nicht akzeptieren und dürfen die Marketplace-Dienste nicht nutzen.

[C. Entwicklerprodukte und Produktanbieter](#c-developer-products-and-product-providers)
----------

Wenn Sie ein Entwicklerprodukt installieren und/oder kaufen, kaufen Sie die Entwicklerprodukte von GitHub und müssen die entsprechenden Zahlungen direkt an GitHub leisten. Sie erhalten jedoch Zugriff auf und die Rechte zur Nutzung dieses Entwicklerprodukts von einem Produktanbieter, nicht von GitHub (es sei denn, es handelt sich um ein GitHub-eigenes Entwicklerprodukt). Der Produktanbieter ist allein verantwortlich für das von ihm bereitgestellte Entwicklerprodukt, den darin enthaltenen Inhalt und alle Ansprüche, die Sie oder eine andere Partei in Bezug auf dieses Entwicklerprodukt oder Ihre Nutzung dieses Entwicklerprodukts haben könnten.

Wir sind keine Partei der Vereinbarung zwischen Ihnen und dem Produktanbieter in Bezug auf dieses Entwicklerprodukt. Wir sind nicht verantwortlich für dieses Entwicklerprodukt, den darin enthaltenen Inhalt oder Ansprüche, die Sie oder eine andere Partei in Bezug auf dieses Entwicklerprodukt oder Ihre Nutzung dieses Entwicklerprodukts haben könnten. Wir sind jedoch ein Drittbegünstigter der Vereinbarung zwischen Ihnen und dem Produktanbieter für jedes Entwicklerprodukt, und wir haben das Recht (und es wird davon ausgegangen, dass wir das Recht akzeptiert haben), diese Vereinbarung als Drittbegünstigter gegen Sie durchzusetzen.

[D. Zahlung, Abrechnungszeitplan und Stornierung](#d-payment-billing-schedule-and-cancellation)
----------

Alle Zahlungen für Entwicklerprodukte erfolgen über GitHub. Die Bedingungen Ihrer Zahlung und Gebühren werden von [Abschnitt L. Zahlung](/de/site-policy/github-terms/github-terms-of-service#l-payment) oder dem entsprechenden Abschnitt Ihrer geltenden GitHub Bedingungen geregelt. Durch die Nutzung des Marktplatzes erklären Sie sich damit einverstanden, GitHub alle Gebühren zu zahlen, die im Zusammenhang mit Ihrem Kauf des Entwicklerprodukts anfallen. Jeder Kauf ist ein elektronischer Vertrag zwischen Ihnen und GitHub und Ihnen und dem Produktanbieter. Sie sind dafür verantwortlich, uns ein gültiges Zahlungsmittel für den Kauf von Entwicklerprodukten zur Verfügung zu stellen. Wenn Sie nur kostenlose Entwicklerprodukte kaufen, müssen Sie keine Zahlungsinformationen angeben.

**Abrechnungsplan; Keine Rückerstattung.** Ihr Zahlungsplan wird durch den Zahlungsplan bestimmt, den Sie bei der Erstellung Ihres GitHub-Kontos gewählt haben (z. B. kostenlos, monatlich, jährlich). Bei monatlichen oder jährlichen Zahlungsplänen werden Marketplace-Käufe monatlich bzw. jährlich im Voraus in Rechnung gestellt und sind nicht erstattungsfähig. Es gibt keine Rückerstattungen oder Gutschriften für angebrochene Servicemonate, Downgrade-Rückerstattungen oder Rückerstattungen für ungenutzte Monate; Der Dienst bleibt jedoch für die Dauer des bezahlten Abrechnungszeitraums aktiv. Wenn Sie die Entwicklerproduktdienste kündigen möchten, können Sie dies tun, indem Sie Ihre Einstellungen in der globalen Navigationsleiste oben auf dem Bildschirm aufrufen.

Wenn Sie Fragen, Bedenken oder Streitigkeiten bezüglich Ihrer Abrechnung haben, kontaktieren Sie uns bitte über das [GitHub Support-Portal](https://support.github.com/).

[E. Ihre Daten und die Datenschutzrichtlinie von GitHub](#e-your-data-and-githubs-privacy-policy)
----------

**Datenschutz:** Wenn Sie ein Entwicklerprodukt auswählen oder verwenden, kann GitHub bestimmte personenbezogene Informationen (wie in der [GitHub-Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) definiert) unabhängig von Ihren Datenschutzeinstellungen mit dem Produktanbieter teilen (falls solche personenbezogenen Informationen von Ihnen erhalten wurden), um Ihnen das Entwicklerprodukt bereitzustellen. Abhängig von den Anforderungen des von Ihnen gewählten Entwicklerprodukts kann GitHub nur Ihren Kontonamen, Ihre ID und Ihre primäre E-Mail-Adresse oder nur den Zugriff auf die Inhalte in Ihren Repositories weitergeben, einschließlich der Möglichkeit, Ihre privaten Daten zu lesen und zu ändern. Sie können den Umfang der vom Entwicklerprodukt angeforderten Berechtigungen anzeigen und diese akzeptieren oder ablehnen, wenn Sie ihm die Autorisierung über OAuth erteilen.

Wenn Sie die Nutzung des Entwicklerprodukts einstellen und den Zugriff über Ihre Kontoeinstellungen widerrufen, kann der Produktanbieter nicht mehr auf Ihr Konto zugreifen. Der Produktanbieter ist dafür verantwortlich, Ihre personenbezogenen Daten innerhalb seines definierten Fensters aus seinen Systemen zu löschen. Bitte wenden Sie sich an den Produktanbieter, um sicherzustellen, dass Ihr Konto ordnungsgemäß gekündigt wurde.

**Gewährleistungsausschluss zu Sicherheit und Datenschutz.** Wenn Sie ein Entwicklerprodukt auswählen oder verwenden, liegt die Sicherheit des Entwicklerprodukts und die Verwahrung Ihrer Daten, einschließlich Ihrer personenbezogenen Daten (falls vorhanden), in der Verantwortung des Produktanbieters. Sie sind dafür verantwortlich, die Sicherheits- und Datenschutzüberlegungen bei der Auswahl oder Verwendung des Entwicklerprodukts für Ihre eigenen Sicherheits- und Datenschutzrisiken und Compliance-Überlegungen zu verstehen.

[F. Rechte an Entwicklerprodukten](#f-rights-to-developer-products)
----------

Die Ihnen gewährten Rechte zur Nutzung eines Entwicklerprodukts sind für Sie persönlich und nicht auf Dritte, wie z. B. Ihre Endbenutzer, übertragbar. Jegliche Rechte zur Bereitstellung oder zum Weiterverkauf von Entwicklerprodukten an Dritte müssen direkt vom Produktanbieter gewährt werden.

[G. Updates für Entwicklerprodukte](#g-updates-to-developer-products)
----------

Von Zeit zu Zeit kann GitHub.com bei Remote-Servern (die von GitHub oder von Drittanbietern gehostet werden) nach verfügbaren Updates für Entwicklerprodukte suchen, einschließlich, aber nicht beschränkt auf Fehlerbehebungen oder erweiterte Funktionen. Sie stimmen zu, dass solche Updates ohne weitere Benachrichtigung an Sie automatisch angefordert, heruntergeladen und installiert werden.

[H. Blockierung von Entwicklerprodukten](#h-developer-product-blocking)
----------

GitHub kann aus rechtlichen oder politischen Gründen ein Entwicklerprodukt von unseren Servern blockieren oder seine Funktionalität deaktivieren. Für den Fall, dass wir ein Entwicklerprodukt blockieren oder deaktivieren müssen, arbeiten wir mit dem Produktanbieter zusammen, um betroffene Benutzer zu benachrichtigen.

[I. Haftungsausschluss; Haftungsbeschränkung; Freistellung und Entschädigung](#i-disclaimer-limitation-of-liability-release-and-indemnification)
----------

**Gewährleistungsausschluss**. Ihre Nutzung von Marketplace und aller über Marketplace erworbenen Entwicklerprodukte erfolgt auf Ihr alleiniges Risiko. Anders als ausdrücklich angegeben, stellt GitHub Marketplace- und Entwicklerprodukte „WIE BESEHEN“ und „WIE VERFÜGBAR“ bereit. GitHub gibt keine Garantien oder Zusicherungen in Bezug auf Marketplace- und Entwicklerprodukte ab, einschließlich, aber nicht beschränkt auf die spezifischen Funktionen, die über Marketplace- und Entwicklerprodukte verfügbar sind, ihre Zuverlässigkeit, Verfügbarkeit oder Fähigkeit, Ihre Anforderungen zu erfüllen.

Wir behalten uns das Recht vor, Marketplace (oder einen Teil davon) jederzeit und von Zeit zu Zeit mit oder ohne Vorankündigung vorübergehend oder dauerhaft zu ändern oder einzustellen.

**Haftungsbeschränkung.** Sie verstehen und stimmen zu, dass GitHub weder Ihnen noch Dritten gegenüber für entgangenen Gewinn, Nutzung, Geschäftswerte oder Daten oder für zufällige, indirekte, spezielle, Folge- oder exemplarische Schäden haftbar ist, die sich aus Folgendem ergeben: (i) Ihrer Nutzung oder der Unfähigkeit, Marketplace oder Entwicklerprodukte zu nutzen; (ii) jeglicher Modifizierung, Preisänderung, Aussetzung oder Einstellung von Marketplace oder Entwicklerprodukten; (iii) Marketplace im Allgemeinen oder der Software oder Systeme, die Marketplace verfügbar machen; (iv) unbefugtem Zugriff auf oder Änderungen Ihrer Übertragungen oder Daten; (v) Aussagen oder Verhalten von Dritten, Produktanbietern oder Entwicklerprodukten auf Marketplace; (vi) allen anderen Benutzerinteraktionen, die Sie durch Ihre Nutzung von Marketplace eingeben oder erhalten; oder (vii) jeder anderen Angelegenheit im Zusammenhang mit Marketplace.

**Haftungsfreistellung und Schadenersatz.** Wenn Sie eine Streitigkeit mit einem oder mehreren Produktanbietern haben, erklären Sie sich damit einverstanden, GitHub von allen Ansprüchen, Forderungen und Schäden (tatsächliche und Folgeschäden) jeder Art und Natur, bekannt und unbekannt, freizustellen, die sich aus einer solchen Streitigkeit oder in irgendeiner Weise damit ergeben.

Sie erklären sich damit einverstanden, uns von allen Ansprüchen, Verbindlichkeiten und Ausgaben, einschließlich Anwaltskosten, die sich aus Ihrer Nutzung von Marketplace ergeben, schad- und klaglos zu halten, zu verteidigen und schadlos zu halten, einschließlich, aber nicht beschränkt auf Ihre Verletzung dieser Marketplace-Bedingungen, vorausgesetzt, dass GitHub (1) Sie unverzüglich schriftlich über die Forderung, Klage oder das Verfahren informiert; (2) Ihnen die alleinige Kontrolle über die Verteidigung und Beilegung der Forderung, Klage oder des Verfahrens gibt (mit der Maßgabe, dass Sie Forderungen, Klagen oder Verfahren nicht beilegen dürfen, es sei denn, die Beilegung entbindet GitHub bedingungslos von jeglicher Haftung); und (3) Ihnen auf Ihre Kosten jede angemessene Unterstützung bietet.

[J. Verschiedenes](#j-miscellanea)
----------

1. **Anwendbares Recht.** Sie stimmen zu, dass diese Marketplace-Bedingungen und Ihre Nutzung der Entwicklerprodukte dem kalifornischen Recht unterliegen und alle Streitigkeiten im Zusammenhang mit den Entwicklerprodukten vor ein zuständiges Gericht in oder in der Nähe von San Francisco, Kalifornien, gebracht werden müssen.

2. **Nichtübertragbarkeit.** GitHub kann diese Marketplace-Bedingungen und/oder die [Datenschutzerklärung von GitHub](/de/site-policy/privacy-policies/github-general-privacy-statement) ganz oder teilweise an jede natürliche oder juristische Person jederzeit mit oder ohne Ihre Zustimmung abgeben oder übertragen. Sie dürfen ohne unsere vorherige schriftliche Zustimmung keine Rechte oder Pflichten aus den Marketplace-Bedingungen oder der Datenschutzerklärung abtreten oder delegieren, und jede unbefugte Abtretung und Delegierung durch Sie ist nichtig.

3. **Salvatorische Klausel, kein Verzicht und Fortbestand.** Wenn ein Teil dieser Marketplace-Bedingungen ungültig oder nicht durchsetzbar ist, wird dieser Teil der Marketplace-Bedingungen so ausgelegt, dass er die ursprüngliche Absicht der Parteien widerspiegelt. Die übrigen Bestimmungen bleiben hiervon unberührt und gültig. Falls GitHub ein Recht oder eine Bestimmung aus diesen Marketplace-Bedingungen nicht ausübt bzw. nicht durchsetzt, stellt dies keinen Verzicht auf das betreffende Recht bzw. die betreffende Bestimmung dar. Unsere Rechte gemäß diesen Marketplace-Bedingungen gelten auch nach Beendigung dieser Marketplace-Bedingungen.

4. **Keine Änderungen; Vollständige Vereinbarung.** Diese Marketplace-Bedingungen dürfen nur durch eine schriftliche Änderung geändert werden, die von einem autorisierten Vertreter von GitHub unterzeichnet wurde, oder durch die Veröffentlichung einer überarbeiteten Version durch GitHub. Diese Marketplace-Bedingungen, zusammen mit der [Datenschutzerklärung von GitHub](/de/site-policy/privacy-policies/github-general-privacy-statement), stellen die vollständige und ausschließliche Erklärung der Vereinbarung zwischen Ihnen und uns dar. Diese Marketplace-Bedingungen ersetzen alle mündlichen oder schriftlichen Vorschläge oder vorherigen Vereinbarungen sowie alle anderen Mitteilungen zwischen Ihnen und GitHub in Bezug auf den Gegenstand dieser Bedingungen.

5. **Abschnittsüberschriften.** In diesen Marketplace-Bedingungen enthält jeder Abschnitt Titel der folgenden Bedingungen. Diese Abschnittsüberschriften sind nicht rechtsverbindlich.

6. **Lizenz für GitHub-Richtlinien.** Diese Marketplace-Bedingungen sind unter der [Creative Commons Zero-Lizenz](https://creativecommons.org/publicdomain/zero/1.0/) lizenziert. Einzelheiten finden Sie in unserem [Repository mit Websiterichtlinien](https://github.com/github/site-policy#license).

7. **Kontaktieren Sie uns.** Fragen zu den Marketplace-Bedingungen? Kontaktieren Sie uns über das [GitHub-Support-Portal](https://support.github.com/).
