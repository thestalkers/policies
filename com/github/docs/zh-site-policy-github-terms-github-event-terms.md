GitHub 活动条款 - GitHub 文档(function(){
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
3. [GitHub 条款](/zh/site-policy/github-terms)
4. GitHub 活动条款

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 活动条款
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/github-terms/github-event-terms)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

在本文中
----------

* [1. 参与活动的基本要求 - 包括活动行为准则](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. 照片和视频](#2-pictures-and-videos)

* [3. 信息共享](#3-information-sharing)

* [4 .风险、责任和赔偿](#4-risk-liability-and-indemnity)

* [5. 终止](#5-termination)

* [6. 法律和审判地选择](#6-choice-of-law-and-venue)

* [7. 其他条款](#7-miscellaneous-terms)

响应邀请或参与 GitHub 活动，包括由 GitHub 组织的与 GitHub 活动相关的任何比赛或活动（统称为“活动”），即表示您已阅读、理解并同意以下 GitHub 活动条款（以下简称“活动条款”）。

[1. 参与活动的基本要求 - 包括活动行为准则](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

参与活动需要符合以下要求：

* 您拥有订立本活动条款的必要行为能力和授权；
* 您已阅读并理解本活动条款和[GitHub 服务条款](/zh/site-policy/github-terms/github-terms-of-service)；
* 您同意遵守[活动行为准则](/zh/site-policy/github-terms/github-event-code-of-conduct)；并且
* 如果在活动期间提供酒类，您已年满 21 周岁或超过活动举办地点的法定饮酒年龄。

如果被要求停止属于骚扰或被禁止的行为，您必须立即遵守。 如果您违反[活动行为准则](/zh/site-policy/github-terms/github-event-code-of-conduct)或本活动条款，活动组织者可采取其认为适当的任何措施，包括警告违规者或将其驱逐出活动，并且不予退款。 您必须始终遵守活动组织者的指示或要求。

[2. 照片和视频](#2-pictures-and-videos)
----------

GitHub 及其合作伙伴、代理人或承包商有时会在活动中拍摄照片和视频。 参与或出席活动，即表示您同意您可能会出现其中某些照片和视频中，并授权 GitHub 在活动期间以及活动结束后使用这些照片和视频。

此外，如果您在活动中拍摄任何照片或视频并将其提供给 GitHub，则表示您授权我们以同样的方式使用这些照片和视频，并表示出现在您照片和视频中的个人同意此类使用。

[3. 信息共享](#3-information-sharing)
----------

活动赞助商、参展商和其他第三方可能会直接在其展位、辅助活动或演示处要求您提供个人信息或其他信息。 向他们提供任何信息完全属于自愿和非强制性的，您应检查他们的隐私策略，以确定他们将如何处理您的个人信息，以及您是否愿意接受这种处理。

如果您在活动期间向赞助商、参展商或第三方提供信息，包括但不限于 (1) 响应邀请或参加由 GitHub 以外的第三方主办的会议或活动，(2) 在参展商展位或分组讨论会上出示扫描您的徽章，(3) 请求赞助商通过 githubuniverse.com 上的虚拟页面与您联系，或 (4) 输入由 GitHub 以外的第三方提供的摇奖、抽奖或推广活动，即表示您理解并同意您的信息将被提供给非 GitHub 实体，并且 GitHub 不对该公司使用或处理个人信息的方式负责。 您应检查他们的隐私策略，以确定他们将如何处理您的个人信息，以及您是否愿意接受这种处理。

活动赞助商和参展商必须遵守 GitHub 的隐私要求和所有适用法律，包括保护个人数据免受未经授权的使用、访问或披露。

[4 .风险、责任和赔偿](#4-risk-liability-and-indemnity)
----------

### [风险承担](#assumption-of-risk) ###

虽然我们努力建设安全的活动环境，但我们不能保证参与者 100% 安全。 请注意保护好自己，以帮助减少在活动受伤的可能。

您同意认真考虑现在活动期间选择要参加的任何活动的固有风险并采取合理的预防措施，然后才会选择出席或参与活动。 您对自己的行为以及由此产生的任何后果负责。 您在法律允许的最大范围内同意对自己的行动和对活动的出席负责。 GitHub 不对您在活动中可能遭受的任何伤害或意外负责。

### [责任免除](#release-of-liability) ###

对于可能因您出席活动引起、导致或在任何方面与之有关的任何和所有权利请求、要求、诉因、损害、损失或费用（包括法院费用和合理的律师费），您（代表您自己、您的继承人、遗产代理人或受让人，以及可能代表您提出权利请求的任何其他人）特此免除、豁免、解除并承诺不追究 GitHub 及其母公司、子公司、关联公司、高级管理人员、董事、合伙人、股东、成员、代理人、员工、供应商、赞助商和志愿者的任何责任。 此责任免除不适用于 GitHub 有重大过失或故意不当行为的情形。

### [赔偿](#indemnity) ###

您同意，对于因您出席活动或在活动中的行为引起、与之有关或有联系而被任何第三方提出的任何权利请求或要求，您同意赔偿 GitHub、其母公司、子公司、关联公司、高级管理人员、董事、员工、代理人和代表，并使其免受损失，包括成本、责任和法律费用。

[5. 终止](#5-termination)
----------

GitHub 保留以任何原因或无理由撤销您出席活动的权限或在其他方面禁止或限制您出席活动的权利，且无需通知亦不承担任何形式的责任。 如果您对活动的参与终止，则本活动条款第 4 条的全部规定将继续适用。

[6. 法律和审判地选择](#6-choice-of-law-and-venue)
----------

加利福尼亚州法律将管辖本活动条款，以及您与 GitHub 之间可能发生的任何权利请求、诉讼或争议（“权利请求”），不考虑法律冲突条款。 对于任何一方提出的任何权利请求，您同意服从并同意接受位于加利福尼亚州旧金山县的州法院和联邦法院的属人和专属管辖权，并且作为专属审判地。

[7. 其他条款](#7-miscellaneous-terms)
----------

您同意，您不得声称自己是 GitHub 的员工、代表或代理（当然，除非您确实受雇于 GitHub）。

我们保留随时以任何理由取消活动或任何相关活动的权利，并且不承担任何责任或损害赔偿。

GitHub 方面未能行使或执行本条款的任何权利或条文，并不构成对相应权利或条文的放弃。 如果发现本条款中的任何条文不可执行或无效，则须在必要的最小范围内限制或取消该条文，而活动条款的其余条文仍具有完全效力并且可执行。

任何活动与会者、演讲者、参展商或赞助商表示的观点不一定是 GitHub 的观点。 所有与会者、演讲者、参展商和赞助商全权负责所有演示文稿的内容以及活动中使用的任何其他材料。

GitHub 保留自行决定更新本活动条款的权利，无需事先通知。 本活动条款适用于所有活动参与者（与会者、演讲者、赞助商、参展商、工作人员和辅助人员）。 建议您定期查看本事件条款。

本活动条款最后更新于 2024 年 2 月 7 日。
