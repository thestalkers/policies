GitHub 仇恨言论和歧视 - GitHub 文档(function(){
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
4. 仇恨言论和歧视

[Site policy](/zh/site-policy)
----------

GitHub 仇恨言论和歧视
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-hate-speech-and-discrimination.md)

GitHub 不容忍基于个人或群体的特征（包括年龄、体型、能力、民族、性别认同和表达、经验水平、国籍、个人外表、种族、宗教、性身份或性取向）攻击或宣扬对个人或群体的仇恨言论。 其中包括：

* 基于个人或团体的信仰或上述特征，嘲笑、攻击或排斥他们
* 与已知的[恐怖主义组织或暴力极端主义组织](/zh/site-policy/acceptable-use-policies/github-terrorism-and-violent-extremism)有明确的隶属关系或相关身份
* 支持或宣扬仇恨团体或基于仇恨的阴谋论
* 分享与仇恨同义的符号或图像
* 使用有害的刻板印象、诽谤或非人性化言论
* 以个人的感知性别为依据攻击他们
* 吹狗哨；或使用编码或暗示性语言和/或符号来宣扬虐待或仇恨

虽然 GitHub 会认真对待平台上的所有滥用和骚扰事件，但我们特别致力于打击基于仇恨的滥用行为，因为它会不当地影响社区，以往，社区一直是此类滥用行为的目标。 我们的目标是让 GitHub 成为一个让所有人都感到受欢迎和安全的地方。
