GitHub の誤報と偽情報 - GitHubドキュメント(function(){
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
4. 偽情報ポリシー

[Site policy](/ja/site-policy)
----------

GitHub の誤報と偽情報
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/acceptable-use-policies/github-misinformation-and-disinformation)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Facceptable-use-policies%2Fgithub-misinformation-and-disinformation.md)

不正確であるか虚偽 (誤報) であるか、故意に欺瞞的 (偽情報) であるかにかかわらず、現実の歪曲された見方を提示するコンテンツを投稿してはなりません。そのようなコンテンツは、一般に害を及ぼすか、自由で開かれた社会に参加するすべての人の公平で平等な機会を妨げる可能性があります。 これには以下が含まれます。

* 公衆の健康または安全を危険にさらす不正確または科学的に裏付けのない医学的主張
* 音声または映像にかかわらず、公共の利益を害するおそれのある方法で誤解を招いたり欺いたりする可能性のある、操作されたメディア
* 個人の市民活動への参加を妨げる可能性のある虚偽または誤解を招くコンテンツ
* 特定のグループの人々に対する憎悪や標的を絞った嫌がらせを助長する可能性のある根拠のない主張

当社は、アイデア、視点、経験の表現への積極的な参加を奨励しており、個人的な説明や観察に異議を唱える立場にないかもしれません。 当社は通常、[利用規約](/ja/site-policy/acceptable-use-policies/github-acceptable-use-policies)に沿ったパロディや風刺を容認しており、情報の受け取り方や理解の方法において コンテキストが重要であると考えています。 この規定に基づいてコンテンツをレビューする場合、GitHub は、コンテンツに明確な免責事項、信頼できる情報源への引用、または共有されている情報の正確性を明確にするその他の詳細が含まれているかどうかなど、閲覧者の案内に役立つさまざまな要因の影響を考慮します。
