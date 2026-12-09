다른 사용자의 경험을 방해하는 GitHub - GitHub 문서(function(){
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
4. 다른 사용자의 경험 방해

[Site policy](/ko/site-policy)
----------

다른 사용자의 경험을 방해하는 GitHub
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-disrupting-the-experience-of-other-users.md)

커뮤니티의 일원이 된다는 것은 귀하의 행동이 다른 사람들에게 어떻게 영향을 미치는지 인식하고 사람들은 물론, 그들이 의존하는 플랫폼과 의미 있고 생산적인 상호 작용에 참여하는 것을 포함합니다.

우리는 다른 사용자의 경험을 유의미하게 또는 지속적으로 방해하는 행동을 허용하지 않습니다. 여기에는

* 주제에서 벗어난 댓글 게시
* 비어 있거나 의미 없는 이슈 또는 끌어오기 요청 열기
* 단기간 내 대량의 계정 또는 리포지토리에 별표 표시 및/또는 팔로우
* 무의미하거나 관련 없는 코드 검토 작성
* 다른 사용자에게 과도한 알림을 유발하는 방식으로 플랫폼 기능에 관여
* 서비스 중단을 유발하는 방식으로 다른 플랫폼 기능을 사용

당사는 유지 관리자가 개별적으로 자신의 프로젝트를 조정할 것을 권장하지만 GitHub 직원은 이러한 유형의 행동에 관여하는 계정에 대해 추가적인 제한 조치를 취할 수 있습니다.

상기의 행위는 [사용 제한 정책](/ko/site-policy/acceptable-use-policies/github-acceptable-use-policies)의 기타 제한 사항을 위반할 수도 있습니다. 예를 들어, 활동의 성격과 경중에 따라 [괴롭힘 및 희롱](/ko/site-policy/acceptable-use-policies/github-bullying-and-harassment) 수준까지 올라갈 수 있습니다.
