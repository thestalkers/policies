GitHub 上的暴力威胁和无端暴力内容 - GitHub 文档(function(){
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
4. 暴力威胁和无端暴力内容

[Site policy](/zh/site-policy)
----------

GitHub 上的暴力威胁和无端暴力内容
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-threats-of-violence-and-gratuitously-violent-content.md)

您不得使用 GitHub 组织、宣传、鼓励、威胁使用或煽动暴力行为。 您不得发布描绘或美化针对人类或动物的暴力或身体伤害的内容。 其中包括：

* 以虐待、伤害、性暴力或死亡来威胁其他个人或团体
* 发布文本、图像或音频内容，这些内容美化或包含对自己、其他个人、团体或动物的暴力行为的图形描述
* 鼓励他人进行自我伤害

我们不允许不加选择地或以其他用户难以回避的方式发布暴力内容，例如个人资料头像或问题评论。 但是，我们理解发布暴力内容可能有正当理由，例如出于教育或纪录片目的、创意作品或对历史事件的描述。 在此类情况下，明确的警告或免责声明有助于用户就是否要与此类内容交互做出明智的决定。 尽管如此，GitHub 仍可能决定限定为只有选择加入的用户才能看到此类内容。
