GitHub の商標ポリシー - GitHubドキュメント(function(){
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

サイドバーを折りたたむ

サイドバーを展開する

1. [ホーム](/ja)
2. [サイト ポリシー](/ja/site-policy)
3. [コンテンツ削除ポリシー](/ja/site-policy/content-removal-policies)
4. GitHub の商標ポリシー

[Site policy](/ja/site-policy)
----------

この記事で

GitHub の商標ポリシー
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/content-removal-policies/github-trademark-policy)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fcontent-removal-policies%2Fgithub-trademark-policy.md)

この記事で
----------

* [GitHub の商標ポリシー違反とはどのようなことですか?](#what-is-a-github-trademark-policy-violation)

* [GitHub の商標ポリシー違反に当たらないのは、どのようなことですか?](#what-is-not-a-github-trademark-policy-violation)

* [GitHub は、報告された商標ポリシー違反にどのように対応しますか?](#how-does-github-respond-to-reported-trademark-policy-violations)

* [商標ポリシー違反を報告するにはどうすればよいですか?](#how-do-i-report-a-trademark-policy-violation)

* [商標ポリシー違反を報告する際に、どのような情報が必要ですか?](#what-information-is-required-when-reporting-trademark-policy-violations)

[GitHub の商標ポリシー違反とはどのようなことですか?](#what-is-a-github-trademark-policy-violation)
----------

会社名または商号、ロゴ、またはその他の商標によって保護されている物を、そのブランドや系列に関連して他人に誤解または混乱を招くおそれがある方法で使用することは、商標ポリシー違反と見なされる場合があります。

[GitHub の商標ポリシー違反に当たらないのは、どのようなことですか?](#what-is-not-a-github-trademark-policy-violation)
----------

別の商標をその使用が許諾された製品やサービスとは関係のない方法で使用することは、商標ポリシー違反ではありません。 GitHub ユーザー名は、先着順で提供されており、予約することはできません。 GitHub アカウントのユーザー名が偶然、登録商標と同じである場合、それ自体は必ずしも当社の商標ポリシー違反には当たりません。

[GitHub は、報告された商標ポリシー違反にどのように対応しますか?](#how-does-github-respond-to-reported-trademark-policy-violations)
----------

当社は連邦または国際商標登録の取得者から商標ポリシー違反の報告を受けたら、アカウントを確認し、次の措置を講じる場合があります。

* 商標を無断で使用することにより、他人に誤解を招く明確な意図がある場合、GitHub はアカウントを停止し、アカウント保有者に通知します。
* 当社は、アカウントがユーザーの混乱を招くように見えるが、商標登録された商品やサービスに見せようとする意図はないと判断した場合、アカウント保有者に可能性のある混乱を収拾する機会を与えます。 当社は、商標取得者の有効な使用についてユーザー名を公表する場合もあります。

[商標ポリシー違反を報告するにはどうすればよいですか?](#how-do-i-report-a-trademark-policy-violation)
----------

登録商標の取得者は、可能性のある商標ポリシー違反を「[商標ポリシー違反レポートの送信](https://support.github.com/contact/trademark-policy)」を通じて GitHub に報告できます。 商標関連の要求は、お問い合わせフォームから貴社の電子メール アドレスを使用して提出してください。その際に、迅速に対応できるように、以下に要求するすべての情報を記入してください。 また、そのアカウントがお客様のマークとの混同を引き起こした原因や、そのアカウントがどのようにお客様のマークを損なったか、または傷付けたかを必ず明確に説明してください。

[商標ポリシー違反を報告する際に、どのような情報が必要ですか?](#what-information-is-required-when-reporting-trademark-policy-violations)
----------

商標ポリシー違反を調査するために、以下の情報をすべて提供してください。

* 報告したアカウントのユーザー名

* お客様の会社名

* お客様の会社の GitHub アカウント (アカウントがある場合)

* 会社の Web サイト

* 商標登録された言葉や記号など

* 商標登録番号

* 商標登録機関 (USPTO など)

* 混乱の説明 (貴社の名前をかたるなど。内容や行為の明確な説明を含む)

* 要求する措置 (違反しているアカウントの削除や、商標登録したユーザー名を既存の会社のアカウントに譲渡することなど)

* 以下の文言を含めてください。「I have a good faith belief that use of the trademark described above is not authorized by the trademark owner, or its agent, or the law. (上記の商標の使用が、商標の所有者またはその代理人、もしくは法律によって許可されていないと誠実な信念に基づいて判断します。) I have taken nominative and other fair uses into consideration. (指定された他の公正な方法での使用を考慮しました。)」

* 以下の文言も含めてください。「I swear, under penalty of perjury, that the information in this notification is accurate and that I am the trademark owner, or am authorized to act on behalf of the owner, of an exclusive right that is allegedly infringed. (私は、偽証罪により罰せられるという条件で、この通知の情報が正確であり、違反するとされた独占的権利の商標所有者もしくは所有者に代わって措置を講じることを許可された者であることを誓います。)」

* お客様の直筆または電子署名を入れてください。

* 注: 連邦または国際商標登録番号が必要です。 報告する名称が**登録商標でない** (政府機関や非営利団体など) 場合は、当社にお知らせください。

  * お客様の氏名
  * 敬称
  * 住所
  * 電話番号
  * 電子メール (会社のドメインからのものが必要)
