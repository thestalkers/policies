GitHub 政府下架政策 - GitHub 文档(function(){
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
3. [其他站点政策](/zh/site-policy/other-site-policies)
4. GitHub 政府下架政策

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 政府下架政策
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/other-site-policies/github-government-takedown-policy)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

在本文中
----------

* [这是什么？](#what-is-this)

* [如何提交政府内容移除请求](#how-to-submit-a-government-takedown-request)

* [当我们收到政府提出的完整下架要求时，会发生什么？](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [我们为什么公开发布下架通知？](#why-do-we-publicly-post-takedown-notices)

* [如果我们在 gov-takedown 存储库中发布通知，它意味着什么？](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [基于对 GitHub 服务条款的违反的政府下架](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [透明度报告](#transparency-reporting)

[这是什么？](#what-is-this)
----------

GitHub 有时会收到政府要求，要求我们删除在其地方管辖区被宣布为非法的内容。 虽然我们不一定同意这些法律，但如果我们收到政府官员的完整要求，我们可能需要屏蔽内容，以便我们在该管辖区的用户能够继续访问 GitHub 以进行协作和构建软件。

[如何提交政府内容移除请求](#how-to-submit-a-government-takedown-request)
----------

如果您是政府官员，并希望依据本政策申请移除内容，则可以使用我们的 [政府内容移除请求表](https://support.github.com/contact/government-takedown) 提交您的请求。

请求需满足以下要求，方被视为完整

* 来自相关的官方政府机构
* 查明有非法内容
* 具体说明在该管辖区判定为非法的依据（法律或法院命令）。

[当我们收到政府提出的完整下架要求时，会发生什么？](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

当我们从相关的政府官方机构收到查明存在非法内容并具体说明非法依据的通知时，我们：

* 将通知受影响的用户，说明其被指控违反法律的具体内容，并且表示这是合法下架要求
* 在通知中说明受影响的用户可对该决定提出申诉
* 尽可能限制下架的地理范围，并将此内容作为通知的一部分
* 在我们公开的 [gov-takedown 存储库](https://github.com/github/gov-takedowns)中发布导致该下架的官方要求。

[我们为什么公开发布下架通知？](#why-do-we-publicly-post-takedown-notices)
----------

我们关注 Internet 审查，并认为具体和持续的透明度对善政至关重要。 通过公开发布通知，我们可以更好地向公众通报哪些内容在 GitHub 上被隐藏及其被隐藏的原因。 我们发布下架通知来记录其导致讨论度下降的潜力。

[如果我们在 gov-takedown 存储库中发布通知，它意味着什么？](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

这意味着我们在指定日期收到了通知， 但\_不\_意味着内容是非法或错误的， 也\_不\_意味着通知中所指的用户犯了任何错误。 我们并不对政府要求的正误做出或暗示任何判断。 我们发布这些通知和要求只是为了提供信息。

[基于对 GitHub 服务条款的违反的政府下架](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

某些情况下，GitHub 会收到政府官员对违反 GitHub 服务条款之行为的报告。 我们处理这些违规就像处理任何其他人报告的服务条款违规一样。 不过我们会通知受影响的用户，报告来自政府，并且同任何其他情况一样，允许他们提出申诉。

[透明度报告](#transparency-reporting)
----------

除了在我们的`github/gov-takedowns`存储库中发布政府下架通知外，我们的透明度报告中也会报告这些通知。 我们还会在透明度报告中跟踪并报告基于违反 GitHub 服务条款行为的政府下架。
