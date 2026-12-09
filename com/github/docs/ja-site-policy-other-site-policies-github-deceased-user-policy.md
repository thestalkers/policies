GitHub の死亡ユーザー ポリシー - GitHubドキュメント(function(){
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
4. GitHub の死亡ユーザー ポリシー

[Site policy](/ja/site-policy)
----------

GitHub の死亡ユーザー ポリシー
==========

Markdownをコピー

Markdownをコピー任意の LLM で使用する[マークダウンとして表示 (新しいタブで開きます)別のタブでページを開く](/api/article/body?pathname=/ja/site-policy/other-site-policies/github-deceased-user-policy)[Copilotに問い合わせる (新しいタブで開きます)Copilot Chatで直接開く](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fja%2Fsite-policy%2Fother-site-policies%2Fgithub-deceased-user-policy.md)

GitHub ユーザーが死亡した場合、当社は、権限を与えられた人と協力してそのアカウントのコンテンツをどうするかを判断します。

死亡したユーザーの近親者、[事前指定された後継者](/ja/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories)、または権限を与えられたその他の人 (コラボレーターやビジネス パートナーが含まれる可能性があります) が故人のアカウントに関する要求を行う場合は、[GitHub Support ポータル](https://support.github.com/)を通じて当社にご連絡ください。 ポータルで **[お問い合わせ]** をクリックし、メッセージに次の情報を入力してください。

* 名前
* 連絡先情報
* 死亡したアカウント所有者の名前
* 死亡したアカウント所有者の GitHub ユーザー名
* 死亡したアカウント所有者との関係 (自身が GitHub.com でアカウント後継者として指定されているかどうかを記入してください)
* アカウント後継者として指定されている場合は、自身の GitHub アカウントのユーザー名
* 要求の内容 (パブリック リポジトリの移転やアカウントに対する請求の取り消しなど)

当社は要求を受け取ったら、当社に要求の処理が適切に許可されることを確認するために、さらに追加の情報 (要求者の写真付き ID のコピー、死亡証明書のコピー、死亡したユーザーのアカウントに関する措置を要求者に許可することを確認する書類など) を要求する場合があります。

要求の際に提供された情報は、当社の[プライバシーに関する声明](/ja/site-policy/privacy-policies/github-general-privacy-statement)に従って収集されます。当社は、法的義務を遵守し、紛争を解決するために必要な場合にのみ、この情報を保持します。
