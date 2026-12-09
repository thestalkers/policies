GitHub GPL 合作承诺 - GitHub 文档(function(){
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
3. [GitHub 公司政策](/zh/site-policy/github-company-policies)
4. GitHub GPL 合作承诺

[Site policy](/zh/site-policy)
----------

GitHub GPL 合作承诺
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/github-company-policies/github-gpl-cooperation-commitment)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gpl-cooperation-commitment.md)

本承诺适用于 GitHub 对 Git、Linux 内核以及涵盖许可（具体定义请滚动到最后的定义部分）下其他程序的贡献。

我们的声明基于公司[模板](https://github.com/gplcc/gplcc/blob/master/Company/GPL%20Cooperation%20Commitment-Company-Template.md)。 有关其他公司、个人和项目如何采用本承诺，请参阅 [GPL 合作承诺网站](https://gplcc.github.io/gplcc/)。

[我们的承诺](#our-commitment)
----------

在提交或继续起诉因涵盖许可的终止而引起的任何法律程序或索赔（反诉除外）之前，GitHub 将对被指控违反涵盖许可的个人或实体（“您”）的承诺扩展到以下补救和恢复条款（取自 GPL 第 3 版）。 本文使用的术语“本许可”是指正在执行的特定涵盖许可。

但是，如果您停止所有违反本许可的行为，则将恢复特定版权持有者对您的许可，恢复情形有以下两种：(a) 临时恢复（除非且直到版权持有者明确并最终终止您的许可）；(b) 永久恢复（暂停后 60 天内，版权持有者没有通过某种合理方式向您发送违规情况通知）。

此外，如果特定版权持有者通过某种合理方式向您发送了违规情况通知，但这是您第一次收到该版权持有者关于您违反本许可（针对任何作品）的通知，并且您在收到通知后 30 天内纠正了违规，则将永久恢复该版权持有者对您的许可。

GitHub 希望本承诺不可撤销，并且对 GitHub 和 GitHub 版权的受让人或继承人具有约束力和可执行性。

GitHub 可能会通过在此页面或后续位置发布新版本来修改本承诺。

定义

“涵盖许可”是指 GNU General Public License 第 2 版 (GPLv2)、GNU Lesser General Public License 第 2.1 版 (LGPLv2.1) 或 GNU Library General Public License 第 2 版 (LGPLv2)，均由 Free Software Foundation 发布。

“反诉”是指 GitHub 为反击您或您的附属公司先前提起的程序或索赔，而对您提起的法律程序或索赔。

“GitHub”是指 GitHub, Inc. 及其子公司。

本内容在 Creative Commons Attribution-Share Alike 4.0 International 许可下提供。
