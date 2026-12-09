提交内容删除请求 - GitHub 文档(function(){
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
3. [内容删除政策](/zh/site-policy/content-removal-policies)
4. 提交内容删除请求

[Site policy](/zh/site-policy)
----------

在本文中

提交内容删除请求
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/content-removal-policies/submitting-content-removal-requests)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fcontent-removal-policies%2Fsubmitting-content-removal-requests.md)

在本文中
----------

* [DMCA 下架政策](#dmca-takedown-policy)

* [GitHub 商标政策](#github-trademark-policy)

* [GitHub 私人信息删除政策](#github-private-information-removal-policy)

我们理解，用户有时可能会无意或有意地将并非由您拥有的存储库中涉及版权、商标的内容或私人内容发布到 GitHub 上。 由于这些内容的性质各异，适用的法律也不同，因此我们的政策中对每个类别规定了各自不同的报告要求。

如果您要请求从 GitHub 删除内容，请在提交报告之前花一些时间来熟悉这些政策及其各自的报告要求。 如果我们收到的报告不完整，我们会要求您进行澄清或修改，然后重新提交经修改的报告。

请注意，我们无法帮助您确定哪项政策适合您的具体情况。 如果您查看了下面的政策，但对于是否应将内容报告为版权、商标或私人信息仍有疑问，我们建议您咨询独立的法律顾问。

[DMCA 下架政策](#dmca-takedown-policy)
----------

[DMCA 下架政策](/zh/site-policy/content-removal-policies/dmca-takedown-policy)可用于举报您认为侵犯了您或贵组织拥有的版权的内容。 查看此政策后，您可能还需要在提交报告之前阅读我们的[提交 DMCA 下架通知指南](/zh/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)。

[GitHub 商标政策](#github-trademark-policy)
----------

[GitHub 商标政策](/zh/site-policy/content-removal-policies/github-trademark-policy)可用于举报涉嫌使用贵公司或企业的名称、徽标或其他受商标保护材料的内容，这些内容可能使他人对品牌或业务从属关系产生误解或困惑。

[GitHub 私人信息删除政策](#github-private-information-removal-policy)
----------

[GitHub 私人信息删除政策](/zh/site-policy/content-removal-policies/github-private-information-removal-policy)可用于举报私人（机密并且会造成安全风险）的数据，但这些数据不一定受版权或商标保护。

印度用户可[联系 GitHub 的申诉官](https://support.github.com/contact/india-grievance-officer)。
