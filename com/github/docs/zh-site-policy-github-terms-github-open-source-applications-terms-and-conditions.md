GitHub 开源应用程序条款和条件 - GitHub 文档(function(){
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
4. GitHub 开源应用程序条款和条件

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 开源应用程序条款和条件
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/github-terms/github-open-source-applications-terms-and-conditions)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fgithub-terms%2Fgithub-open-source-applications-terms-and-conditions.md)

在本文中
----------

* [连接到 GitHub](#connecting-to-github)

* [开源许可和声明](#open-source-licenses-and-notices)

* [GitHub 徽标](#githubs-logos)

* [隐私](#privacy)

* [其他服务](#additional-services)

* [其他](#miscellanea)

这些 GitHub 开源应用程序条款和条件（“应用程序条款”）是您（作为个人或代表实体）与 GitHub, Inc. 之间关于您使用诸如 GitHub Desktop™ 等 GitHub 应用程序及相关文档（“软件”）的法律协议。 这些应用程序条款适用于软件的可执行代码版本。 软件源代码根据开源软件许可协议单独免费提供。 如果您不同意这些应用程序条款中的所有条款，请不要下载、安装、使用或复制软件。

[连接到 GitHub](#connecting-to-github)
----------

如果您将软件配置为用于 GitHub.com 网站上的一个或多个帐户或用于 GitHub Enterprise Server 部署，则您对软件的使用还将受适用于您的 GitHub.com 网站服务条款和/或适用于 GitHub Enterprise Server 部署的许可协议（“GitHub 条款”）约束。

违反适用 GitHub 条款的任何软件使用情形也构成违反这些应用程序条款。

[开源许可和声明](#open-source-licenses-and-notices)
----------

软件的开源许可包含在软件随附的“开源声明”文档中。 该文档还包括所有适用开源许可的副本。

如果适用于开源组件的许可条款要求 GitHub 提议提供与软件相关的源代码，GitHub 特此提出这种提议，您可以通过联系 GitHub 来执行它：<https://github.com/contact>

您与 GitHub 之间的协议将始终至少包含这些应用程序条款，除非您与 GitHub 另有书面协定。 软件源代码的开源软件许可构成单独的书面协议。 在一定程度上，开源软件许可明确取代这些应用程序条款，并且开源许可管辖您与 GitHub 之间关于使用软件或软件所含特定组件的协议。

[GitHub 徽标](#githubs-logos)
----------

软件随附的许可授予不适用于 GitHub 的商标，包括软件徽标设计。 GitHub 保留所有 GitHub 商标的所有商标权和版权。 GitHub 徽标包括“logos”文件夹的“logo”文件中所含的风格化设计等。

名称 GitHub、GitHub Desktop、GitHub for Mac、GitHub for Windows、Octocat 及相关 GitHub 徽标和/或风格化名称都是 GitHub 的商标。 您同意，未经 GitHub 的事先书面许可，您不会以任何方式展示或使用这些商标，GitHub 的徽标和使用政策(<https://github.com/logos>) 明确允许的情形除外。

[隐私](#privacy)
----------

软件可能会收集个人信息。 您可以在设置面板中控制软件收集哪些信息。 如果软件代表 GitHub 收集个人信息，GitHub 将根据 [GitHub 隐私声明](/zh/site-policy/privacy-policies/github-general-privacy-statement)处理这些信息。

[其他服务](#additional-services)
----------

**自动更新服务**

软件可能包含自动更新服务（“服务”）。 如果您选择使用服务或下载自动启用服务的软件，则 GitHub 将在有新版本可用时自动更新软件。

**免责声明和责任限制**

服务按“原样”提供，不作任何明示或暗示的保证。 您使用服务时应自担风险。 GitHub 不保证 (i) 服务将满足您的特定要求；(ii) 服务与任何特定平台完全兼容；(iii) 您对服务的使用将不间断、及时、安全或无错误；(iv) 通过使用服务获得的结果是准确或可靠的；(v) 通过服务购买或获取的任何产品、服务、信息或其他材料的质量将满足您的期望；或 (vi) 服务中的任何错误将得到更正。

您理解并明确同意，对于与服务相关的任何直接、间接、偶然、特殊、后果性或惩戒性损害，包括但不限于利润、声誉、使用、数据损失或其他无形损失（即使 GitHub 已被告知此类损害的可能性），GitHub 概不负责，例如：(i) 使用或无法使用服务；(ii) 因通过服务购买或获取的任何商品、数据、信息或服务、收到的消息或进行的交易而导致的采购替代商品和服务的费用；(iii) 未经授权访问或更改您的传输或数据；(iv) 任何第三方对服务的声明或行为；(v) 或与服务相关的任何其他事项。

GitHub 保留随时和不时修改或停用（临时或永久）服务或其任何部分的权利，可能通知，也可能不通知。 对于服务的任何价格变动、暂停或终止，GitHub 对您或任何第三方概不负责。

[其他](#miscellanea)
----------

1. 不弃权。 GitHub 未行使或执行这些应用程序条款的任何权利或条文，并不构成放弃该权利或条文。

2. 完整协议。 这些应用程序条款以及任何适用的隐私声明，构成了您与 GitHub 之间的完整协议，并且取代您与 GitHub 之间的任何先前协议（包括但不限于应用程序条款的任何先前版本），管辖您对软件的使用。

3. 管辖法律。 您同意，这些应用程序条款以及您对软件的使用受加利福尼亚法律的管辖，对于与软件相关的任何争议，必须提交给加利福尼亚州旧金山市或其附近具有管辖权的法院。

4. 第三方包。 软件支持第三方“包”，这些包可能修改、添加、删除或更改软件的功能。 这些包不受这些应用程序条款的约束，它们可能含有自己的许可，以约束您对该特定包的使用。

5. 禁止修改；完整协议。 这些应用程序条款只能通过 GitHub 授权代表签署的书面修正案或 GitHub 发布的修订版来修改。 这些应用程序条款，连同任何适用的开源许可和声明以及 GitHub 隐私声明，共同构成了您与我们之间的完整和专有协议声明。 这些应用程序条款取代任何口头或书面的提议或事先协议，以及您与 GitHub 之间关于这些条款所述主题的任何其他通信。

6. GitHub 政策的许可。 这些应用程序条款的许可采用[知识共享零许可](https://creativecommons.org/publicdomain/zero/1.0/)原则。 有关更多信息，请参阅我们的[站点政策存储库](https://github.com/github/site-policy#license)。

7. 联系我们。 对服务条款有疑问？ 通过 [GitHub 支持门户](https://support.github.com/)联系我们。
