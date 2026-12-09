GitHub の行政機関による削除のポリシー - GitHubドキュメント(function(){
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
4. GitHub の行政機関による削除のポリシー

[Site policy](/ja/site-policy)
----------

この記事で

GitHub の行政機関による削除のポリシー
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/other-site-policies/github-government-takedown-policy)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

この記事で
----------

* [この内容は?](#what-is-this)

* [行政機関による削除要求を送信する方法](#how-to-submit-a-government-takedown-request)

* [行政機関から要件を満たす削除要求を受け取った際の対応は?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [削除の通知を投稿して公開する理由は?](#why-do-we-publicly-post-takedown-notices)

* [gov-takedowns リポジトリに通知を投稿することの意味は?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [GitHub のサービス条件の侵害に基づいた行政機関からの削除要求](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [透明性の報告](#transparency-reporting)

[この内容は?](#what-is-this)
----------

ときどき、GitHub は、行政機関から、地域の法律によって違法となるコンテンツを削除するよう要求を受けることがあります。 当社は、これらの法律に常に同意するわけではありませんが、公務員から要件を満たした要求を受けた場合、該当する管轄区域のユーザーが GitHub にアクセスして、コラボレーションしてソフトウェアの政策を行える状態を保つため、コンテンツをブロックする必要があることがあります。

[行政機関による削除要求を送信する方法](#how-to-submit-a-government-takedown-request)
----------

政府関係者が、このポリシーに基づいてコンテンツの削除を要求する場合は、[行政機関による削除要求フォーム](https://support.github.com/contact/government-takedown)を使用して要求を送信できます。

要求が完全であると見なされるには、以下の条件を満たしている必要があります。

* 適切な公の行政機関からのものであること
* 違法なコンテンツを同定していること
* 自らの管轄区域において違法である典拠 (法律または裁判所の命令) を明記していること

[行政機関から要件を満たす削除要求を受け取った際の対応は?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

適切な公の行政機関から、違法なコンテンツを示し、違法性の根拠を明記した通知を受け取った場合、当社は以下のように対応します。

* 影響を受けるユーザーに対し、違法の疑いがある指定されたコンテンツを通知し、これが法的な削除要求であることを知らせる
* 影響を受けるユーザーに対し、異議の申し立てを認めることを通知に含める
* 可能な場合は、削除の地理的範囲を制限し、これを通知に含める
* 削除の原因となった正式な要求を、パブリック [gov-takedowns リポジトリ](https://github.com/github/gov-takedowns)に投稿する

[削除の通知を投稿して公開する理由は?](#why-do-we-publicly-post-takedown-notices)
----------

当社はインターネットの検閲について懸念しており、その時点における具体的な段階について透明性を保つことが、良好な運営のために不可欠であると信じています。 通知を投稿して公開することのより、GitHub で取り下げられているコンテンツを、その理由について一般によりよく伝えることができます。 当社は、言論抑制の可能性を記録するため、削除の通知を投稿します。

[gov-takedowns リポジトリに通知を投稿することの意味は?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

リポジトリに通知を投稿することは、そこに示された日付に当社が通知を受け取ったことを意味します。 これは、コンテンツが違法であることや誤っていることを意味\_するものではありません\_。 これは、通知で識別されたユーザーが何か間違ったことを行ったことを意味\_するものではありません\_。 当社は、削除を要求する行政機関の主張の正しさについて、いかなる判断をも下さず、またそれを暗示することもしません。 当社はこれらの通知や要求を、情報提供のみを目的として投稿します。

[GitHub のサービス条件の侵害に基づいた行政機関からの削除要求](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

GitHub は、GitHub のサービス条件の侵害の報告を政府関係者から受けることがあります。 当社では、それらの侵害を、他の人々からのサービス条件の侵害についての報告と同様に対処します。 ただし、影響を受けるユーザーに、報告は行政機関からあったことを通知し、他のケースと同様に、ユーザーに対して訴える機会を与えます。

[透明性の報告](#transparency-reporting)
----------

行政機関による削除要求の通知を `github/gov-takedowns` リポジトリに投稿することに加え、当社ではそれらを透明性レポートにおいて報告します。 また、当社は GitHub サービス条件の侵害に基づいた行政機関による削除要求を、透明性レポートにおいて追跡・報告します。
