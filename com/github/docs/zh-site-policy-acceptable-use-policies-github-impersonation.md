在 GitHub 上冒充他人 - GitHub 文档(function(){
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
4. 模拟

[Site policy](/zh/site-policy)
----------

在 GitHub 上冒充他人
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-impersonation)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-impersonation.md)

您不得歪曲您的身份或者您与他人或组织的关系。 这包括以误导或欺骗他人的方式执行以下任何操作：

* 复制其他用户的头像或其他个人资料信息
* 使用其他用户的电子邮件地址发布内容
* 使用看似相似的用户名、组织名称或其他命名空间
* 使用其他用户的令牌或凭据访问帐户或组织
* 以其他方式冒充其他个人或组织

冒充是一种骚扰形式，违反此政策可能会导致无法访问您的帐户。

请注意，用户名与其他人的用户名相似并不一定是冒充。 GitHub 将考虑背景信息。 例如，在涉及[错误信息或虚假信息](/zh/site-policy/acceptable-use-policies/github-misinformation-and-disinformation)主张的情况下，我们通常允许符合我们[可接受使用政策](/zh/site-policy/acceptable-use-policies/github-acceptable-use-policies)的模仿和讽刺。
