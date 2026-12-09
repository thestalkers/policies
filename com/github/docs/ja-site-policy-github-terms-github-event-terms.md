GitHub イベント条件 - GitHubドキュメント(function(){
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
4. GitHub イベント条件

[Site policy](/ja/site-policy)
----------

この記事で

GitHub イベント条件
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/github-terms/github-event-terms)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

この記事で
----------

* [1.基本的な出席要件 - イベントの行動規範を含む](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. 画像とビデオ](#2-pictures-and-videos)

* [3. 情報の共有](#3-information-sharing)

* [4 .リスク、責任、免責](#4-risk-liability-and-indemnity)

* [5. 契約終了](#5-termination)

* [6. 法および裁判地の選択](#6-choice-of-law-and-venue)

* [7. その他の条件](#7-miscellaneous-terms)

GitHub イベントに関連して GitHub が開催するすべてのイベントまたはアクティビティ(総称して「イベント」という)を含む GitHub イベントに返事または参加することにより、お客様は次の GitHub イベントの条件(以下、「イベント条件」)を読み、理解し、同意を示したものとします。

[1.基本的な出席要件 - イベントの行動規範を含む](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

イベントに参加するには、以下を表明するものとします。

* このイベント条件を受諾するために必須の権能および権限を有していること
* このイベント条件および [[AUTOTITLE]](/ja/site-policy/github-terms/github-terms-of-service) を読み、理解したこと
* [[イベント行動規範]](/ja/site-policy/github-terms/github-event-code-of-conduct)に従うことに同意すること。さらに、
* イベントでアルコールが提供されている場合、21歳以上であるか、イベントが開催されている場所で法的に飲酒が認められた年齢以上であること。

嫌がらせまたは禁止行為を止めるよう求められた場合は、直ちに従う必要があります。 参加者が[[イベント行動規範]](/ja/site-policy/github-terms/github-event-code-of-conduct)またはこのイベント条件に違反した場合、イベント主催者は、違反者に警告したりイベントから払い戻しを行わずに退去させるなど、適切と判断する措置を講じる場合があります。 イベント開催者の指示や案内につねに従う必要があります。

[2. 画像とビデオ](#2-pictures-and-videos)
----------

GitHub およびそのパートナー、代理業者、請負業者はイベントで写真やビデオを撮影することがあります。 イベントに参加または出席することにより、お客様はこのような写真やビデオの一部に表示される場合があることに同意し、GitHub がこれをイベント中や後に使用することを許可するものとします。

さらに、お客様がイベントで写真またはビデオを撮影して GitHub に提供した場合、当社が同じ方法で使用することを許可し、写真またはビデオに表示される個人がそのような使用にも同意していることを表明するものとします。

[3. 情報の共有](#3-information-sharing)
----------

イベントスポンサー、出展者、その他の第三者は、展示ブース、補助イベント、プレゼンテーションでお客様の個人情報またはその他の情報を直接要求する場合があります。 情報の提供は任意かつ選択可能であり、プライバシー ポリシーを確認のうえ、個人情報の取り扱い方法、ならびにその取り扱いに不満があるかどうかを判断する必要があります。

イベント中に、(1) GitHub 以外の第三者が主催するセッションまたはプログラムへの返事または出席、(2) 出展社ブースまたはブレイクアウト セッションでスキャンするためにバッジの提示、(3) スポンサーが githubuniverse.com の仮想ページを介してお客様に連絡することの要求、(4) GitHub 以外の第三者が行う抽選、懸賞、プロモーション イベントの参加を含め(ただし、その限りではない)、お客様が情報をスポンサー、出展者、第三者に提示した場合、GitHub 以外のエンティティに情報が移動され、GitHub は当該会社がお客様の個人情報をどのように使用または処理するかについて一切の責任を負わないことを理解し、同意するものとします。 当該会社のプライバシー ポリシーを確認し、個人情報の取り扱い方法、ならびにその取り扱いに不満がないかどうかを判断する必要があります。

イベント スポンサーおよび出展者は、GitHub のプライバシー要件、ならびに個人データを不正使用、アクセス、開示から保護することを含む、適用されるすべての法令を遵守する必要があります。

[4 .リスク、責任、免責](#4-risk-liability-and-indemnity)
----------

### [リスクの引き受け](#assumption-of-risk) ###

イベントで安全な環境を作るために最善の努力をしますが、参加者の安全を100%保証することはできません。 イベントで負傷する恐れを減らすため、お客様の貢献もよろしくお願いします。

お客様は、イベントに参加されるすべての活動にリスクが内在することを慎重に考慮し、イベントへの参加または出席を選択する前に合理的な保護措置を講じることに同意するものとします。 お客様は、ご自身の行動とそれに伴うすべての結果に対して一切の責任を負うものとします。 お客様は、法律で認められる最大限の範囲にて、ご自身の行動と出席に対する責任を負うことに同意するものとします。 GitHub は、イベントで起こり得るいかなる負傷や事故に対して一切の責任を負いません。

### [責任の免除](#release-of-liability) ###

お客様(お客様自身、ご相続人、個人代理人、譲受人、お客様に代わって申し立てを行う他の方)は、GitHub およびその親会社、子会社、関連会社、役員、取締役、パートナー、株主、会員、代理業者、従業員、ベンダー、スポンサー、ボランティアに対し、イベントの出席に起因、伴う、関連するすべての申し立て、要求、請求権、訴因、損害、損失、費用(訴訟費用および合理的な弁護士費用を含む)を解除、放免、免除し、GitHub を告訴しないことを約束するものとします。 この通知は、GitHub に重大な過失があるか、意図的な不正行為に関与している場合、適用されません。

### [補償](#indemnity) ###

お客様は、GitHub、その親会社、子会社、関連会社、役員、取締役、従業員、代理業者、代表者に対し、イベントの出席または行為に起因、関連、関係するいかなる第三者の申し立てまたは要求(経費、責任、訴訟費用を含む)から免責して保護することに同意するものとします。

[5. 契約終了](#5-termination)
----------

GitHub は、いかなる理由を問わず、いかなる通知義務や責任を負うことなく、イベントに参加する許可を取り消したり、イベントへの参加を禁止または制限したりする権利を留保します。 イベントの参加が終了した場合、このイベント条件の第 4 条の全体が引き続き適用されます。

[6. 法および裁判地の選択](#6-choice-of-law-and-venue)
----------

抵触法の規定にかかわらず、カリフォルニア州法が、本イベント条件、および申し立て、お客様と GitHub の間で生じる訴因または紛争 (以下「申し立て」といいます) に適用されます。 いずれかの当事者が提起する任意の申し立てに関して、お客様は、カリフォルニア州サンフランシスコ郡の連邦裁判所および州裁判所専属管轄権に従うものとし、これらの裁判所の専属管轄権に同意するものとします。

[7. その他の条件](#7-miscellaneous-terms)
----------

お客様は、お客様が GitHub の従業員、代表者、または代理人であると表明しないことに同意するものとします (実際に GitHub によって雇用されている場合は除きます)。

当社は、理由にかかわらず、責任も他の権利に影響を与えることもなく、イベントまたは関連する行事を随時キャンセルする権利を有します。

GitHub において本条件の権利または規定を行使または実施できない場合でも、当該権利または規定を放棄するものとは見なされません。 本条件のいずれかの条項が裁判所により履行不能または無効と判断された場合であっても、当該条項は、イベント条件が有効かつ履行可能となるために必要な最小限度まで制限または除外されるものとします。

いかなるイベント出席者、講演者、出展者、スポンサーによって表現される意見は、GitHub によるものとは限りません。 すべての出席者、講演者、出展者、スポンサーは、すべてのプレゼンテーションの内容およびイベントで使用されるその他の資料に対してすべての責任を負うものとします。

GitHub は、独自の裁量で予告なくこのイベント規約を更新する権利を留保します。 このイベント条件は、すべてのイベント参加者(出席者、講演者、スポンサー、出展者、スタッフ、関係者 に適用されます。 このイベント条件を定期的に確認することをお勧めします。

このイベント条件は、2024 年 2 月 7 日に最終更新されました。
