GitHub 用户名政策 - GitHub 文档(function(){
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
4. GitHub 用户名政策

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 用户名政策
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/other-site-policies/github-username-policy)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

在本文中
----------

* [如果我想要的用户名已被占用怎么办？](#what-if-the-username-i-want-is-already-taken)

* [商标政策](#trademark-policy)

* [帐户名抢注政策](#name-squatting-policy)

GitHub 帐户名按先到先得的原则提供，旨在供用户立即并积极使用。

[如果我想要的用户名已被占用怎么办？](#what-if-the-username-i-want-is-already-taken)
----------

请记住，并非 GitHub 上的所有活动都是公开可见的；帐户即使并无可见活动，可能也在积极使用。

我们不受理对于因用户名看似不活跃或未被使用而提出的释放、转让或收回请求。 如果您想要的用户名已被占用，除非您正在按下文所述提交商标投诉，否则您需要选择其他可用的用户名。

如果您想要的用户名已被占用，请考虑采用其他名称或该用户名的唯一变体。 使用数字、连字符或替代拼写可能有助于您确定仍然可用的理想用户名。

[商标政策](#trademark-policy)
----------

如果您认为某个用户的帐户侵犯了您的商标权，您可以在我们的 [GitHub 商标政策](/zh/site-policy/content-removal-policies/github-trademark-policy) 页面上找到有关提出商标投诉的更多信息。 我们仅审查有效的商标相关投诉，以考虑是否释放已被占用的用户名。

[帐户名抢注政策](#name-squatting-policy)
----------

GitHub 禁止帐户名抢注，不得预留或以闲置方式持有帐户名以备将来使用。 违反此帐户名抢注政策的帐户可能会被删除或重命名，恕不另行通知。 禁止以出售、购买或索取其他形式付款的方式换取帐户名，此类尝试可能会导致帐户永久停用。
