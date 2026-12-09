GitHub 商标政策 - GitHub 文档(function(){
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
4. GitHub 商标政策

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 商标政策
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/content-removal-policies/github-trademark-policy)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fcontent-removal-policies%2Fgithub-trademark-policy.md)

在本文中
----------

* [哪些行为违反 GitHub 商标政策？](#what-is-a-github-trademark-policy-violation)

* [哪些行为并不违反 GitHub 商标政策？](#what-is-not-a-github-trademark-policy-violation)

* [GitHub 如何应对被举报为违反商标政策的行为？](#how-does-github-respond-to-reported-trademark-policy-violations)

* [如何举报违反商标政策的行为？](#how-do-i-report-a-trademark-policy-violation)

* [举报违反商标政策的行为时需要提供哪些信息？](#what-information-is-required-when-reporting-trademark-policy-violations)

[哪些行为违反 GitHub 商标政策？](#what-is-a-github-trademark-policy-violation)
----------

在使用公司或企业名称、徽标或其他受商标保护的材料时，如果使用方式可能使他人对品牌或业务从属关系产生误解或感到困惑，则此类使用可能被视为违反商标政策。

[哪些行为并不违反 GitHub 商标政策？](#what-is-not-a-github-trademark-policy-violation)
----------

使用他人的商标时，如果使用方式与被授予商标的产品或服务无关，则此类使用并不违反商标政策。 GitHub 用户名按先到先得的原则提供，不能预留。 如果 GitHub 帐户的用户名恰好与注册商标相同，则该帐户本身并不一定违反我们的商标政策。

[GitHub 如何应对被举报为违反商标政策的行为？](#how-does-github-respond-to-reported-trademark-policy-violations)
----------

如果联邦或国际注册商标持有人向我们举报违反商标政策的行为，收到报告后，我们会审查相关帐户，并可能采取以下措施：

* 如果存在通过未经授权使用商标来误导他人的明显意图，GitHub 将暂停该帐户并通知帐户持有人。
* 如果我们确定某个帐户似乎让用户感到困惑，但并非有意假冒受商标保护的商品或服务，我们会为帐户持有人提供机会，以消除任何潜在的混淆。 此外，我们可能还会发放用户名，供商标持有人积极使用。

[如何举报违反商标政策的行为？](#how-do-i-report-a-trademark-policy-violation)
----------

注册商标持有人可通过[提交商标政策违反行为报告](https://support.github.com/contact/trademark-policy)向 GitHub 举报。 请使用联系表单来提交商标相关的请求，在表单中填写贵公司电子邮件地址以及下方要求的所有信息，以便我们能更快地回复您。 此外，请务必向我们清楚地说明，为什么该帐户可能会与您的标志产生混淆，或者该帐户可能会如何削弱或损害您的标志。

[举报违反商标政策的行为时需要提供哪些信息？](#what-information-is-required-when-reporting-trademark-policy-violations)
----------

为了调查违反商标政策的行为，请提供以下所有信息：

* 被举报帐户的用户名

* 贵公司名称

* 您的公司 GitHub 帐户（如果有）

* 公司网站

* 您商标中使用的词语、符号等。

* 商标注册号

* 商标注册办公室（例如 USPTO）

* 说明如何导致混淆（例如，冒充您的公司，包括对相关内容或行为的具体说明）

* 要求采取的行动（例如，删除违规帐户，或将带商标的用户名转至现有公司帐户）

* 包括以下声明：“我有足够理由相信，上述商标的使用并未得到商标所有者或其代理人或法律的授权。 我已将指称性使用及其他合理使用情况考虑在内。”

* 还应包括以下声明：“我郑重声明，本通知中的信息是准确的，并且我是商标所有者，或者我被授权代表专有权涉嫌受到侵犯的所有者行事。”

* 包括您的纸质或电子签名。

* 注意：需要提供联邦或国际商标注册号。 如果您举报的名称**不是**注册商标（例如，政府机构或非营利组织），请告知：

  * 您的名字和姓氏
  * 标题
  * 地址
  * 电话
  * 电子邮件（必须来自公司域名）
