GitHub-Erklärung gegen moderne Sklaverei und Kinderarbeit - GitHub Dokumente(function(){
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
3. [GitHub-Unternehmensrichtlinien](/de/site-policy/github-company-policies)
4. GitHub-Erklärung gegen moderne Sklaverei und Kinderarbeit

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Erklärung gegen moderne Sklaverei und Kinderarbeit
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-company-policies/github-statement-against-modern-slavery-and-child-labor)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-company-policies%2Fgithub-statement-against-modern-slavery-and-child-labor.md)

In diesem Artikel
----------

* [Struktur, Geschäft und Lieferketten von GitHub](#githubs-structure-business-and-supply-chains)

* [Richtlinien in Bezug auf moderne Sklaverei und Kinderarbeit](#policies-in-relation-to-modern-slavery-and-child-labor)

* [Arbeitsgesetze und -praktiken](#labor-laws-and-practices)

* [Due-Diligence-Prozesse in Bezug auf moderne Sklaverei und Kinderarbeit in seinen Geschäfts- und Lieferketten](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)

* [Stellen in den Geschäfts- und Lieferketten von GitHub, an denen ein Risiko moderner Sklaverei und Kinderarbeit besteht, und Maßnahmen, die GitHub ergriffen hat, um dieses Risiko zu bewerten und zu bewältigen](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)

* [Wirksamkeit, um sicherzustellen, dass weder moderne Sklaverei noch Kinderarbeit in den Geschäften oder Lieferketten von GitHub vorkommen](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)

* [Training für GitHub-Mitarbeiter zu moderner Sklaverei und Menschenhandel](#training-for-github-staff-about-modern-slavery-and-human-trafficking)

*2018 Erklärung*

Nach Angaben der Internationalen Arbeitsorganisation (ILO) waren 2016 weltweit [40 Millionen Menschen Opfer moderner Sklaverei, und 152 Millionen Kinder waren Kinderarbeit ausgesetzt](https://www.ilo.org/global/about-the-ilo/newsroom/news/WCMS_574717/lang--en/index.htm). Laut der [ILO](https://www.ilo.org/topics-and-sectors/forced-labour-modern-slavery-and-trafficking-persons):

* 1 von 4 Opfern moderner Sklaverei sind Kinder.
* Von den 24,9 Millionen Menschen, die in Zwangsarbeit gefangen sind, werden 16 Millionen Menschen im privaten Sektor wie Hausarbeit, Bau oder Landwirtschaft ausgebeutet; 4,8 Millionen Menschen in erzwungener sexueller Ausbeutung und 4 Millionen Menschen in Zwangsarbeit durch staatliche Behörden.
* Frauen und Mädchen sind überproportional von Zwangsarbeit betroffen und machen 99 % der Opfer in der kommerziellen Sexindustrie und 58 % in anderen Sektoren aus.

GitHub bedauert das Vorhandensein und Fortbestehen von moderner Sklaverei und Kinderarbeit und nimmt seine Verantwortung ernst, sicherzustellen, dass weder moderne Sklaverei noch Kinderarbeit in seiner Lieferkette oder in irgendeinem Teil seines Geschäfts stattfindet. („Moderne Sklaverei“ in dieser Erklärung bezieht sich auf Sklaverei, Zwangs- oder Pflichtarbeit, Menschenhandel, Leibeigenschaft und Arbeiter, die inhaftiert, verpflichtet oder gebunden sind. „Kinderarbeit“ bezieht sich auf Arbeiten, die von Personen unter 16 Jahren oder unter 14 Jahren für leichte Arbeiten ausgeführt werden, sofern sie nicht auf Zeiten beschränkt sind, die die Schulbildung des Kindes beeinträchtigen, und nicht unter Bedingungen, die die Gesundheit oder das Wohlbefinden des Kindes beeinträchtigen .)

Gemäß dem [UK Modern Slavery Act](https://www.legislation.gov.uk/ukpga/2015/30/section/54/enacted) und in Übereinstimmung mit dem [ILO 2014 Protocol to its Forced Labour Convention](https://www.ilo.org/dyn/normlex/en/f?p=NORMLEXPUB:12100:0::NO::P12100_ILO_CODE:P029), der [ILO Declaration on Fundamental Principles and Rights at Work](https://www.ilo.org/ilo-declaration-fundamental-principles-and-rights-work) und dem [United Nations Sustainable Development Goals target 8.7](https://sdgs.un.org/goals/goal8), beschreibt diese Erklärung gegen moderne Sklaverei und Kinderarbeit von 2018 („die Erklärung”) die Schritte, die GitHub unternommen hat, um moderne Sklaverei und Kinderarbeit in seinem Geschäft oder seiner Lieferkette zu verhindern.

[Struktur, Geschäft und Lieferketten von GitHub](#githubs-structure-business-and-supply-chains)
----------

GitHub ist eine Softwareentwicklungsplattform mit Hauptsitz in San Francisco und Mitarbeitern und Auftragnehmern, die in zahlreichen Ländern tätig sind.

Alle GitHub-Mitarbeiter und einzelne unabhängige Auftragnehmer sind freiwillig und nach Belieben. GitHub verfügt über eine weitgehend verteilte Belegschaft und ist bestrebt, seinen Mitarbeitern und Auftragnehmern unabhängig vom Standort eine wettbewerbsfähige Vergütung und Leistungen zu bieten. Dies gilt unabhängig davon, ob wir unabhängige Auftragnehmer direkt oder über einen Vermittler beauftragen.

GitHub betreibt keine Fertigung oder produziert keine Hardware, noch verwendet GitHub Personalvermittlungsagenturen für die Art von Dienstleistungen, die häufig von Wanderarbeitnehmern erbracht werden. Aufgrund der Art des Geschäfts von GitHub ist es nicht plötzlichen Änderungen der Arbeitsbelastung oder Preisdruck ausgesetzt, was häufig die Nachfrage nach Praktiken antreibt, die das Risiko von Zwangsarbeit in Lieferketten erhöhen, wie z. B. erzwungene Überstunden.

GitHub bietet Kunden auf der ganzen Welt kostenlose und kostenpflichtige Software sowie webbasierte Software als Service an. Zu den Produkten von GitHub gehören:

* GitHub.com: webbasierte Zusammenarbeits- und Code-Hosting-Plattform
* GitHub Enterprise: On-Premise Zusammenarbeits- und Code-Hosting-Software
* Electron: Framework zum Schreiben von plattformübergreifenden Desktop-Apps
* GitHub Desktop: Desktop-App für den Zugriff auf GitHub.com und GitHub Enterprise

Die Lieferkette von GitHub besteht aus Waren und Dienstleistungen für unsere Produkte und Betriebe, darunter Computerdienste, Veranstaltungsplanung, Kauf von Einzelhandels- und Werbeartikeln, Büromaterial und Leasing von Einrichtungen wie Büroflächen und Rechenzentren.

[Richtlinien in Bezug auf moderne Sklaverei und Kinderarbeit](#policies-in-relation-to-modern-slavery-and-child-labor)
----------

### [Moderne Sklaverei und Kinderarbeit](#modern-slavery-and-child-labor) ###

Der **Verhaltenskodex von GitHub** verbietet es, moderne Sklaverei (Sklaverei, Zwangs- oder Pflichtarbeit, Menschenhandel, Leibeigenschaft, Gefangenschaft oder Schuldknechtschaft) oder Kinderarbeit in seiner Geschäftstätigkeit wissentlich anzuwenden, sich daran zu beteiligen, diese zu unterstützen oder zu tolerieren. Jeder Mitarbeiter oder Auftragnehmer von GitHub, der gegen dieses Verbot verstößt, muss mit der Kündigung des Arbeitsverhältnisses oder der Geschäftsbeziehung rechnen.

Die **Verhaltensnormen von GitHub** verbieten unsichere und illegale Verhaltensweisen, einschließlich der wissentlichen Nutzung, Beteiligung, Unterstützung oder Duldung moderner Sklaverei (Sklaverei, Zwangs- oder Pflichtarbeit, Menschenhandel, Leibeigenschaft oder Arbeiter, die in Gefangenschaft oder Schuldknechtschaft gehalten werden) oder Kinderarbeit.

GitHub hält sich an Gesetze, die Menschenhandel und Kinderarbeit in den Ländern verbieten, in denen das Unternehmen tätig ist, einschließlich der [U.S. Federal Acquisition Regulation 22.17 on combatting human trafficking](https://www.govinfo.gov/content/pkg/CFR-2009-title48-vol1/pdf/CFR-2009-title48-vol1-part22-subpart22-17.pdf).

Darüber hinaus ist GitHub eine Partnerschaft mit dem FairHotel-Programm eingegangen, was bedeutet, dass GitHub seine Mitarbeiter ermutigt, von FairHotel unterstützte Hotels zu wählen, in denen die Arbeitnehmer faire Löhne, angemessene Leistungen und eine Stimme am Arbeitsplatz erhalten. FairHotel-Partner zu sein bedeutet auch, dass GitHub Hotels als fairer Arbeitgeber Geschäfte macht.

In Zukunft wird GitHub diese Erklärung allen Mitarbeitern, Auftragnehmern und Lieferanten, einschließlich Personalvermittlern und Arbeitsagenturen, mitteilen. Darüber hinaus entwickelt GitHub Schulungen für alle GitHub-Mitarbeiter zu moderner Sklaverei und Kinderarbeit. GitHub veröffentlicht seine Erklärung gegen Moderne Sklaverei und Kinderarbeit, sodass sie für jeden einsehbar ist.

GitHub hat eine Nicht-Vergeltungsrichtlinie für die Meldung arbeitsplatzbezogener Bedenken. In Übereinstimmung mit dieser Erklärung ermöglicht GitHub Mitarbeitern und Auftragnehmern, Probleme in Bezug auf moderne Sklaverei und Kinderarbeit ohne Angst vor Vergeltungsmaßnahmen zu melden.

[Arbeitsgesetze und -praktiken](#labor-laws-and-practices)
----------

Die Arbeitspraktiken von GitHub sind

**fair**:

* GitHub zahlt seinen Mitarbeitern und Auftragnehmern einen fairen Lohn in Übereinstimmung mit den geltenden gesetzlichen Löhnen
* GitHub sorgt für menschenwürdige Arbeitsbedingungen
* GitHub verlangt von Arbeitern nicht, dass sie die Höchststundenanzahl für einen Arbeitstag, die durch die vor Ort und auf nationaler Ebene geltenden Gesetze und Regelungen festgelegt wurde, überschreiten.
* GitHub bezahlt seine Mitarbeiter und Auftragnehmer zeitnah, mit Unterlagen (z. B. einer Gehaltsabrechnung), die die Grundlage ihrer Bezahlung angeben, und führt Mitarbeiterunterlagen in Übereinstimmung mit lokalen und nationalen Gesetzen

**menschlich und ethisch korrekt**:

* GitHub arbeitet ausschließlich mit freiwilliger Arbeit
* GitHub verbietet Kinderarbeit
* GitHub toleriert keine körperliche Züchtigung oder Misshandlung.
* GitHub toleriert keine Belästigung oder rechtswidrige Diskriminierung in der Belegschaft oder am Arbeitsplatz

**respektvoll**:

* GitHub schützt die Rechte seiner Mitarbeiter auf Vereinigungsfreiheit und Kollektivverhandlungen gemäß den gesetzlichen Anforderungen, einschließlich der Veröffentlichung von rechtlichen Hinweisen auf Mitarbeiterrechte gemäß dem National Labour Relations Act
* GitHub bietet Mitarbeitern Vorteile auf oder über dem Niveau, das in der Branche erwartet wird
* GitHub ermutigt Mitarbeiter, Beschwerden am Arbeitsplatz zu melden, und toleriert keine Vergeltungsmaßnahmen für die Meldung

[Due-Diligence-Prozesse in Bezug auf moderne Sklaverei und Kinderarbeit in seinen Geschäfts- und Lieferketten](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)
----------

GitHub bewertet sein Geschäft und seine Lieferkette auf Risiken im Zusammenhang mit moderner Sklaverei und Kinderarbeit. Gestützt auf internes und externes Menschenrechts-Know-how führte GitHub eine funktionsübergreifende Analyse durch (einschließlich Politik, Recht, Beschaffung, Finanzen und Betrieb, insbesondere Personalwesen), um festzustellen, wo Arbeitsdienste in seinem Geschäft und seiner Lieferkette vorhanden sind, und um Potenziale zu identifizieren Risiken im Zusammenhang mit moderner Sklaverei und Kinderarbeit. GitHub priorisiert Bereiche, in denen diese Risiken in Bezug auf Schweregrad, Umfang oder Wahrscheinlichkeit von größerer Bedeutung sein könnten, um eine größere Sorgfaltspflicht, Überwachung und Überprüfung zu erhalten. GitHub prüft weiterhin, wo Risiken auftreten können und wie man sie angeht. Darüber hinaus erhält GitHub jetzt die Zusicherung seiner Lieferanten, dass sie Praktiken anwenden, die mit dieser Erklärung übereinstimmen, einschließlich der Einhaltung von Gesetzen in Bezug auf moderne Sklaverei oder Kinderarbeit.

[Stellen in den Geschäfts- und Lieferketten von GitHub, an denen ein Risiko moderner Sklaverei und Kinderarbeit besteht, und Maßnahmen, die GitHub ergriffen hat, um dieses Risiko zu bewerten und zu bewältigen](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)
----------

GitHub hat keine Lieferanten mit hohem Risiko identifiziert; Moderne Sklaverei oder Kinderarbeit würden jedoch eher bei Lieferanten für Dienstleistungen auftreten, die Handarbeit beinhalten, wie z. B. Veranstaltungsunterstützung, Bau, Einrichtungen und Gastronomie. GitHub wird seine bestehenden Lieferanten prüfen und von solchen in solchen Bereichen mit höherem Risiko verlangen, dass sie bestätigen, dass sie Dienstleistungen im Einklang mit dieser Erklärung erbringen.

Obwohl GitHub keine tatsächliche oder angebliche moderne Sklaverei oder Kinderarbeit in seinem Geschäft oder seiner Lieferkette kennt und keine glaubwürdige Grundlage hat, um zu glauben, dass dies der Fall ist, verpflichtet sich GitHub, Abhilfemaßnahmen bereitzustellen, wenn GitHub selbst direkt moderne Sklaverei oder Kinderarbeit verursachen sollte und zur Behebung breiterer Muster der Nichteinhaltung dieser Erklärung, die durch Mängel in den Systemen oder Prozessen von GitHub verursacht werden. Die Abhilfemaßnahmen von GitHub für einzelne Opfer würden Protokolle für angemessene Sofortmaßnahmen zur Beseitigung der modernen Praktiken der Sklaverei und Kinderarbeit sowie Ressourcen für angemessene und angemessene Opferdienste umfassen, die darauf abzielen, den erlittenen Schaden auszugleichen.

[Wirksamkeit, um sicherzustellen, dass weder moderne Sklaverei noch Kinderarbeit in den Geschäften oder Lieferketten von GitHub vorkommen](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)
----------

GitHub hält sich an Gesetze in Bezug auf moderne Sklaverei und Kinderarbeit und wird dies auch weiterhin tun.

In Zukunft fordert GitHub nun von seinen Lieferanten, diese Erklärung sowie Gesetze in Bezug auf moderne Sklaverei und Kinderarbeit einzuhalten. GitHub verlangt nun auch von seinen Lieferanten:

* Moderne Sklaverei oder Kinderarbeit nicht anwenden, daran teilnehmen, sie unterstützen oder tolerieren.
* Keine irreführenden oder betrügerischen Rekrutierungs- oder Einstellungspraktiken für Mitarbeiter oder Vertragsarbeiter anwenden.
* Keine Rekrutierungs- oder Einstellungsgebühren von Mitarbeitern oder Vertragsarbeitern verlangen.
* Pass, Führerschein oder andere Identitätsdokumente nicht zerstören, verbergen, beschlagnahmen oder anderweitig den Zugang eines Mitarbeiters oder Vertragsarbeiters verweigern.
* Uns erlauben, unsere Vereinbarungen mit ihnen für jede Verletzung ihrer Verpflichtungen in Bezug auf moderne Sklaverei oder Kinderarbeit zu kündigen und
* Entschädigung von Arbeitnehmern, die nachweislich einer Form von moderner Sklaverei oder Kinderarbeit ausgesetzt sind, sofern dies gesetzlich vorgeschrieben ist.

Darüber hinaus ermutigt GitHub seine Lieferanten nachdrücklich dazu:

* Durchführung von Due-Diligence-Prozessen für moderne Sklaverei und Kinderarbeit, einschließlich Risikobewertungen, für ihre Lieferanten;
* Schritte unternehmen, um identifizierte Risiken anzugehen und
* Verwendung einer ähnlicher Sprache gegen moderne Sklaverei und Kinderarbeit gegenüber ihren Lieferanten.

Die Beschaffungsanweisungen von GitHub für Mitarbeiter, die Einkäufe im Unternehmen tätigen, enthalten jetzt einen Verweis auf die Anforderung an Lieferanten, den Verhaltenskodex für Lieferanten von Microsoft oder diese Erklärung einzuhalten.

[Training für GitHub-Mitarbeiter zu moderner Sklaverei und Menschenhandel](#training-for-github-staff-about-modern-slavery-and-human-trafficking)
----------

GitHub entwickelt Schulungen zu moderner Sklaverei und Kinderarbeit, die für alle Mitarbeiter im Hinblick auf das Geschäft und die Lieferkette von GitHub obligatorisch sein werden. GitHub wird Lieferanten hervorheben, die Dienstleistungen erbringen, die manuelle Arbeit beinhalten, wie z.

**Der Vorstand von GitHub hat dieser Erklärung zugestimmt. [Hier](/assets/images/help/site-policy/github-statement-against-modern-slavery-and-child-labor.pdf) können Sie sich eine Kopie dieser Erklärung (PDF) ansehen, die vom Chief Strategy Officer und General Counsel von GitHub unterzeichnet wurde.**
