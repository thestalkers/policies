GitHub Bug 赏金计划法律安全港 - GitHub 文档(function(){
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

折叠边栏

展开侧边栏

1. [主](/zh)
2. [站点政策](/zh/site-policy)
3. [安全政策](/zh/site-policy/security-policies)
4. GitHub Bug 赏金计划法律安全港

[Site policy](/zh/site-policy)
----------

在本文中

GitHub Bug 赏金计划法律安全港
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/security-policies/github-bug-bounty-program-legal-safe-harbor)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fsecurity-policies%2Fgithub-bug-bounty-program-legal-safe-harbor.md)

在本文中
----------

* [概述](#summary)

* [1.安全港条款](#1-safe-harbor-terms)

* [2.第三方安全港](#2-third-party-safe-harbor)

* [3.其他网站政策的有限豁免](#3-limited-waiver-of-other-site-policies)

[概述](#summary)
----------

1. 我们希望您通过我们的 Bug 赏金计划协调披露，与此同时，我们不希望研究人员因为他们善意地试图遵守我们的 Bug 赏金政策而担心法律后果。 我们不能约束任何第三方，所以不要认为这种保护将延伸到任何第三方。 如有疑问，请在采取任何您认为\_可能\_超出我们政策范围的具体行动之前咨询我们。
2. 由于识别信息和非识别信息都可能使研究人员面临风险，我们限制了与第三方共享的信息。 我们可能向受影响的第三方提供来自您的报告的非识别的实质性信息，但前提是向您发送通知并收到第三方不会对您采取法律行动的承诺。 如果您给予书面许可，我们将仅与第三方共享识别信息（姓名、电子邮件地址、电话号码等）。
3. 如果您在 Bug 赏金计划下进行的安全研究违反了我们站点政策中的某些限制条款，安全港条款允许有限的豁免。

[1.安全港条款](#1-safe-harbor-terms)
----------

为鼓励研究和协调一致的安全漏洞披露，我们不会采取民事或刑事行动，也不会因对本政策的意外或善意违反而通知执法部门。 我们认为，根据《计算机欺诈与滥用法案》、DMCA 和其他适用的计算机使用法律（如《加州刑法典》第 502(c) 条），根据本政策开展的安全研究和漏洞披露活动应获得“授权”。 我们放弃由于您规避我们用于保护本 Bug 赏金计划范围内的应用程序的技术措施而对您执行任何潜在的 DMCA 索赔。

请理解，如果您的安全研究涉及第三方（非我方）的网络、系统、信息、应用程序、产品或服务，我们无法约束该第三方，他们可能会采取法律行动或发出执法通知。 我们不能也不会以其他实体的名义授权安全研究，也不能以任何方式提供保护、赔偿或以其他方式保护您免受由您的行为引发的任何第三方行为。

我们期望您一如既往地遵守适用于您的所有法律，并且不要破坏或泄露任何超出本 Bug 赏金计划许可范围的数据。

在从事可能不符合本政策或本政策未涉及的行为之前，请与我们联系。 我们保留自行决定违反本政策的行为是偶然还是出于善意的权利，在采取任何行动之前主动联系我们是影响该决定的一个重要因素。 如有疑问，请事先联系我们！

[2.第三方安全港](#2-third-party-safe-harbor)
----------

如果您通过我们的 Bug 赏金计划提交了影响第三方服务的报告，我们将限制与任何受影响的第三方共享的内容。 我们可能与受影响的第三方分享您的报告中的非识别内容，但前提是我们通知您我们打算这样做并获得第三方的书面承诺，承诺他们不会对您采取法律行动或就您的报告主动与执法部门联系。 未经您的书面许可，我们不会与任何受影响的第三方共享您的识别信息。

请注意，我们不能以第三方的名义授权范围外的测试，此类测试超出了我们的政策范围。 请参阅第三方的 Bug 赏金政策（如果他们有），或者在对第三方或他们的服务进行任何测试之前，直接或通过法律代表与第三方联系。 这不是，也不应该被理解为，我们保护、赔偿您或以其他方式保护您免受由您的行为引发的任何第三方行为的任何协议。

即便如此，如果由于您参与此 Bug 赏金计划，第三方对您发起法律行动（包括执法），而您完全符合我们的 Bug 赏金政策（即没有故意或恶意的违规行为），我们将采取措施，让第三方知道您的行动是依照本政策进行的。 虽然我们认为提交的报告是机密文件和可能的特殊文件，而且在大多数情况下会被保护以免于被迫披露，但请注意，法院可以不顾我们的反对，命令我们与第三方共享信息。

[3.其他网站政策的有限豁免](#3-limited-waiver-of-other-site-policies)
----------

如果您的安全研究活动不符合我们[相关站点政策](/zh/site-policy)中的某些限制条款，但符合我们的 Bug 赏金计划的条款，我们将放弃这些限制，以允许您在此 Bug 赏金计划下进行安全研究。 同上所述，如有疑问，请事先联系我们！
