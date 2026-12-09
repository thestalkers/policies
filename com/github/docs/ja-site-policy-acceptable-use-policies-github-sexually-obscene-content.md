GitHub のわいせつなコンテンツ - GitHubドキュメント(function(){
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
3. [利用規約](/ja/site-policy/acceptable-use-policies)
4. わいせつなコンテンツ

[Site policy](/ja/site-policy)
----------

GitHub のわいせつなコンテンツ
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

当社は、[未成年者が関与する](/ja/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse)場合を含め、他者の性的な搾取または虐待に関連するコンテンツを許容しません。 特に、当該コンテンツがプロファイルまたは他のソーシャル コンテンツに配置されたことにより増幅される場合、性的または衝撃的反応を誘う以外にほとんどまたは全く目的を持たない、性をテーマとしたり連想させたりするコンテンツを許容しません。 これには、次のものが含まれます。

* 性的コンテンツ
* 同意のない親密な写真
* 写真、動画、アニメーション、絵、コンピューター生成画像、またはテキストベースのコンテンツなど、性行為のあからさまな描写

当社は、裸体または性に関するコンテンツがすべてわいせつであると認識しているわけではありません。 芸術的、教育的、またはジャーナリスティックな意味合いにおける、または被害者擁護に関連する視覚的および/またはテキスト記述は許容されます。 免責事項によりプロジェクトの背景が伝えられる場合もあります。 ただし、当社では、表示する前にオプトインする選択肢をユーザーに提供して、コンテンツを制限できるようにしています。
