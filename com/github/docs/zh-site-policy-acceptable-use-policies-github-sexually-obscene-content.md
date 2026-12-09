GitHub 上的性淫秽内容 - GitHub 文档(function(){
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
4. 性淫秽内容

[Site policy](/zh/site-policy)
----------

GitHub 上的性淫秽内容
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-sexually-obscene-content)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

我们绝不容忍任何涉及性剥削或虐待他人的内容，包括涉及[未成年人](/zh/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse)的内容。 如果以性为主题的内容或性暗示的内容，其目的只是引起性反应或使人震惊，则不被允许，尤其是在通过将此类内容放置在个人资料或其他社交环境中而扩大影响的情况下。 其中包括：

* 色情内容
* 非自愿的亲密图片
* 对性行为的图形描述，包括照片、视频、动画、图画、计算机生成的图像或基于文本的内容

我们承认，并非所有与性有关的裸露或内容都是淫秽的。 我们可能会允许在艺术、教育、历史或新闻背景下，或在与受害者辩护相关的情况下进行视觉和/或文字描述。 在某些情况下，免责声明可帮助传达项目的背景信息。 然而，请理解，我们可能会选择通过让用户在浏览之前选择是否加入来限制此类内容。
