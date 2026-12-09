GitHub 신상 털기 및 프라이버시 침해 - GitHub 문서(function(){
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

사이드바 축소

사이드바 확장

1. [홈](/ko)
2. [사이트 정책](/ko/site-policy)
3. [사용 제한 정책](/ko/site-policy/acceptable-use-policies)
4. 신상 털기 및 프라이버시 침해

[Site policy](/ko/site-policy)
----------

GitHub 신상 털기 및 프라이버시 침해
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-doxxing-and-invasion-of-privacy.md)

타인의 개인 정보를 게시하지 마십시오. 여기에는

* 개인 비공개 이메일 주소
* 전화번호
* 실제 주소 또는 기타 개인 위치 정보
* 은행 계좌 정보 또는 신용 카드 번호
* 사회보장번호/주민등록번호
* 암호
* 유권자 정보
* 의료 정보 및 개인 생체 데이터
* 안전 또는 보안상의 위험을 초래할 수 있는 기타 개인 정보

주체의 동의 없이 촬영 또는 배포된 사진이나 동영상과 같은 기타 정보는 프라이버시 침해로 간주될 수 있습니다. 특히 협박이나 괴롭힘의 경우처럼 그러한 자료가 주체에게 안전상의 위험을 초래하는 경우에는 더욱 그렇습니다.

GitHub는 보고된 콘텐츠가 다른 곳에서 공개적으로 사용 가능한지 여부는 물론, 컨텍스트도 고려합니다. 그러나 공개적으로 사용 가능한 콘텐츠를 공유하는 것은 이 정책의 위반으로 간주될 수 없으며, 타인을 괴롭히거나 그 외 모욕 행위를 조장할 의도로 정보를 공유하는 경우 이는 [괴롭힘 및 희롱](/ko/site-policy/acceptable-use-policies/github-bullying-and-harassment)에 대한 당사의 금지 규정을 위반할 수 있습니다.

자세한 내용 또는 위반 사항을 보고하는 방법을 알아보려면 [개인 정보 제거 정책](/ko/site-policy/content-removal-policies/github-private-information-removal-policy) 및 [학대 사례 신고](/ko/communities/maintaining-your-safety-on-github/reporting-abuse-or-spam) 지침을 참조하세요.
