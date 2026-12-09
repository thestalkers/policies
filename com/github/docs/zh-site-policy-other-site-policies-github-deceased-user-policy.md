GitHub 已故用户政策 - GitHub 文档(function(){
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
4. GitHub 已故用户政策

[Site policy](/zh/site-policy)
----------

GitHub 已故用户政策
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/other-site-policies/github-deceased-user-policy)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fother-site-policies%2Fgithub-deceased-user-policy.md)

如果 GitHub 用户亡故，我们可以与授权的个人合作确定如何处理相关帐户的内容。

如果您是已故用户的近亲、[预先指定的继承人](/zh/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories)或其他授权个人（可能包括合作者或业务合作伙伴），并想提出关于其帐户的申请，可以通过 [GitHub 支持门户](https://support.github.com/)联系我们。 在门户中，单击“联系我们\*\*\*\*”，并在申请中提供以下信息：

* 姓名
* 联系信息
* 已故帐户持有人姓名
* 已故帐户持有人的 GitHub 用户名
* 您与已故帐户持有人的关系（请说明您是否被指定为 GitHub.com 上的帐户继承人）
* 如果被指定为帐户继承人，则请提供您的 GitHub 帐户的用户名
* 您希望什么样的操作得到执行（例如转移公共存储库、取消帐户计费）

在收到您的申请后，我们可能继续要求提供其他信息，例如您带照片的证件副本、死亡证明副本以及确认您有权对已故用户帐户采取行动的文件，以验证我们是否获得处理您的申请的适当授权。

请注意，对您在申请中提供的信息的收集以我们的[隐私声明](/zh/site-policy/privacy-policies/github-general-privacy-statement)为依据，我们只保留履行我们的法律义务和解决争议所需要的信息。
