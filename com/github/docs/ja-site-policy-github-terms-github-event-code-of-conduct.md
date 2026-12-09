GitHub イベントの行動規範 - GitHubドキュメント(function(){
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
3. [GitHub 条件](/ja/site-policy/github-terms)
4. GitHub イベントの行動規範

[Site policy](/ja/site-policy)
----------

この記事で

GitHub イベントの行動規範
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/github-terms/github-event-code-of-conduct)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fgithub-terms%2Fgithub-event-code-of-conduct.md)

この記事で
----------

* [倫理規定](#code-of-conduct)

* [インシデントの報告](#reporting-an-incident)

* [貸方](#credit)

[倫理規定](#code-of-conduct)
----------

GitHub イベントに関連して GitHub が開催するあらゆるイベントまたはアクティビティ (総称して "イベント" という) を含む GitHub イベントへの参加をもって、お客様は次の GitHub イベントの行動規範を読み、理解し、同意を示したものとします。 この行動規範は、イベントのあらゆる参加者、スピーカー、出展者、スポンサー、開催者、スタッフ、ボランティア (総称して "イベント参加者" という) に適用されます。

GitHub は、あらゆるイベント参加者の参加を尊重し、あらゆるイベント参加者が楽しく充実した体験を得られるイベントの創出を目指しています。 したがって、あらゆるイベント参加者には、イベントの全体を通して他のイベント参加者に敬意と親切心を示すことが求められます。

GitHub は、年齢、ジェンダー、ジェンダーの自認と表現、性的指向、障害、容姿、体型、民族性、人種、宗教、国籍、経験レベルに関係なく、誰にとっても建設的でハラスメントのない体験を提供することに尽力しています。

GitHub は、イベント参加者によるいかなる種類のハラスメントも許容せず、イベント出席者が身体的または精神的な健康状態に対する危険、不安、恐怖を感じることに合理的につながり得るいかなる行為も許容していません。 すべてのコミュニケーションと行為には、多種多様な背景を持つ人々を含むプロフェッショナルな環境において適切であることが求められます。

建設的な環境に役立つ推奨される行動の例を、以下に示します。

* 心地よく誰にでも受け入れられる言葉を使用する
* 異なる視点や経験の尊重
* 建設的な批判を謹んで受け入れる
* イベントで誰にとっても最適なことを重視する
* 他者とイベント参加者に共感を示す

許容できない行為には以下が含まれますが、これらに限定されません。

* 性的な言葉またはイメージの使用
* 不適切な物理的接触、性的関心、口説き
* トロール行為、侮辱的または軽蔑的なコメントもしくは行動
* イベント参加者に対する個人的または政治的な攻撃
* イベントに関連して GitHub が開催する講演やその他のあらゆるイベントまたはアクティビティの継続的な中断
* イベント参加者による脅迫、ストーカー行為、つきまとい、ハラスメント
* 同意を得ていないイベント参加者の写真撮影またはレコーディング
* 冗談または皮肉めかした場合でも、あらゆる種類の嫌がらせ
* プロフェッショナルな環境において、合理的に不適切と見なされる可能性のある行為

各イベント参加者は自身の行為にすべての責任を負います。

このスペースを全参加者にとって心地よく友好的なスペースにしていただいたことに感謝申し上げます。

[インシデントの報告](#reporting-an-incident)
----------

ハラスメントを受けている場合、他者がハラスメントを受けていることに気付いている場合、その他の懸念がある場合、もしくはイベント参加者がこの行動規範に準拠した形で行動していないと思われる場合は、会場のセキュリティ責任者または GitHub の従業員に直接連絡して緊急のサポートを求めてください。また、緊急でない問題については [events@github.com](mailto:events@github.com) までメールをお寄せください。 生命を脅かす状況については、ただちに 911 に電話してください。

GitHub の従業員は、イベント参加者がセキュリティ、現地法執行機関、安全な場所への護送の担当者に連絡できるようにサポートするほか、イベント期間中に安心して過ごせるようにハラスメントの被害者を支援します。

[貸方](#credit)
----------

この行動規範の一部は、クリエイティブ コモンズ ゼロ ライセンスの下で、Ada Initiative および他のボランティアが作成した、Geek Feminism wiki の嫌がらせ防止ポリシーの例に基づきます。
