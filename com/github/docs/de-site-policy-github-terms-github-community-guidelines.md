GitHub-Community-Richtlinien - GitHub Dokumente(function(){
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
4. GitHub-Community-Richtlinien

[Site policy](/de/site-policy)
----------

In diesem Artikel

GitHub-Community-Richtlinien
==========

Markdown kopieren

Markdown kopierenVerwendung mit jedem LLM[Als Markdown anzeigen (wird auf der neuen Registerkarte geöffnet)Seite in einer anderen Registerkarte öffnen](/api/article/body?pathname=/de/site-policy/github-terms/github-community-guidelines)[Fragen Sie Copilot (wird auf der neuen Registerkarte geöffnet)Direkt in Copilot Chat öffnen](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fde%2Fsite-policy%2Fgithub-terms%2Fgithub-community-guidelines.md)

In diesem Artikel
----------

* [Pflege einer starken Gemeinschaft](#maintaining-a-strong-community)

* [Was ist, wenn dich etwas oder jemand beleidigt?](#what-if-something-or-someone-offends-you)

* [Was passiert, wenn jemand gegen die Richtlinien von GitHub verstößt?](#what-happens-if-someone-violates-githubs-policies)

* [Berufung und Wiedereinstellung](#appeal-and-reinstatement)

* [Rechtliche Hinweise](#legal-notices)

Millionen von Entwicklern auf der ganzen Welt hosten Millionen von Projekten – sowohl Open als auch Closed Source – auf GitHub. Wir haben das Glück, jeden Tag eine Rolle bei der Ermöglichung der Zusammenarbeit in der Entwickler-Community spielen zu können, eine Verantwortung, die wir nicht auf die leichte Schulter nehmen. Gemeinsam haben wir alle die aufregende Gelegenheit, dies zu einer Community zu machen, auf die wir stolz sein können.

Unsere vielfältige Benutzerbasis bringt unterschiedliche Perspektiven, Ideen und Erfahrungen mit und reicht von Leuten, die letzte Woche ihr erstes „Hallo Welt“-Projekt erstellt haben, bis zu den bekanntesten Softwareentwicklern der Welt. Wir sind bestrebt, GitHub zu einer Umgebung zu machen, die all die verschiedenen Stimmen und Perspektiven unserer Community willkommen heißt und gleichzeitig einen sicheren Ort für Entwickler bietet, an dem sie ihre beste Arbeit leisten können.

Indem wir darlegen, wie wir uns eine [sichere, freundliche und produktive Gemeinschaft](https://opensource.guide/building-community/) bei GitHub vorstellen, hoffen wir, Ihnen zu verdeutlichen, wie Sie auf unserer Plattform unter Einhaltung unserer [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) und der [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) am besten interagieren und zusammenarbeiten können.

Wir ermutigen unsere Community-Mitglieder, Erwartungen klar zu kommunizieren, ihre Projekte nach Möglichkeit zu [moderieren](#what-if-something-or-someone-offends-you) und Inhalte zu [melden](https://github.com/contact/report-abuse), die unter Umständen gegen unsere [Richtlinien](/de/site-policy/github-terms/github-terms-of-service) verstoßen. GitHub-Mitarbeiter untersuchen alle Missbrauchsmeldungen und können öffentliche Inhalte auf unserer Website moderieren, die unserer Meinung nach gegen unsere Nutzungsbedingungen verstoßen.

[Pflege einer starken Gemeinschaft](#maintaining-a-strong-community)
----------

Der Hauptzweck der GitHub-Community ist die Zusammenarbeit an Softwareprojekten. Wir engagieren uns für die Aufrechterhaltung einer Community, in der Benutzer sich frei äußern und die Ideen der anderen sowohl technisch als auch anderweitig herausfordern können. Gleichzeitig ist es wichtig, dass die Benutzer respektvoll bleiben und anderen Raum geben, sich offen einzubringen. Um sowohl ein sicheres als auch produktives Umfeld zu fördern, ermutigen wir unsere Community-Mitglieder, sich diese Richtlinien anzusehen, um sich darüber zu informieren, wie sie auf unserer Plattform interagieren. Nachfolgend finden Sie einige Vorschläge für erfolgreiche Interaktionen als geschätztes Mitglied der GitHub-Community.

* **Freundlich und aufgeschlossen sein**. Jeden Tag treten unserer Community neue Nutzer bei. Einige sind etablierte Entwickler, während andere gerade erst anfangen. Seien Sie offen für andere Ideen und Erfahrungsstufen. Schaffen Sie Platz für andere Meinungen als Ihre eigenen und heißen Sie neue Mitarbeiter und solche, die gerade erst anfangen, willkommen.

* **Respektvoll sein**. Die Arbeit in einer kollaborativen Umgebung bedeutet, dass es zu Meinungsverschiedenheiten kommen kann. Aber denken Sie daran, Ideen zu kritisieren, nicht Menschen. Teilen Sie nachdenkliche, konstruktive Kritik und seien Sie höflich zu denen, mit denen Sie interagieren. Wenn Sie nicht respektvoll miteinander umgehen können, sollten Sie einen Schritt zurücktreten oder einige unserer Moderationstools verwenden, um eine angespannte Situation zu deeskalieren.

* **Einfühlsam sein**. GitHub ist eine globale Community, zu der Menschen mit unterschiedlichsten Hintergründen und Perspektiven gehören. Einige davon unterscheiden sich womöglich von Ihren eigenen Ansichten. Versuchen Sie, sich in andere hineinzuversetzen und ihre Gefühle zu verstehen, bevor Sie sie ansprechen. Tun Sie Ihr Bestes, um GitHub zu einer Community zu machen, in der sich andere sicher fühlen, Beiträge zu leisten, an Diskussionen teilzunehmen und verschiedene Ideen auszutauschen.

[Was ist, wenn dich etwas oder jemand beleidigt?](#what-if-something-or-someone-offends-you)
----------

Während einige Meinungsverschiedenheiten durch direkte, respektvolle Kommunikation zwischen Community-Mitgliedern gelöst werden können, verstehen wir, dass dies nicht immer der Fall ist. Wir empfehlen unserer Community, den GitHub-Support über das [GitHub-Support-Portal](https://support.github.com/) zu kontaktieren, wenn sie glauben, dass Inhalte oder Aktivitäten, die sie festgestellt haben, gegen unsere Richtlinien verstoßen. Wenn Sie jedoch auf etwas oder jemanden auf der Website stoßen, das Sie anstößig finden, gibt es hier einige Möglichkeiten, wie GitHub es Ihnen ermöglicht, Maßnahmen zu ergreifen:

* **Erwartungen kommunizieren**. Betreuer können Community-spezifische Richtlinien festlegen, um Nutzern zu verdeutlichen, wie sie mit ihren Projekten interagieren, z. B. in der README eines Repositories, der [CONTRIBUTING-Datei](/de/communities/setting-up-your-project-for-healthy-contributions/setting-guidelines-for-repository-contributors) oder in einem [eigenen Verhaltenskodex](/de/communities/setting-up-your-project-for-healthy-contributions/adding-a-code-of-conduct-to-your-project). Weitere Informationen zum Aufbau von Communitys finden Sie auf der Seite [Communitys](/de/communities).

* **Kommentare moderieren**. Nutzer mit [Schreibzugriffsrechten](/de/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization) für ein Repository können [Kommentare zu Commits, Pull-Requests und Issues bearbeiten, löschen oder ausblenden](/de/communities/moderating-comments-and-conversations/managing-disruptive-comments). Jeder mit Lesezugriff auf ein Repository kann den Bearbeitungsverlauf eines Kommentars anzeigen. Kommentarautoren und Personen mit Schreibzugriff auf ein Repository können ebenfalls vertrauliche Informationen aus dem [Bearbeitungsverlauf eines Kommentars](/de/communities/moderating-comments-and-conversations/tracking-changes-in-a-comment) löschen. Das Moderieren Ihrer Projekte wirkt vielleicht wie eine enorme Aufgabe, wenn es viel Aktivität gibt, aber Sie können [Mitwirkende hinzufügen](/de/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository#collaborator-access-for-a-repository-owned-by-a-personal-account), die Sie bei der Verwaltung Ihrer Community unterstützen.

* **Konversationen sperren** . Wenn eine Diskussion in einem Issue, einer Pull-Anfrage oder einem Commit außer Kontrolle gerät, vom Thema abweicht oder gegen den Verhaltenskodex Ihres Projekts oder die Richtlinien von GitHub verstößt, können Eigentümer, Mitwirkende und alle anderen mit Schreibzugriff eine temporäre oder permanente Sperre für die Konversation verhängen. Weitere Informationen findest du unter [Unterhaltungen sperren](/de/communities/moderating-comments-and-conversations/locking-conversations).

* **Nutzer sperren** . Wenn Sie auf einen bestimmten Nutzer stoßen, mit dem Sie lieber nicht interagieren möchten, können Sie [den Nutzer für Ihr persönliches Konto sperren](/de/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-personal-account) oder [für Ihre Organisation sperren](/de/communities/maintaining-your-safety-on-github/blocking-a-user-from-your-organization).

* **Interaktionen einschränken**. Wenn Ihr öffentliches Projekt unerwünschte Aufmerksamkeit erregt, getrollt, gespammt oder anderweitig gestört wird, haben Sie die Möglichkeit, [vorübergehende Interaktionsgrenzen](/de/communities/moderating-comments-and-conversations/limiting-interactions-in-your-repository) festzulegen, um bestimmte Nutzer daran zu hindern, mit Ihrem Repository zu interagieren. Sie können sogar [Code-Review-Grenzen](https://github.blog/2021-11-01-github-keeps-getting-better-for-open-source-maintainers/#preventing-drive-by-pull-request-approvals-and-requested-changes) festzulegen, um qualitativ hochwertige Beiträge zu Ihren Projekten zu gewährleisten.

Obwohl wir uns leidenschaftlich dafür einsetzen, Betreuern die Möglichkeit zu geben, ihre eigenen Projekte zu moderieren, kontaktieren Sie uns bitte unter uns über das [GitHub Supportportal](https://support.github.com), wenn Sie zusätzliche Unterstützung bei der Bewältigung einer Situation benötigen.

[Was passiert, wenn jemand gegen die Richtlinien von GitHub verstößt?](#what-happens-if-someone-violates-githubs-policies)
----------

Wir verlassen uns auf Berichte aus der Community sowie auf proaktive Erkennung, um sicherzustellen, dass GitHub eine sichere, einladende und produktive Plattform für Softwareentwickler ist. Es gibt eine Vielzahl von Faktoren, die wir berücksichtigen, wenn wir auf Verhaltensweisen oder Inhalte aufmerksam werden, die nicht den Richtlinien von GitHub entsprechen. Unser Ansatz zur Richtliniendurchsetzung und Inhaltsmoderation priorisiert jedoch unsere Vision, das Zuhause für alle Entwickler zu sein. Das heisst:

* Wir optimieren für die Code-Zusammenarbeit. Wir erkennen an, dass Code mehrere Verwendungszwecke haben kann, und wir unterscheiden zwischen der Verwendung des Codes auf der Plattform und anderen möglichen Verwendungszwecken. Wir denken auch darüber nach, wie sich unsere Durchsetzungsmaßnahmen auf ein möglicherweise kompliziertes Netz von Abhängigkeiten über die Plattform hinweg auswirken können, und zielen darauf ab, so wenig legitime Inhalte wie möglich einzuschränken.

* Wir verfolgen bei der Inhaltsmoderation einen menschenzentrierten Ansatz und passen unsere Antworten an die Bedürfnisse einer bestimmten Situation an. Unser globales Team untersucht die Berichte, die wir erhalten, von Fall zu Fall – unter Berücksichtigung des Kontexts und der umgebenden Fakten – bevor es Maßnahmen ergreift. Dies könnte die Berücksichtigung potenziell anstößiger Inhalte umfassen, die auf eine Weise gepostet werden, die ohne Kontext ist oder es anderen Benutzern leicht macht, sie während der Verwendung von GitHub unwissentlich anzuzeigen oder damit zu interagieren. In diesen Fällen bevorzugen wir möglicherweise eine Moderation, um unsere Community zu schützen.

* Unsere Entscheidungen basieren auf unserer Grundüberzeugung, dass der Dienst an einer vernetzten Gemeinschaft und die Förderung des menschlichen Fortschritts durch die Zusammenarbeit von Entwicklern ein Engagement für Vielfalt, Inklusion und Zugehörigkeit erfordern.

Wenn wir entschieden haben, dass eine Moderationsmaßnahme gerechtfertigt ist, sind dies einige der Möglichkeiten, wie wir reagieren können:

* Entfernen des anstößigen Inhalts
* Blockieren oder Deaktivieren des anstößigen Inhalts
* Herabstufung der Sichtbarkeit des anstößigen Inhalts
* Ausblenden eines Benutzerkontos oder einer Organisation vor der Öffentlichkeit
* Sperren eines Benutzerkontos oder einer Organisation

[Berufung und Wiedereinstellung](#appeal-and-reinstatement)
----------

Wenn Ihre Inhalte oder Ihr Konto deaktiviert oder eingeschränkt wurden und Sie die Wiederherstellung beantragen oder Einspruch einlegen möchten, finden Sie auf unserer [Einspruchs- und Wiederherstellungsseite](/de/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) Informationen über die Vorgehensweise. Nutzen Sie unser [Einspruchs- und Wiederherstellungsformular](https://support.github.com/contact/reinstatement), um eine entsprechende Anfrage zu stellen.

[Rechtliche Hinweise](#legal-notices)
----------

Wir stellen diese Community-Richtlinien der Allgemeinheit zur Verfügung, damit jeder sie unter den Bedingungen von [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) verwenden, wiederverwenden, anpassen kann usw.

Dies sind lediglich Richtlinien; sie stellen keine Änderung unserer [Nutzungsbedingungen](/de/site-policy/github-terms/github-terms-of-service) dar und sind nicht als vollständige Liste zu verstehen. Im Rahmen dieser Bedingungen behält sich GitHub vor, bei Aktivitäten, die gegen unsere [Richtlinien zur akzeptablen Nutzung](/de/site-policy/acceptable-use-policies/github-acceptable-use-policies) verstoßen, nach eigenem Ermessen Inhalte zu entfernen oder Konten zu kündigen. Diese Richtlinien beschreiben, wann wir von diesem Ermessen Gebrauch machen.
