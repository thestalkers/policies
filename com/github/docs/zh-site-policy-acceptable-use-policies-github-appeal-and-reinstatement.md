GitHub 申诉和恢复 - GitHub 文档(function(){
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
3. [可接受使用政策](/zh/site-policy/acceptable-use-policies)
4. GitHub 申诉和恢复

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 申诉和恢复
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-appeal-and-reinstatement.md)

在本文中
----------

* [申诉和恢复](#appeal-and-reinstatement)

* [什么是申诉和恢复？](#what-are-appeals-and-reinstatements)

* [运作方式](#how-this-works)

* [透明度](#transparency)

[申诉和恢复](#appeal-and-reinstatement)
----------

虽然 GitHub 和 npm 社区中个人之间的大部分互动都遵守我们的《可接受使用政策》、《社区指南》和《开源条款》，但违反这些政策与条款的行为有时确实会发生。 当发生违规行为时，GitHub 工作人员可能需要采取强制措施来解决。 然而，我们明白，有时我们可能会理解错误。 在某些情况下，可能有依据来撤销 GitHub 工作人员采取（或不采取）的审核措施。 为了确保我们的策略和成果得到公平应用，GitHub 提供了一个内部投诉处理流程，用户可以提交恢复请求或提供其他信息来对审核决定提出申诉。

[什么是申诉和恢复？](#what-are-appeals-and-reinstatements)
----------

申诉和恢复都可能与阻止内容发布或禁用、限制对内容或帐户的访问的决定有关，包括是否决定：

* 移除、禁用对内容的访问权限，或限制内容的可见性
* 暂停或终止对帐户的访问权限
* 暂停或终止对整个或部分服务的访问权限
* 暂停、终止或以其他方式限制内容的盈利能力
* 阻止在 npm 上发布内容

“恢复”是用户希望重新获得对其帐户或内容的访问权限，愿意进行任何必要的更改以解决违规行为，并且同意今后不再违反我们的条款。

“申诉”是用户对违规行为提出争议，并可以提供其他信息以表明应该做出不同的决定。

[运作方式](#how-this-works)
----------

如果你希望申请恢复授权或对 GitHub 或 npm 上的执法行为提出申诉，请填写相应表格：

* [GitHub 申诉和恢复表](https://support.github.com/contact/reinstatement)
* [npm 申诉和恢复表](https://support.github.com/support/contact/product-selection/reinstatement-requests/npm-reinstatement-request)

如果无法登录 GitHub 帐户，请参见[无法登录](https://support.github.com/contact/cannot_sign_in)以联系 GitHub 支持。 验证邮箱后，可以访问申诉和恢复申请表。

在 GitHub 上，你可以在决定作出后的最多六个月内寻求恢复授权或对审核决定提出申诉。 GitHub 可以自行决定是否拒绝考虑在做出决定后超出六个月时间范围所提出的任何申请。

GitHub 工作人员将审查表单中提供的信息，以确定是否有足够的信息来保证恢复或批准申诉。

### [恢复](#reinstatements) ###

如果用户同意今后遵守我们的《可接受使用政策》，并已做出必要的更改来解决违规行为，我们可能会根据最初违规行为的情况和严重程度选择恢复其帐户或内容。

所有合法的恢复请求都将首先由 GitHub 工作人员进行审查，并回复所做决定。

### [申诉](#appeals) ###

如果用户想对决定提出异议，可以使用该表单来解释他们质疑决定的依据，并提供与涉嫌违规行为相关且他们认为应该导致不同决定的任何其他信息。

如果提供的信息表明应该得出不同的结论，我们也许能够批准申诉。 GitHub 将在申诉包含足够理由的情况下撤销或修改其决定，以确定 (i) 我们采取行动或不采取行动的决定是错误的；(ii) 内容或行为不违法，也不违反我们的条款：或者 (iii) 内容或行为值得采取比所采取措施更轻的行动。

所有关于申诉的决定都是人工做出的，而非由任何自动化手段做出。 如果处理申诉的 GitHub 工作人员审核者是做出初始决定的同一个人，并且该工作人员认为他们的初始结论是正确的（因此倾向于拒绝申诉），则另一名 GitHub 工作人员将独立审查该申诉。

所有合法申诉都会得到包含最终决定的回复。

[透明度](#transparency)
----------

我们在[透明度中心](https://transparencycenter.github.com/appeals/)中对申诉和恢复进行跟踪。

### [法律权利](#legal-rights) ###

如果你认为对申诉做出的最终决定仍然不正确，在某些情况下，根据当地法律，您可能有其他权利可允许你寻求对该决定的审查。 例如，如果您位于欧盟，则有可能根据[《数字服务法案》](https://eur-lex.europa.eu/eli/reg/2022/2065/oj#d1e2819-1-1)进入庭外争议解决程序。这一流程体现了 GitHub 对国际公认的人权（载于《联合国工商企业与人权指导准则》(United Nations Guiding Principles on Business and Human Rights, UNGP)）、隐私和言论自由的承诺。
