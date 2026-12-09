GitHub のユーザー名ポリシー - GitHubドキュメント(function(){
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
3. [その他のサイト ポリシー](/ja/site-policy/other-site-policies)
4. GitHub のユーザー名ポリシー

[Site policy](/ja/site-policy)
----------

この記事で

GitHub のユーザー名ポリシー
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/other-site-policies/github-username-policy)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

この記事で
----------

* [使用したいユーザー名が既に他者に取得されている場合は?](#what-if-the-username-i-want-is-already-taken)

* [商標ポリシー](#trademark-policy)

* [アカウント名の不法占拠に関するポリシー](#name-squatting-policy)

GitHub アカウント名は、即時かつ実際に使用されることを目的として先着順で提供されています。

[使用したいユーザー名が既に他者に取得されている場合は?](#what-if-the-username-i-want-is-already-taken)
----------

GitHub 上のすべてのアクティビティが公開されているわけではありませんのでご注意ください。公開されているアクティビティがないアカウントでも、実際に使用されている可能性があります。

ユーザー名が非アクティブまたは未使用と見なされた場合、ユーザー名の解放、転送、または回収の要求は受け付けません。 必要なユーザー名が既に要求されている場合は、以下の説明に従って商標の苦情を提出しない限り、別の使用可能な名前を選択する必要があります。

使用したいユーザー名が既に他者に取得されている場合、他の名前を取得するか、名前を少し変えることを検討してください。 数字、ハイフン、別のつづりなどを使用すると、まだ使用できる希望のユーザー名が見つかる可能性があります。

[商標ポリシー](#trademark-policy)
----------

誰かのアカウントがお客様の商標権を侵害していると思われる場合は、当社の [GitHub の商標ポリシー](/ja/site-policy/content-removal-policies/github-trademark-policy) のページで商標権侵害の申し立てに関する詳細を確認してください。 有効な商標関連の苦情は、既に主張されているユーザー名のリリースの可能性を確認する唯一の要求です。

[アカウント名の不法占拠に関するポリシー](#name-squatting-policy)
----------

GitHub はアカウント名を不法占拠することを禁止しており、将来の使用のためにアカウント名を予約したり、実際には使用せずに保持したりすることはできません。 アカウント名の不法占拠に関するポリシーに違反するアカウントは、通知なしに削除されるか、またはアカウント名を変更されることがあります。 アカウント名と引き換えに他の形態の支払いを販売、購入、または勧誘することは禁止されており、これを行った場合、アカウントが恒久的に停止される場合があります。
