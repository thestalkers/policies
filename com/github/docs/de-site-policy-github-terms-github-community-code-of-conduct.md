Verhaltenskodex für die GitHub-Community - GitHub Dokumente(function(){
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
4. Verhaltenskodex für die GitHub-Community

[Site policy](/de/site-policy)
----------

In diesem Artikel

Verhaltenskodex für die GitHub-Community
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-community-code-of-conduct)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-community-code-of-conduct.md)

In diesem Artikel
----------

* [Überblick und Zweck](#overview-and-purpose)

* [Versprechen](#pledge)

* [Standards](#standards)

* [Durchsetzung](#enforcement)

* [Kontaktaufnahme mit GitHub-Mitarbeitern](#contacting-github-staff)

* [Rechtliche Hinweise](#legal-notices)

[Überblick und Zweck](#overview-and-purpose)
----------

Millionen von Entwicklern auf der ganzen Welt hosten Millionen von Projekten – sowohl Open als auch Closed Source – auf GitHub. Wir haben das Glück, jeden Tag eine Rolle bei der Ermöglichung der Zusammenarbeit in der Entwickler-Community spielen zu können, eine Verantwortung, die wir nicht auf die leichte Schulter nehmen. Gemeinsam haben wir alle die aufregende Gelegenheit, dies zu einer Community zu machen, auf die wir stolz sein können.

Die GitHub-Community, unterstützt von GitHub Discussions, soll ein Ort für weitere Zusammenarbeit, Unterstützung und Brainstorming sein. Dies ist ein zivilisierter Ort, um mit anderen Benutzern in Kontakt zu treten, neue Fähigkeiten zu erlernen, Feedback und Ideen auszutauschen und all die Unterstützung zu finden, die Sie für Ihre GitHub-Projekte benötigen. Durch die Teilnahme an der GitHub-Community stimmen Sie den [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) und den [Richtlinien zur akzeptablen Nutzung von GitHub](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) zu, die für GitHub.com gelten, sowie diesen für die GitHub-Community spezifischen Verhaltensregeln.

Mit diesen Verhaltensregeln möchten wir Ihnen verdeutlichen, wie Sie am besten in der GitHub-Community zusammenarbeiten, was Sie von Moderatoren erwarten können und welche Art von Aktionen oder Inhalten zu einer vorübergehenden oder dauerhaften Aussetzung der Teilnahme an der Community führen können. Wir untersuchen alle Missbrauchsmeldungen und moderieren ggf. öffentliche Inhalte innerhalb der GitHub-Community, die unserer Meinung nach entweder gegen die GitHub-Vertragsbedingungen oder diese Verhaltensregeln verstoßen.

Unsere vielfältige Benutzerbasis bringt unterschiedliche Perspektiven, Ideen und Erfahrungen mit und reicht von Leuten, die letzte Woche ihr erstes „Hallo Welt“-Projekt erstellt haben, bis zu den bekanntesten Softwareentwicklern der Welt. Wir sind bestrebt, GitHub zu einer Umgebung zu machen, die all die verschiedenen Stimmen und Perspektiven unserer Community willkommen heißt und gleichzeitig einen sicheren Ort für Entwickler bietet, an dem sie ihre beste Arbeit leisten können.

[Versprechen](#pledge)
----------

Da wir ein offenes und freundliches Umfeld fördern möchten, verpflichten wir uns als Mitwirkende und Betreiber, die Teilnahme an der GitHub-Community zu einer belästigungsfreien Erfahrung für alle zu machen, unabhängig von Alter, Körpergröße, Behinderung, ethnischer Zugehörigkeit, Geschlechtsidentität und -ausdruck, Erfahrungsniveau, Nationalität, persönlichem Erscheinungsbild, ethnischer Herkunft, Religion oder sexueller Identität und Orientierung.

[Standards](#standards)
----------

Behandeln Sie die GitHub-Community mit Respekt. Wir sind eine gemeinsame Ressource – ein Ort, an dem Fähigkeiten, Wissen und Interessen durch kontinuierliche Gespräche geteilt werden.

Im Folgenden finden Sie keine festen Regeln, sondern lediglich Hilfsmittel für das Urteilsvermögen unserer Community. Verwenden Sie diese Richtlinien, um dies zu einem sauberen, gut beleuchteten Ort für einen zivilisierten öffentlichen Diskurs zu machen.

### [*Best Practices für die Aufrechterhaltung einer starken Community*](#best-practices-for-maintaining-a-strong-community) ###

Der Hauptzweck der GitHub-Community ist die Zusammenarbeit an Softwareprojekten. Wir engagieren uns für die Aufrechterhaltung einer Community, in der Benutzer sich frei äußern und die Ideen der anderen sowohl technisch als auch anderweitig herausfordern können. Gleichzeitig ist es wichtig, dass die Benutzer respektvoll bleiben und anderen Raum geben, sich offen einzubringen. Um sowohl ein sicheres als auch produktives Umfeld zu fördern, ermutigen wir unsere Community-Mitglieder, sich diese Richtlinien anzusehen, um sich darüber zu informieren, wie sie auf unserer Plattform interagieren. Nachfolgend finden Sie einige Vorschläge für erfolgreiche Interaktionen als geschätztes Mitglied der GitHub-Community.

* Engagieren Sie sich mit Rücksicht und Respekt.

  * **Freundlich und aufgeschlossen sein**. Jeden Tag treten unserer Community neue Benutzer bei. Einige sind etablierte Entwickler, während andere gerade erst anfangen. Seien Sie offen für andere Ideen und Erfahrungsstufen. Schaffen Sie Platz für andere Meinungen als Ihre eigenen und heißen Sie neue Mitarbeiter und solche, die gerade erst anfangen, willkommen.

  * **Respektvoll sein**. Die Arbeit in einer kollaborativen Umgebung bedeutet, dass es zu Meinungsverschiedenheiten kommen kann. Aber denken Sie daran, Ideen zu kritisieren, nicht Menschen. Teilen Sie nachdenkliche, konstruktive Kritik und seien Sie höflich zu denen, mit denen Sie interagieren. Wenn Sie nicht respektvoll miteinander umgehen können, sollten Sie einen Schritt zurücktreten oder einige unserer Moderationstools verwenden, um eine angespannte Situation zu deeskalieren.

  * **Einfühlsam sein**. GitHub ist eine globale Community, zu der Menschen mit unterschiedlichsten Hintergründen und Perspektiven gehören. Einige davon unterscheiden sich womöglich von Ihren eigenen Ansichten. Versuchen Sie, sich in andere hineinzuversetzen und ihre Gefühle zu verstehen, bevor Sie sie ansprechen. Tun Sie Ihr Bestes, um GitHub zu einer Community zu machen, in der sich andere sicher fühlen, Beiträge zu leisten, an Diskussionen teilzunehmen und verschiedene Ideen auszutauschen.

* Tragen Sie positiv und konstruktiv bei.

  * **Die Diskussion verbessern.** Helfen Sie uns, dies zu einem großartigen Ort für Diskussionen zu machen, indem Sie immer daran arbeiten, die Diskussion in irgendeiner Weise zu verbessern, wie klein sie auch sein mag. Wenn Sie nicht sicher sind, ob Ihr Beitrag zur Konversation beiträgt, überlegen Sie, was Sie sagen möchten, und versuchen Sie es später erneut.

    Die hier diskutierten Themen sind uns wichtig, und wir möchten, dass Sie so tun, als ob sie auch für Sie wichtig wären. Seien Sie respektvoll gegenüber den Themen und den Leuten, die darüber diskutieren, auch wenn Sie mit einigen Aussagen nicht einverstanden sind.

  * **Klare Aussagen machen und beim Thema bleiben.** Die GitHub-Community dient der Zusammenarbeit, dem Austausch von Ideen und der gegenseitigen Unterstützung bei der Erledigung von Aufgaben. Off-Topic-Kommentare lenken (manchmal willkommen, aber normalerweise nicht) davon ab, die Arbeit zu erledigen und produktiv zu sein. Beim Thema zu bleiben hilft, positive und produktive Diskussionen zu führen.

    Dies gilt auch für das Teilen von Links. Alle in Diskussionen der GitHub-Community geteilten Links sollten mit der Absicht geteilt werden, relevante und angemessene Informationen bereitzustellen. Links sollten nicht gepostet werden, um einfach den Verkehr oder die Aufmerksamkeit auf eine Website zu lenken. Links sollten immer von einer vollständigen Erläuterung des Inhalts und Zwecks des Links begleitet werden. Das Posten von Links, insbesondere unaufgefordert, ohne relevanten und wertvollen Kontext, kann als Werbung erscheinen oder noch böswilligeren Zwecken dienen.

  * **Achtsam teilen.** Wenn Sie andere bitten, Ihnen Feedback zu geben oder an einem Projekt mitzuarbeiten, geben Sie nur wertvolle und relevante Ressourcen weiter, um Kontext bereitzustellen. Posten Sie keine Links, die für die Diskussion keinen zusätzlichen Nutzen darstellen, und posten Sie in den Threads anderer Benutzer keine unaufgeforderten Links zu Ihren eigenen Projekten oder Websites.

    Geben Sie außerdem keine vertraulichen Informationen weiter. Dazu gehört auch Ihre eigene E-Mail-Adresse. Wir gestatten die Weitergabe solcher Informationen in der GitHub-Community nicht, da dies Sicherheits- und Datenschutzrisiken für den Verfasser sowie andere Benutzer darstellen kann. Wenn Sie andere GitHub-Benutzer einladen möchten, an einem Projekt mitzuarbeiten oder mit Ihnen zusammenzuarbeiten, teilen Sie einen Link zu dem Repository, in dem sich das betreffende Projekt befindet. Indem Sie den Link zu Ihrem Projektrepository teilen – mit einigen Informationen darüber, was Ihr Projekt ist und welche Art von Hilfe oder Feedback Sie suchen – können Sie andere einladen, mit Ihnen über Issues oder Pull Requests zusammenzuarbeiten, ohne Ihre privaten Informationen teilen zu müssen. Sie können Ihrem Projekt-Repository auch andere als externe Mitarbeiter hinzufügen, um ihnen spezielle Berechtigungen zu erteilen, damit sie Sie bei der Entwicklung Ihres Projekts unterstützen.

  * **Für Ordnung sorgen.** Bemühen Sie sich, die Dinge an den richtigen Ort zu bringen, damit wir mehr Zeit für Diskussionen und weniger Zeit für das Aufräumen haben. So:

    * Beginnen Sie keine Diskussion in der falschen Kategorie.
    * Veröffentlichen Sie nicht in mehreren Diskussion denselben Beitrag.
    * Posten Sie keine inhaltslosen Antworten.
    * „Bump“ Posts nicht, es sei denn, Sie haben neue und relevante Informationen zu teilen.
    * Lenken Sie eine Diskussion nicht in eine andere Richtung, indem Sie sie mittendrin ändern.

    Anstatt „+1“ oder „Einverstanden“ zu posten, verwenden Sie die Zustimmungsschaltfläche. Anstatt eine vorhandene Diskussion in eine komplett andere Richtung zu lenken, eröffnen Sie eine neue Diskussion.

* Sei vertrauenswürdig.

  * **Stets ehrlich sein.** Geben Sie nicht wissentlich falsche Informationen weiter, und führen Sie andere Teilnehmer der GitHub-Community nicht absichtlich in die Irre. Wenn Sie die Antwort auf die Frage einer Person nicht kennen, aber dennoch helfen möchten, können Sie stattdessen versuchen, der Person bei der Recherche zu helfen oder Ressourcen zu finden. GitHub-Mitarbeiter sind auch in der GitHub-Community aktiv. Wenn Sie sich also bei einer Antwort nicht sicher sind, kann Ihnen wahrscheinlich ein Moderator helfen.

### [*Was nicht zulässig ist*](#what-is-not-allowed) ###

Die [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) von GitHub, die Bestandteil der [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) von GitHub sind, bilden die Grundlage dessen, was auf GitHub nicht zulässig ist. Da sich die GitHub-Community auf GitHub.com befindet, gelten diese Bestimmungen und Beschränkungen für die GitHub-Community. Dazu zählen auch die folgenden Beschränkungen:

* **Personen, die unter 13 Jahre alt sind.** Wenn Sie unter 13 Jahre alt sind, sind Sie nicht berechtigt, ein Konto auf GitHub zu führen. GitHub sammelt wissentlich keine Informationen aus unseren Inhalten und richtet sich nicht speziell an Kinder unter 13 Jahren. Wenn wir erfahren oder Grund zu der Annahme haben, dass Sie ein Benutzer unter 13 Jahren sind, müssen wir Ihr Konto auf GitHub.com leider schließen. Wir möchten Sie nicht davon abhalten, Programmieren zu lernen, aber das sind die Regeln. Bitte lesen Sie sich zu Informationen zur Kontokündigung unsere [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) durch.

* **Erstellung eines neuen Kontos nach Kontobeschränkung.** In den [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) von GitHub heißt es: „Eine natürliche oder juristische Person darf nicht mehr als ein kostenloses Konto unterhalten.“ Zusätzliche kostenlose Konten, die erstellt wurden, um sich auf GitHub nach gekennzeichneten oder gesperrten Konten zu erkundigen, werden entfernt.

* **Sonstiges Verhalten, das in einem beruflichen Umfeld begründetermaßen als unangemessen angesehen werden könnte.** Die GitHub-Community ist ein professionelles Umfeld und sollte auch so behandelt werden.

* **Verstoß gegen die Nutzungsbedingungen.** Wenn Ihr GitHub.com-Konto als Verstoß gegen die [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) identifiziert wird, müssen wir Ihr Konto schließen.

### [*Angemessene Nutzung von KI-generierten Inhalten*](#reasonable-use-of-ai-generated-content) ###

Wir lieben es, mit neuen Technologien zu experimentieren, und besonders angetan sind wir von [GitHub Copilot](https://github.com/features/copilot). Aber wie bei allen neuen Technologien müssen sich viele von uns erst noch daran gewöhnen, generative KI-Tools so effektiv wie möglich einzusetzen. Im Folgenden finden Sie wichtige Leitlinien, die Sie beim Einsatz generativer KI zur Beantwortung von Fragen in der Community beachten sollten:

* Übernehmen Sie die persönliche Verantwortung für alles, was Sie veröffentlichen.
* Lesen und überarbeiten Sie den Inhalt, bevor Sie ihn veröffentlichen; verwenden Sie Ihre eigene authentische Stimme.
* Nutzen Sie Ihr Fachwissen als Entwickler, um zu überprüfen, ob die Antwort funktioniert und sinnvoll ist.
* Posten Sie nicht einfach wortwörtlich KI-generierte Inhalte, um Ihren Ruf zu verbessern oder einen falschen Eindruck von Produktkompetenz zu vermitteln.
* KI-Tools antworten oft in einem autoritären Tonfall, der sich wie der eines Supportspezialisten anhört. Achten Sie darauf, dass Sie [andere Benutzer nicht zu der Annahme verleiten](/de/site-policy/acceptable-use-policies/github-impersonation), dass sie durch diesen autoritären Ton eine offizielle Antwort von GitHub erhalten.

Darüber hinaus gelten auch hier alle im vorherigen Abschnitt ([Bewährte Praktiken zur Erhaltung einer starken Community](/de/site-policy/github-terms/github-community-code-of-conduct#best-practices-for-maintaining-a-strong-community)) aufgeführten Leitlinien.

Die Gemeinschaft ist dazu da, dass die Benutzer durch authentische Reputationen Vertrauen aufbauen. Die Nichteinhaltung dieser Leitlinien kann in einigen Fällen einen Verstoß gegen den Verhaltenskodex darstellen. Weitere Informationen finden Sie im [Abschnitt „Durchsetzung“](#enforcement) weiter unten.

[Durchsetzung](#enforcement)
----------

### [*Was Teilnehmer der GitHub-Community tun können*](#what-github-community-participants-can-do) ###

* **Wenn Sie ein Problem sehen, melden Sie es.** Moderatoren haben besondere Befugnisse; sie sind für diese GitHub-Community verantwortlich. Aber du auch. Mit Ihrer Hilfe können die Moderatoren nicht nur Hausmeister oder Polizisten sein, sondern wirkliche Unterstützer der Community.

  Wenn Sie schlechtes Verhalten sehen, antworten Sie nicht. Es ermutigt das schlechte Verhalten, indem es es anerkennt, verbraucht Ihre Energie und verschwendet die Zeit aller. Sie können störende Benutzer oder Inhalte an GitHub melden. Weitere Informationen findest du unter [Missbrauch oder Spam melden](/de/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam).

### [Unsere Pflichten](#our-responsibilities) ###

Es gibt eine Vielzahl von Maßnahmen, die wir als Reaktion auf unangemessenes Verhalten oder unangemessene Inhalte ergreifen können. Dies hängt in der Regel von den genauen Umständen des Einzelfalls ab. Wir erkennen an, dass Menschen manchmal aus einer Reihe von Gründen unangemessene Dinge sagen oder tun. Vielleicht war ihnen nicht klar, wie ihre Worte wahrgenommen werden würden. Oder vielleicht lassen sie einfach ihre Emotionen über sich ergehen. Natürlich gibt es manchmal Leute, die einfach nur Spam versenden oder Ärger machen wollen.

Jeder Fall erfordert einen anderen Ansatz, und wir versuchen, unsere Reaktion auf die Erfordernisse der jeweiligen Situation abzustimmen. Wir prüfen jede Situation im Einzelfall. In jedem Fall werden wir ein vielfältiges Team den Inhalt und die umgebenden Fakten untersuchen und angemessen reagieren lassen, wobei dieser Verhaltenskodex als Richtschnur für unsere Entscheidung dient.

Zu den Maßnahmen, die wir als Reaktion auf eine Meldung oder eine Missbrauchsmeldung ergreifen können, gehören unter anderem:

* Entfernen von Inhalten
* Inhaltsblockierung
* Sperrung des GitHub-Kontos
* Beendigung des GitHub-Kontos

Moderatoren der GitHub-Community, die den Verhaltenskodex nicht angemessen befolgen oder durchsetzen, müssen mit vorübergehenden oder dauerhaften Konsequenzen rechnen, die von anderen Mitgliedern der GitHub-Community-Leitung festgelegt werden.

[Kontaktaufnahme mit GitHub-Mitarbeitern](#contacting-github-staff)
----------

Wenn Sie aus irgendeinem Grund Beschäftigte von GitHub, die Community-Manager, Administratoren oder Moderatoren dieses Forums privat kontaktieren möchten, können Sie den GitHub-Support über das [GitHub-Support-Portal](https://support.github.com/) kontaktieren. Es wird dringend davon abgeraten, Beschäftigte von GitHub über unerbetene Erwähnungen oder Pings oder über andere Kanäle als die GitHub-Community oder das Support-Kontaktformular zu kontaktieren. Dies kann als Verstoß gegen unser Verbot der Belästigung angesehen werden.

Arbeiten wir gemeinsam daran, die GitHub-Community zu einem Ort zu machen, an dem sich die Menschen sicher fühlen und an dem ihnen und ihrem Engagement Respekt entgegengebracht wird.

[Rechtliche Hinweise](#legal-notices)
----------

Ja, Juristensprache ist langweilig, aber wir müssen uns – und damit auch Sie und Ihre Daten – vor unfreundlichen Leuten schützen. Wir verfügen über [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service), die unsere [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) sowie unsere [Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) umfassen. Darin werden Ihre (und unsere) Verhaltensweisen im Zusammenhang mit Inhalten, Datenschutz und Gesetzen beschrieben. Um diesen Dienst nutzen zu können, müssen Sie sich verpflichten, unsere [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service), die [Richtlinien zur akzeptablen Nutzung von GitHub](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) und die [Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement) einzuhalten.

Durch diesen Verhaltenskodex werden unsere [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service), die unsere [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) umfassen, nicht geändert. Der Kodex ist nicht als vollständige Liste zu verstehen. GitHub behält sich vor, im Rahmen der [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) bei Aktivitäten, die gegen diese Richtlinien verstoßen, nach eigenem Ermessen Inhalte oder Konten zu entfernen oder einzuschränken, unter anderem wenn sie rechtswidrig, beleidigend, bedrohlich, verleumderisch, diffamierend, pornografisch, obszön oder anderweitig anstößig sind oder das geistige Eigentum einer Partei oder unsere Nutzungsbedingungen verletzen. Dieser Verhaltenskodex beschreibt, wann wir von diesem Ermessen Gebrauch machen.

### [Aufbewahrung und Löschung von Daten](#data-retention-and-deletion-of-data) ###

Wenn Sie GitHub-Benutzer sind, können Sie auf Ihre grundlegenden Benutzerprofilinformationen zugreifen, sie aktualisieren, ändern oder löschen, indem Sie Ihr [Benutzerprofil bearbeiten](https://github.com/settings/profile) oder den GitHub-Support über das [GitHub-Support-Portal](https://support.github.com/) kontaktieren. Wir speichern und verwenden Ihre Informationen nach Bedarf, um unseren gesetzlichen Verpflichtungen nachzukommen, Streitigkeiten beizulegen und unsere Vereinbarungen durchzusetzen, aber sofern keine gesetzlichen Anforderungen bestehen, werden wir Ihr vollständiges Profil (innerhalb des angemessenen Rahmens) innerhalb von 90 Tagen nach Ihrer Anfrage löschen. Weitere Informationen finden Sie in der [GitHub-Datenschutzerklärung](/de/site-policy/privacy-policies/github-general-privacy-statement).
