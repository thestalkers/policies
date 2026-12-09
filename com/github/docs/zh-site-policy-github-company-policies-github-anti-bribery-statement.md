GitHub 反贿赂声明 - GitHub 文档(function(){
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
4. GitHub 反贿赂声明

[Site policy](/zh/site-policy)
----------

在本文中

GitHub 反贿赂声明
==========

复制 markdown

复制 markdown与任何 LLM 一起使用[以 Markdown 格式查看 （在新选项卡中打开）在另一个选项卡中打开页面](/api/article/body?pathname=/zh/site-policy/github-company-policies/github-anti-bribery-statement)[询问 Copilot （在新选项卡中打开）直接在Copilot 对话助手中打开](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fzh%2Fsite-policy%2Fgithub-company-policies%2Fgithub-anti-bribery-statement.md)

在本文中
----------

* [GitHub 禁止贿赂政策](#github-policies-prohibiting-bribery)

* [员工培训](#training-for-our-employees)

* [与合作伙伴合作](#engaging-our-partners)

GitHub 恪守我们对道德商业实践的承诺，包括禁止贿赂和腐败。 正如[透明国际](https://www.transparency.org/what-is-corruption)所述，腐败的危害极大：

* **在政治上**，严重阻碍民主和法治
* **在经济上**，消耗国家财富
* **在社会方面**，破坏人们对政治社会、机构和领导人的信任
* **在环境方面**，助长不遵守环境法律法规的歪风。

[GitHub 禁止贿赂政策](#github-policies-prohibiting-bribery)
----------

GitHub 在许多公司政策中明确了我们的反贿赂承诺。 作为微软家族的一员，GitHub 除了遵守本文所述的政策外，还承诺遵守微软的反腐败政策，这适用于所有 GitHub 员工和承包商。

GitHub 的**道德准则**禁止员工和承包商从事或促成贿赂或腐败，并制定了记录保留要求：

>
>
> 不得为了帮助 GitHub 或微软获取或保持业务或任何其他不正当优势，向任何人（包括身居权力或权限职位的任何人，例如政府官员或商业交易决策者）支付、提议支付、承诺支付、诱使、接受或授权支付现金或任何其他有价物。 也不得索取或接受贿赂、回扣或任何其他不当现金支付。 ...[GitHub 员工]对于以下交易必须保留准确和公允的记录：涉及代表 GitHub 支出任何费用的所有交易，例如保留收据并准确说明您的费用支出；或者涉及处置或转让 GitHub 资产的任何其他交易。 美国《反海外腐败法》、英国 2010 年《反贿赂法》 以及 GitHub 开展业务所在其他司法管辖区的反贿赂法律均要求采取此类措施，这也是正确行事的原则。
>
>

GitHub 的道德准则详细说明了某些情况，包括礼品、旅游和招待；疏通费；慈善捐赠；职位；与代表合作；以及谁被视为政府官员。

GitHub 的行为标准禁止：

>
>
> 贿赂政府官员或其他个人以获取不正当优势，也不得收受任何人的贿赂。
>
>

GitHub 的**礼品和招待政策**规定，不允许旅游或招待方面的贿赂，并举例说明了不当行为。 该政策介绍了适当和不当的礼品、旅行和招待费用；GitHub 董事、高管、员工和代理赠送礼品的公司流程，记录保留要求和处罚规定；以及违规行为举报流程。 它规定了明确的礼品金额阈值以及年度限制，以及针对经适当管理人员批准的礼品的有限例外条款。 该政策清晰明确，方便 GitHub 员工和承包商查阅。

[员工培训](#training-for-our-employees)
----------

GitHub 员工必须参加有关腐败（包括贿赂）的培训。 我们还为特别相关的人员和团队（例如我们的销售团队）提供额外的培训。 培训讲解了美国《反海外腐败法》和 2010 年英国《反贿赂法》 的相关要素。 例如，

* 腐败的定义和结构影响
* 涵盖的人员，包括
  * 公职人员或身居要职的其他人员
  * 第三方

* 涵盖的活动种类，包括
  * 现金、礼品、旅行和招待
  * 疏通费
  * 慈善捐款和赞助

* 出于什么目的，包括
  * 意图
  * 不正当优势或影响

* 尽职调查和危险信号
* 记录保留要求

此外，培训还涵盖 GitHub 有关反腐败和贿赂的内部政策，包括我们的禁止报复（举报者）政策。

美国《反海外腐败法》主要针对与政府官员的互动，而英国 《反贿赂法》涵盖范围更广，延伸到禁止贿赂任何人，无论他们是否为政府官员。 这两项法律均可延伸到管辖 GitHub 在全球其他地方的行动。 GitHub 的政策禁止贿赂全球任何地方的任何人。

[与合作伙伴合作](#engaging-our-partners)
----------

* GitHub 的标准**渠道合作伙伴转售协议**包括强制性的反腐败条款。 从今往后，GitHub 要求我们的渠道合作伙伴承诺遵守本反腐败声明。
* 从现在开始，GitHub 的**供应商合同**要求承诺遵守《微软供应商行为准则》或本反腐败声明。
