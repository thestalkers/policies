Allgemeine Geschäftsbedingungen für GitHub-Open-Source-Anwendungen - GitHub Dokumente(function(){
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
4. Allgemeine Geschäftsbedingungen für GitHub-Open-Source-Anwendungen

[Site policy](/de/site-policy)
----------

In diesem Artikel

Allgemeine Geschäftsbedingungen für GitHub-Open-Source-Anwendungen
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-open-source-applications-terms-and-conditions)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-open-source-applications-terms-and-conditions.md)

In diesem Artikel
----------

* [Verbindung zu GitHub herstellen](#connecting-to-github)

* [Open-Source-Lizenzen und Hinweise](#open-source-licenses-and-notices)

* [Logos von GitHub](#githubs-logos)

* [Datenschutz](#privacy)

* [Weitere Dienste](#additional-services)

* [Verschiedenes](#miscellanea)

Diese Allgemeinen Geschäftsbedingungen für GitHub-Open-Source-Anwendungen („Anwendungsbedingungen“) sind eine rechtliche Vereinbarung zwischen Ihnen (entweder als Einzelperson oder im Namen einer juristischen Person) und GitHub, Inc. in Bezug auf Ihre Nutzung der Anwendungen von GitHub, wie GitHub Desktop™ und zugehörige Dokumentation ("Software"). Diese Anwendungsbedingungen gelten für die ausführbare Codeversion der Software. Der Quellcode für die Software ist separat und kostenlos im Rahmen von Open-Source-Software-Lizenzvereinbarungen erhältlich. Wenn Sie nicht allen Bestimmungen dieser Anwendungsbedingungen zustimmen, dürfen Sie die Software nicht herunterladen, installieren, verwenden oder kopieren.

[Verbindung zu GitHub herstellen](#connecting-to-github)
----------

Wenn Sie die Software so konfigurieren, dass sie mit einem oder mehreren Konten auf der Website GitHub.com oder mit einer Bereitstellung von GitHub Enterprise Server funktioniert, unterliegt Ihre Nutzung der Software auch den geltenden Vertragsbedingungen der Website GitHub.com und/oder der geltenden Lizenzvereinbarung für Ihre Bereitstellung von GitHub Enterprise Server („GitHub-Bedingungen”).

Jegliche Nutzung der Software, die gegen Ihre geltenden GitHub-Bedingungen verstößt, stellt auch einen Verstoß gegen diese Anwendungsbedingungen dar.

[Open-Source-Lizenzen und Hinweise](#open-source-licenses-and-notices)
----------

Die Open Source-Lizenz für die Software ist in der Dokumentation „Open Source Notices“ enthalten, die der Software beiliegt. Diese Dokumentation enthält auch Kopien aller anwendbaren Open-Source-Lizenzen.

Soweit die Bedingungen der für Open-Source-Komponenten geltenden Lizenzen GitHub dazu verpflichten, ein Angebot zur Bereitstellung des Quellcodes in Verbindung mit der Software abzugeben, wird ein solches Angebot hiermit unterbreitet, und Sie können es ausüben, indem Sie sich an GitHub wenden: <https://github.com/contact>

Sofern nicht anders schriftlich mit GitHub vereinbart, umfasst Ihre Vereinbarung mit GitHub immer mindestens diese Anwendungsbedingungen. Open-Source-Softwarelizenzen für den Quellcode der Software stellen separate schriftliche Vereinbarungen dar. In dem begrenzten Umfang, in dem die Open-Source-Softwarelizenzen diese Anwendungsbedingungen ausdrücklich ersetzen, regeln die Open-Source-Lizenzen Ihre Vereinbarung mit GitHub für die Nutzung der Software oder bestimmter enthaltener Komponenten der Software.

[Logos von GitHub](#githubs-logos)
----------

Die in der Software enthaltene Lizenzgewährung gilt nicht für die Marken von GitHub, zu denen die Logodesigns der Software gehören. GitHub behält sich alle Marken- und Urheberrechte an und für alle GitHub-Marken vor. Zu den Logos von GitHub gehören beispielsweise die stilisierten Designs, die „logo“ im Dateititel im Ordner „logos“ enthalten.

Die Namen GitHub, GitHub Desktop, GitHub für Mac, GitHub für Windows, Octocat und zugehörige GitHub-Logos und/oder stilisierte Namen sind Marken von GitHub. Sie erklären sich damit einverstanden, diese Marken ohne die vorherige schriftliche Genehmigung von GitHub in keiner Weise anzuzeigen oder zu verwenden, es sei denn, dies ist in der Logos- und Nutzungsrichtlinie von GitHub zulässig: <https://github.com/logos>.

[Datenschutz](#privacy)
----------

Die Software kann persönliche Daten erheben. Sie können steuern, welche Informationen die Software im Einstellungsfeld sammelt. Wenn die Software personenbezogene Daten im Namen von GitHub erhebt, verarbeitet GitHub diese Daten gemäß der [GitHub Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement).

[Weitere Dienste](#additional-services)
----------

**Auto-Update-Dienste**

Die Software kann einen automatischen Aktualisierungsdienst („Dienst“) beinhalten. Wenn Sie den Dienst nutzen oder Software herunterladen, die den Dienst automatisch aktiviert, aktualisiert GitHub die Software automatisch, wenn eine neue Version verfügbar ist.

**Ausschlüsse und Haftungsbeschränkung**

DER SERVICE WIRD OHNE MÄNGELGEWÄHR BEREITGESTELLT, UND ES WIRD KEINE AUSDRÜCKLICHE ODER STILLSCHWEIGENDE GEWÄHRLEISTUNG GEWÄHRT. IHRE NUTZUNG DES DIENSTES ERFOLGT AUF IHR EIGENES RISIKO. GitHub garantiert nicht, dass (i) der Dienst Ihre spezifischen Anforderungen erfüllt; (ii) der Dienst vollständig mit einer bestimmten Plattform kompatibel ist; (iii) Ihre Nutzung des Dienstes ununterbrochen, zeitgerecht, sicher oder fehlerfrei erfolgt; (iv) die Ergebnisse, die durch die Nutzung des Dienstes erzielt werden können, genau oder zuverlässig sind; (v) die Qualität von Produkten, Dienstleistungen, Informationen oder anderen Materialien, die Sie über den Dienst gekauft oder erhalten haben, Ihren Erwartungen entspricht; oder (vi) alle Fehler im Service werden korrigiert.

SIE VERSTEHEN AUSDRÜCKLICH UND STIMMEN ZU, DASS GITHUB NICHT FÜR DIREKTE, INDIREKTE, ZUFÄLLIGE, SPEZIELLE, FOLGE- ODER EXEMPLARISCHE SCHÄDEN HAFTBAR IST, EINSCHLIESSLICH, ABER NICHT BESCHRÄNKT AUF SCHÄDEN FÜR ENTGANGENEN GEWINN, FIRMENWERT, NUTZUNG, DATEN ODER ANDERE IMMATERIELLE VERLUSTE (AUCH WENN GITHUB AUF DIE MÖGLICHKEIT SOLCHER SCHÄDEN IM ZUSAMMENHANG MIT DEM DIENST HINGEWIESEN WURDE), DIE MIT DIESEM DIENST IN ZUSAMMENHANG STEHEN, einschließlich: (i) die Nutzung oder die Unfähigkeit zur Nutzung des Dienstes; (ii) die Kosten für die Beschaffung von Ersatzwaren und -dienstleistungen, die sich aus gekauften oder erhaltenen Waren, Daten, Informationen oder Dienstleistungen oder empfangenen Nachrichten oder Transaktionen ergeben, die über oder von dem Dienst eingegangen wurden; (iii) unbefugter Zugriff auf oder Änderung Ihrer Übertragungen oder Daten; (iv) Äußerungen oder Verhaltensweisen Dritter auf dem Dienst; (v) oder andere Angelegenheiten im Zusammenhang mit dem Dienst.

GitHub behält sich das Recht vor, den Dienst (oder Teile davon) jederzeit und von Zeit zu Zeit mit oder ohne Vorankündigung vorübergehend oder dauerhaft zu ändern oder einzustellen. GitHub haftet Ihnen oder Dritten gegenüber nicht für Preisänderungen, Aussetzungen oder Unterbrechungen des Dienstes.

[Verschiedenes](#miscellanea)
----------

1. Keine Verzichtserklärung. Falls GitHub ein Recht oder eine Bestimmung aus diesen Anwendungsbedingungen nicht ausübt bzw. nicht durchsetzt, stellt dies keinen Verzicht auf das betreffende Recht bzw. die betreffende Bestimmung dar.

2. Gesamter Vertrag. Diese Anwendungsbedingungen stellen zusammen mit allen anwendbaren Datenschutzhinweisen die gesamte Vereinbarung zwischen Ihnen und GitHub dar und regeln Ihre Nutzung der Software und ersetzen alle vorherigen Vereinbarungen zwischen Ihnen und GitHub (einschließlich, aber nicht beschränkt auf frühere Versionen der Anwendungsbedingungen). ).

3. Anwendbares Recht. Sie stimmen zu, dass diese Anwendungsbedingungen und Ihre Nutzung der Software dem kalifornischen Recht unterliegen und alle Streitigkeiten im Zusammenhang mit der Software vor ein zuständiges Gericht in oder in der Nähe von San Francisco, Kalifornien, gebracht werden müssen.

4. Pakete von Drittanbietern. Die Software unterstützt „Pakete“ von Drittanbietern, die die Funktionalität der Software modifizieren, hinzufügen, entfernen oder ändern können. Diese Pakete fallen nicht unter diese Anwendungsbedingungen und können ihre eigene Lizenz enthalten, die Ihre Nutzung dieses bestimmten Pakets regelt.

5. Keine Änderungen; Vollständige Vereinbarung. Diese Anwendungsbedingungen dürfen nur durch eine schriftliche Änderung geändert werden, die von einem autorisierten Vertreter von GitHub unterzeichnet wurde, oder durch die Veröffentlichung einer überarbeiteten Version durch GitHub. Diese Anwendungsbedingungen stellen zusammen mit allen anwendbaren Open-Source-Lizenzen und Hinweisen sowie der Datenschutzerklärung von GitHub die vollständige und ausschließliche Erklärung der Vereinbarung zwischen Ihnen und uns dar. Diese Anwendungsbedingungen ersetzen alle mündlichen oder schriftlichen Vorschläge oder vorherigen Vereinbarungen sowie alle anderen Mitteilungen zwischen Ihnen und GitHub in Bezug auf den Gegenstand dieser Bedingungen.

6. Lizenz für GitHub-Richtlinien. Diese Anwendungsbedingungen sind unter der [Creative Commons Zero-Lizenz](https://creativecommons.org/publicdomain/zero/1.0/) lizenziert. Einzelheiten finden Sie in unserem [Repository mit Websiterichtlinien](https://github.com/github/site-policy#license).

7. Kontaktieren Sie uns. Fragen zu den Nutzungsbedingungen? Kontaktieren Sie uns über das [GitHub-Support-Portal](https://support.github.com/).
