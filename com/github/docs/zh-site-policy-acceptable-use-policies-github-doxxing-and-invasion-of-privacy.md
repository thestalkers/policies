在 GitHub 上进行人肉搜索和侵犯隐私 - GitHub 文档(function(){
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
4. 进行人肉搜索和侵犯隐私

[Site policy](/zh/site-policy)
----------

在 GitHub 上进行人肉搜索和侵犯隐私
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Facceptable-use-policies%2Fgithub-doxxing-and-invasion-of-privacy.md)

不要发布他人的个人信息。 其中包括：

* 个人、私人电子邮件地址
* 电话号码
* 实际地址或其他私人位置信息
* 银行账户信息或信用卡号
* 社会保障/国民身份证号码
* 密码
* 选民信息
* 医疗信息和个人生物识别数据
* 其他可能构成安全或安保风险的私人信息

我们可能会认为发布他人信息（例如未经当事人同意而拍摄或散发的照片或视频）是侵犯隐私的行为，特别是当此类材料会给当事人带来安全风险时，例如在恐吓或骚扰的情况下。

GitHub 将考虑背景信息以及报告的内容是否在其他地方公开可用。 但请注意，虽然共享公开可用内容可能不违反本政策，但如果共享信息的目的是骚扰或煽动其他滥用行为，则可能违反我们禁止[欺凌和骚扰](/zh/site-policy/acceptable-use-policies/github-bullying-and-harassment)的政策。

有关更多信息或要了解如何举报违规行为，请参阅我们的[个人信息删除政策](/zh/site-policy/content-removal-policies/github-private-information-removal-policy)和我们的[举报滥用](/zh/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam)说明。
