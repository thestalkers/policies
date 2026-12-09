コンテンツ削除要求の提出 - GitHubドキュメント(function(){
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
4. コンテンツ削除要求の提出

[Site policy](/ja/site-policy)
----------

この記事で

コンテンツ削除要求の提出
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/content-removal-policies/submitting-content-removal-requests)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fcontent-removal-policies%2Fsubmitting-content-removal-requests.md)

この記事で
----------

* [DMCA 削除ポリシー](#dmca-takedown-policy)

* [GitHub の商標ポリシー](#github-trademark-policy)

* [GitHub の個人情報削除ポリシー](#github-private-information-removal-policy)

当社は、著作権のあるコンテンツ、商標登録されたコンテンツ、または個人的なコンテンツが、偶然または故意に GitHub で (場合によってはお客様が所有していないリポジトリに) 公開される場合があることを理解しています。 こうしたコンテンツの性質はさまざまであり、適用法も異なるため、各カテゴリには独自の明確な報告要件があり、これは当社のポリシーに記載されています。

GitHub からコンテンツを削除するよう要求する場合は、報告書を提出する前に、これらの各ポリシーとそれぞれの報告要件を十分に理解してください。 当社が受け取った報告書に不備がある場合は、お客様に説明や修正を求める必要があり、お客様は報告内容を修正して再提出する必要があります。

当社は、特定の状況に対してどのポリシーが該当するかをお客様が判断するためのサポートはできませんのでご注意ください。 以下のポリシーを確認しても、コンテンツを著作権、商標、または個人情報のいずれの問題として報告すべきかが不明な場合は、独立した法律顧問に相談することをお勧めします。

[DMCA 削除ポリシー](#dmca-takedown-policy)
----------

[DMCA 削除ポリシー](/ja/site-policy/content-removal-policies/dmca-takedown-policy)は、お客様またはお客様の組織が所有する著作権を侵害していると思われるコンテンツの報告に使用できます。 このポリシーを確認したら、報告書を提出する前に [DMCA 削除通知提出ガイド](/ja/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)もご確認ください。

[GitHub の商標ポリシー](#github-trademark-policy)
----------

[GitHub の商標ポリシー](/ja/site-policy/content-removal-policies/github-trademark-policy)は、お客様の会社名、商号、ロゴ、またはその他の商標で保護されたマテリアルを、ブランドや企業系列について他人を誤解させたり混乱させたりするおそれのある方法で使用していると思われるコンテンツの報告に使用できます。

[GitHub の個人情報削除ポリシー](#github-private-information-removal-policy)
----------

[GitHub 個人情報削除ポリシー](/ja/site-policy/content-removal-policies/github-private-information-removal-policy)は、個人的 (機密性が高く、セキュリティ リスクをもたらす) で、必ずしも著作権または商標によって保護されていないデータの報告に使用できます。

インドのユーザーは、[GitHub の苦情処理担当者に問い合わせる](https://support.github.com/contact/india-grievance-officer)ことができます。
