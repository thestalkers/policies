GitHub の暴力の脅威と根拠のない暴力的コンテンツ - GitHubドキュメント(function(){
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
4. 暴力の脅威と根拠のない暴力的コンテンツ

[Site policy](/ja/site-policy)
----------

GitHub の暴力の脅威と根拠のない暴力的コンテンツ
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Facceptable-use-policies%2Fgithub-threats-of-violence-and-gratuitously-violent-content.md)

GitHub を使用して、暴力行為の組織化、推進、奨励、脅迫、または扇動を行うことはできません。 人や動物に対する暴力または身体的危害を表現または美化するコンテンツを投稿することはできません。 これには、次のものが含まれます。

* 虐待、危害、性的暴力、または死によって他人または集団を脅迫すること
* 自身、他人、集団、動物に対する暴力の生々しい描写を美化するまたは含むテキスト、画像、または音声コンテンツを投稿すること
* 他人に自傷行為に関わるように促すこと

当社は、無差別に、またはプロファイルのアバターや問題のコメントなど、他のユーザーが避けにくい方法で、暴力的コンテンツを投稿することを禁止しています。 ただし、教育上の目的やドキュメンタリー、創造的な作品、歴史的事実の表現など、場合によっては暴力的コンテンツを投稿する正当な理由があることを当社は理解しています。 そのような場合、明確な警告や免責事項をユーザーに知らせることで、ユーザーがかかるコンテンツに関わるかどうかについて経験に基づく意思決定を行うことができます。 GitHub は、オプトインを選択したユーザーに対し、かかるコンテンツの表示を制限することを決定する場合があります。
