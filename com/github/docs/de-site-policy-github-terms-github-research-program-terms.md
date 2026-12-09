Bedingungen des GitHub-Forschungsprogramms - GitHub Dokumente(function(){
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
4. Bedingungen des GitHub-Forschungsprogramms

[Site policy](/de/site-policy)
----------

In diesem Artikel

Bedingungen des GitHub-Forschungsprogramms
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-research-program-terms)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-research-program-terms.md)

In diesem Artikel
----------

* [A. Ihr Feedback](#a-your-feedback)

* [B. Vertraulichkeit](#b-confidentiality)

* [C. Eigentumsvorbehalt](#c-reservation-of-rights)

* [D. Datenschutz](#d-privacy)

* [E. GitHub-Dienstleistungs- und Software-Bestimmungen.](#e-github-services-and-software-terms)

* [F. Ausschluss von Gewährleistungen](#f-disclaimer-of-warranties)

* [G. Haftungsbeschränkung](#g-limitation-of-liability)

* [H. Sonstiges](#h-miscellaneous)

Willkommen beim GitHub-Forschungsprogramm (das „Programm“)! Um teilnehmen zu können, müssen Sie einer speziellen Reihe von Bedingungen zustimmen, der Vereinbarung zum GitHub-Forschungsprogramm („Vereinbarung“).

Diese Vereinbarung ist eine rechtsgültige Vereinbarung zwischen Ihnen („Sie“, „Ihr“) und GitHub, Inc. („GitHub“, „wir“ oder „uns“). Lesen Sie diese Vereinbarung unbedingt sorgfältig durch – Sie können nur Programmteilnehmer werden, wenn Sie alle Bedingungen dieser Vereinbarung akzeptieren. Indem Sie in irgendeiner Weise am Programm teilnehmen – zum Beispiel durch den Zugriff auf Informationen über GitHub-Produkte oder -Dienste, die der Öffentlichkeit noch nicht zur Verfügung stehen – stimmen Sie zu, an alle Bedingungen dieser Vereinbarung gebunden zu sein.

[A. Ihr Feedback](#a-your-feedback)
----------

Wir sind stets bemüht, unsere Produkte und Dienstleistungen zu verbessern, und Ihr Feedback als Programmteilnehmer wird uns dabei helfen. Wenn Sie uns über das Programm Ideen, Know-how, Algorithmen, Code-Beiträge, Vorschläge, Verbesserungswünsche, Empfehlungen oder sonstiges Feedback zu unseren Produkten oder Dienstleistungen geben (zusammen „Feedback“), benötigen wir die gesetzlichen Rechte diese Informationen für diese Zwecke zu verwenden und zu analysieren. In juristischer Sprache bedeutet dies, dass Sie GitHub eine gebührenfreie, vollständig bezahlte, weltweite, übertragbare, unterlizenzierbare, unwiderrufliche und unbefristete Lizenz zur Implementierung, Verwendung, Änderung, kommerziellen Nutzung und/oder Einbindung des Feedbacks in unsere Produkte und Dienstleistungen gewähren, und Dokumentation.

[B. Vertraulichkeit](#b-confidentiality)
----------

GitHub kann Ihnen Zugriff auf spezielle Informationen gewähren, die dem Rest der Welt nicht zur Verfügung stehen, um uns über das Programm Feedback zu geben (der „Zweck“). Aufgrund der sensiblen Natur dieser Informationen ist es uns wichtig sicherzustellen, dass Sie diese Informationen geheim halten.

Sie stimmen zu, dass alle nicht-öffentlichen Informationen, die wir mit Ihnen teilen oder auf die Sie als Programmteilnehmer möglicherweise Zugriff haben, als vertrauliche Informationen von GitHub (zusammen „vertrauliche Informationen“) gelten, unabhängig davon, ob sie als solche gekennzeichnet oder gekennzeichnet sind. Sie erklären sich damit einverstanden, solche vertraulichen Informationen nur für den oben genannten Zweck und nicht für andere Zwecke zu verwenden. Sie sollten das gleiche Maß an Sorgfalt walten lassen wie bei Ihren vertraulichen Informationen, aber nicht weniger als angemessene Vorkehrungen treffen, um eine unbefugte Nutzung, Offenlegung, Veröffentlichung oder Verbreitung unserer vertraulichen Informationen zu verhindern. Sie verpflichten sich, keine vertraulichen Informationen an Dritte weiterzugeben, zu veröffentlichen oder zu verbreiten.

Sie verstehen, dass die unbefugte Offenlegung oder Verwendung unserer vertraulichen Informationen uns irreparable Schäden und erhebliche Verletzungen zufügen kann, die für uns möglicherweise schwer zu quantifizieren sind. Dementsprechend stimmen Sie zu, dass wir zusätzlich zu allen anderen Rechten und Rechtsbehelfen, die wir möglicherweise haben, das Recht haben, sofortige Unterlassungsansprüche geltend zu machen, um sicherzustellen, dass Sie diese Vereinbarung einhalten. Wenn Sie aufgrund von Gesetzen, Vorschriften oder einer gültigen verbindlichen Anordnung eines zuständigen Gerichts verpflichtet sind, unsere vertraulichen Informationen offenzulegen, dürfen Sie dies tun, aber nur, wenn Sie uns vorher benachrichtigen und Ihr Bestes tun, um diese Offenlegung einzuschränken und zu tun sich um eine vertrauliche und schützende Behandlung solcher Informationen bemühen.

Die Verpflichtungen in diesem Abschnitt 2 gelten nicht für Informationen, die nachweislich: (i) der Öffentlichkeit allgemein zugänglich waren, bevor wir sie Ihnen offengelegt haben; (ii) der Öffentlichkeit allgemein zugänglich wurden, nachdem wir sie Ihnen offengelegt haben, ohne dass Sie oder Ihre Mitarbeiter oder Auftragnehmer etwas in Zusammenhang damit unternommen oder unterlassen haben; (iii) Ihnen bereits bekannt waren, bevor wir sie Ihnen offengelegt haben; (iv) Ihnen von einem Dritten offengelegt wurden, der diesbezüglich keine Vertraulichkeitsverpflichtungen hatte; (v) von Ihnen unabhängig entwickelt wurden, ohne dass eine Vertraulichkeitsverpflichtung gegenüber uns oder Dritten verletzt wurde; oder (vi) Ihnen gegenüber von uns mit der Erlaubnis zur Offenlegung in einem von einem unserer bevollmächtigten Vertreter unterzeichneten Schreiben freigegeben wurden.

[C. Eigentumsvorbehalt](#c-reservation-of-rights)
----------

Alle vertraulichen Informationen bleiben das alleinige und ausschließliche Eigentum von GitHub. Keine der Parteien erwirbt im Rahmen dieser Vereinbarung geistige Eigentumsrechte, sofern hierin nicht ausdrücklich angegeben.

[D. Datenschutz](#d-privacy)
----------

Durch die Teilnahme an diesem Programm stimmen Sie unserer Nutzung Ihrer personenbezogenen Daten zu Forschungszwecken und nicht zu anderen Zwecken zu. Als Teil des Programms können wir Ihre personenbezogenen Daten verwenden, um Sie zu kontaktieren, oder Ihre Daten speichern, um Sie zu einem späteren Zeitpunkt zu kontaktieren. Personenbezogene Daten umfassen keine aggregierten, nicht personenbezogenen Daten. Wir können aggregierte oder andere nicht persönlich identifizierbare Informationen verwenden, die durch das Programm gesammelt wurden, um unsere Produkte und Dienstleistungen zu betreiben, zu analysieren und zu verbessern.

Sie können Ihre Einwilligung jederzeit widerrufen und den Zugriff auf oder die Löschung der personenbezogenen Daten, die wir über Sie gespeichert haben, verlangen. Weitere Informationen darüber, wie Sie auf die personenbezogenen Daten, die GitHub über das Programm erhebt, zugreifen, sie aktualisieren, ändern oder löschen können, finden Sie in der [GitHub Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) oder kontaktieren Sie uns über unsere[Kontaktformular zum Datenschutz](https://github.com/contact/privacy).

[E. GitHub-Dienstleistungs- und Software-Bestimmungen.](#e-github-services-and-software-terms)
----------

Wenn der Zugriff auf die Dienste oder Software von GitHub erforderlich ist, um an bestimmten Studien oder Aktivitäten des Programms teilzunehmen, gelten die entsprechenden Dienste oder die Softwarevereinbarung für Ihre Nutzung dieser Produkte (die „allgemein geltenden Bedingungen“). Im Falle eines direkten Konflikts zwischen dieser Vereinbarung und den allgemein geltenden Bedingungen haben Ihre allgemein geltenden Bedingungen Vorrang, außer in Bezug auf die Verwendung vertraulicher Informationen (wie unten definiert), in diesem Fall hat diese Vereinbarung Vorrang.

[F. Ausschluss von Gewährleistungen](#f-disclaimer-of-warranties)
----------

Alle vertraulichen Informationen und sonstigen Materialien, die Sie über das Programm erhalten, werden „wie besehen“ und ohne jegliche Gewährleistung bereitgestellt. Ohne dies einzuschränken, lehnen wir ausdrücklich alle Gewährleistungen, ob ausdrücklich, stillschweigend oder gesetzlich, in Bezug auf das Programm ab, einschließlich, aber nicht beschränkt auf Gewährleistung der Marktgängigkeit, Eignung für einen bestimmten Zweck, Titel, Sicherheit, Genauigkeit und Nichtverletzung.

[G. Haftungsbeschränkung](#g-limitation-of-liability)
----------

Sofern nicht gesetzlich verboten, verstehen Sie und stimmen zu, dass wir Ihnen oder Dritten gegenüber nicht für entgangenen Gewinn, Nutzung, Goodwill oder Daten oder für zufällige, indirekte, besondere, Folge- oder exemplarische Schäden haftbar sind.

Unsere Haftung ist beschränkt, unabhängig davon, ob wir über die Möglichkeit solcher Schäden informiert wurden oder nicht, und selbst wenn sich herausstellt, dass ein in dieser Vereinbarung festgelegter Rechtsbehelf seinen wesentlichen Zweck verfehlt hat. Wir übernehmen keine Haftung für Ausfälle oder Verzögerungen aufgrund von Angelegenheiten, die außerhalb unserer angemessenen Kontrolle liegen.

[H. Sonstiges](#h-miscellaneous)
----------

### [1. Anwendbares Recht](#1-governing-law) ###

Sofern das geltende Recht nichts anderes vorsieht, unterliegen diese Vereinbarung zwischen Ihnen und GitHub und jeder Zugriff auf oder jede Nutzung der Website oder des Dienstes ohne Rücksicht auf die Bundesgesetze der Vereinigten Staaten von Amerika und die Gesetze des Staates Kalifornien zu Kollisionsnormen. Sie und GitHub stimmen zu, sich der ausschließlichen Zuständigkeit und dem ausschließlichen Gerichtsstand der Gerichte in der Stadt und im Landkreis San Francisco, Kalifornien, zu unterwerfen.

### [2. Nichtübertragbarkeit](#2-non-assignability) ###

GitHub kann diese Vereinbarung ganz oder teilweise jederzeit mit oder ohne Ihre Zustimmung an eine natürliche oder juristische Person abtreten oder delegieren, einschließlich der Lizenzgewährung in Abschnitt A. Sie dürfen keine Rechte oder Pflichten aus dieser Vereinbarung ohne abtreten oder delegieren unsere vorherige schriftliche Zustimmung und jede unbefugte Abtretung und Delegierung durch Sie ist ungültig.

### [4. Salvatorische Klausel, kein Verzicht und Fortbestand](#3-severability-no-waiver-and-survival) ###

Wenn ein Teil dieser Vereinbarung ungültig oder nicht durchsetzbar ist, wird dieser Teil der Vereinbarung so ausgelegt, dass er die ursprüngliche Absicht der Parteien widerspiegelt. Die übrigen Bestimmungen bleiben hiervon unberührt und gültig. Jegliches Versäumnis seitens GitHub, eine Bestimmung dieser Vereinbarung durchzusetzen, gilt nicht als Verzicht auf unser Recht, diese Bestimmung durchzusetzen. Unsere Rechte aus dieser Vereinbarung gelten auch nach Beendigung dieser Vereinbarung.

### [5. Änderungen; Vollständige Vereinbarung](#4-amendments-complete-agreement) ###

Diese Vereinbarung kann nur durch eine schriftliche Zusatzvereinbarung geändert werden, die von einem bevollmächtigten Vertreter von GitHub unterzeichnet wird. Diese Vereinbarung stellt zusammen mit den allgemein geltenden Bedingungen und der GitHub-Datenschutzerklärung die vollständige und ausschließliche Erklärung der Vereinbarung zwischen Ihnen und uns dar. Diese Vereinbarung ersetzt alle mündlichen oder schriftlichen Vorschläge oder vorherigen Vereinbarungen sowie alle anderen Mitteilungen zwischen Ihnen und GitHub in Bezug auf den Gegenstand dieser Bedingungen, einschließlich aller Vertraulichkeits- oder Geheimhaltungsvereinbarungen.
