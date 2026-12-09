GitHub 이벤트 준수 사항 - GitHub 문서(function(){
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
3. [GitHub 약관](/ko/site-policy/github-terms)
4. GitHub 이벤트 준수 사항

[Site policy](/ko/site-policy)
----------

이 기사에서

GitHub 이벤트 준수 사항
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/github-terms/github-event-code-of-conduct)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fgithub-terms%2Fgithub-event-code-of-conduct.md)

이 기사에서
----------

* [준수 사항](#code-of-conduct)

* [사고 보고](#reporting-an-incident)

* [크레딧](#credit)

[준수 사항](#code-of-conduct)
----------

GitHub 이벤트(총칭하여 "이벤트")와 관련하여 GitHub에서 주최한 모든 이벤트 또는 활동을 포함하여 GitHub 이벤트에 참석함으로써 귀하는 다음과 같은 이벤트 준수 사항(이후 "준수 사항")을 읽고 이해했으며 이에 동의한다는 의사를 표시합니다. 본 준수 사항은 이벤트의 모든 참석자, 연설자, 전시업체, 스폰서, 주최자, 직원 및 자원봉사자(총칭하여 "이벤트 참가자")에게 적용됩니다.

GitHub는 모든 이벤트 참가자의 참여를 소중히 생각하고 모든 이벤트 참가자가 즐겁고 만족스러운 경험을 할 수 있는 이벤트를 만드는 것을 목표입니다. 따라서 모든 이벤트 참가자는 전체 이벤트 동안 다른 이벤트 참가자를 존중하고 배려해야 합니다.

GitHub는 연령, 성별, 성 정체성 및 표현, 성적 취향, 장애, 외모, 체구, 출신 민족, 인종, 종교, 국적 또는 경험 수준(숙련도)에 관계없이 모든 사람에게 긍정적이고 괴롭힘 없는 경험을 제공하기 위해 최선을 다하고 있습니다.

GitHub는 어떤 형태로든 이벤트 참가자에 대한 괴롭힘을 용납하지 않으며, 이벤트 참가자가 신체적, 정서적 웰빙에 대해 위험을 느끼거나 불안해하거나 걱정하는 원인이 될 수 있는 어떠한 행위도 용납하지 않습니다. 모든 의사소통과 행동은 다양한 배경을 가진 사람을 포함한 전문 집단에 적합해야 합니다.

긍정적인 환경에 기여하는 권장 행동의 예는 다음과 같습니다.

* 환대와 포용의 언어를 사용
* 다양한 관점과 경험을 존중
* 건설적인 비평을 정중하게 수용
* 이벤트에서 모든 이에게 가장 좋은 것에 집중
* 다른 이와 이벤트 참가자에 대한 공감을 표시

허용되지 않는 행동(다음을 포함하지만, 이에 국한되지 않음):

* 성적인 언어나 이미지의 사용
* 부적절한 신체 접촉, 성적 관심 또는 접근
* 유해물 게시(트롤링), 모욕 또는 경멸적인 말이나 행동
* 이벤트 참가자에 대한 인신 공격 또는 정치적 공격
* 이벤트와 관련하여 GitHub에서 주최한 대화 또는 기타 이벤트나 활동의 지속적인 방해
* 이벤트 참가자에 대한 협박, 스토킹, 팔로우 또는 괴롭힘
* 동의 없이 이벤트 참가자의 사진 촬영 또는 녹화
* 농담조 또는 비꼬는 말투 등으로 행하는 모든 종류의 괴롭힘
* 합리적인 소견상, 전문 집단에 부적절한 그 밖의 행동

각 이벤트 참가자는 자신의 행동을 전적으로 책임져야 합니다.

모두를 환대하는 친근한 공간을 조성하는 데 도움을 주셔서 감사합니다.

[사고 보고](#reporting-an-incident)
----------

괴롭힘을 당하거나 다른 사람이 괴롭힘을 당하고 있는 상황을 인지하거나 다른 문제가 있거나, 이벤트 참가자가 이 준수 사항을 위반하는 행위를 한다고 판단하는 경우 긴급한 상황이라면 현장 보안 책임자 또는 GitHub 직원에게 직접 도움을 요청하거나 긴급하지 않은 문제라면 [events@github.com](mailto:events@github.com)에 이메일을 보내 알려주시기 바랍니다. 생명을 위협하는 상황은 즉시 119로 전화하세요.

GitHub 직원은 이벤트 참가자가 보안 기관 또는 지역 사법 기관에 연락하거나 참가자를 안전한 곳으로 안내하거나 괴롭힘을 경험하는 이들이 이벤트 진행 중 안심할 수 있도록 기꺼이 도와줄 것입니다.

[크레딧](#credit)
----------

이 준수 사항의 일부는 Creative Commons Zero 라이선스에 따라 Ada Initiative 및 그 외 자원봉사자들이 만든 Geek Feminism 위키의 괴롭힘 방지 정책 예를 근거로 합니다.
