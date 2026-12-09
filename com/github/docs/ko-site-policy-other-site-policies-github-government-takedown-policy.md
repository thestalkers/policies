GitHub 정부 게시 중단 정책 - GitHub 문서(function(){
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
3. [다른 사이트 정책](/ko/site-policy/other-site-policies)
4. GitHub 정부 게시 중단 정책

[Site policy](/ko/site-policy)
----------

이 기사에서

GitHub 정부 게시 중단 정책
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/other-site-policies/github-government-takedown-policy)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

이 기사에서
----------

* [이것은 무엇인가요?](#what-is-this)

* [정부 게시 중단 요청 제출 방법](#how-to-submit-a-government-takedown-request)

* [정부의 완전 게시 중단 요청을 받게 되면 어떻게 되나요?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [게시 중단 알림을 공개적으로 게시하는 이유는 무엇입니까?](#why-do-we-publicly-post-takedown-notices)

* [당사가 정부 게시 중단 리포지토리에 알림을 게시한다면 이는 무엇을 의미하나요?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [GitHub 서비스 약관 위반에 따른 정부 게시 중단](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [투명성 보고](#transparency-reporting)

[이것은 무엇인가요?](#what-is-this)
----------

GitHub는 때때로 해당 지역 관할권에서 불법 자료로 신고된 콘텐츠를 제거하라는 정부의 요청을 받습니다. 당사는 이러한 법률에 항상 동의하는 것은 아니지만 해당 관할권의 사용자가 GitHub에 계속 액세스하여 협업하고 소프트웨어를 빌드할 수 있도록 정부 관리로부터 완전 게시 중단 요청을 받을 경우 콘텐츠를 차단해야 할 수 있습니다.

[정부 게시 중단 요청 제출 방법](#how-to-submit-a-government-takedown-request)
----------

정부 공무원 자격으로 본 정책에 따라 콘텐츠 게시 중단을 요청하고자 하시는 경우 당사의 [정부 게시 중단 요청 양식(Government Takedown Requests Form)](https://support.github.com/contact/government-takedown)을 사용해 요청을 제출해 주시면 됩니다.

완전한 요청으로 간주되려면 요청이 반드시 다음 요건을 충족해야 합니다.

* 관련 정부 기관의 요청 또는 통지를 받아야 합니다.
* 요청 또는 통지에서 불법 콘텐츠를 식별해야 합니다.
* 요청 또는 통지에서 해당 관할권 내 불법 행위의 판단 근거(법률 또는 법원 명령)를 명시해야 합니다.

[정부의 완전 게시 중단 요청을 받게 되면 어떻게 되나요?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

불법 콘텐츠를 식별하고 불법 행위의 판단 근거를 명시한 관련 정부 기관으로부터 통지를 받게 되면 당사는

* 영향을 받는 사용자에게 법을 위반한 것으로 의심되는 특정 콘텐츠를 알리고 이 요청은 적법한 게시 중단 요청임을 알립니다.
* 영향을 받는 사용자가 그러한 알림의 일환으로 해당 결정에 대해 이의를 제기할 수 있도록 허용합니다.
* 가능하다면 게시 중단의 지리적 범위를 제한하고 이를 알림의 일부로 포함합니다.
* 퍼블릭 [정부 테이크다운 리포지토리](https://github.com/github/gov-takedowns)에서 테이크다운으로 이어진 공식 요청을 게시합니다.

[게시 중단 알림을 공개적으로 게시하는 이유는 무엇입니까?](#why-do-we-publicly-post-takedown-notices)
----------

GitHub는 인터넷 검열에 대해 우려하고 있으며 구체적이고 지속적인 수준의 투명성이 좋은 거버넌스에 필수적이라고 믿습니다. 알림을 공개적으로 게시함으로써 GitHub에서 보류 중인 콘텐츠와 그 이유를 일반 대중에게 더 잘 알릴 수 있습니다. GitHub는 표현의 자유를 위축시킬 소지가 있음을 문서화하기 위해 게시 중단 알림을 게시합니다.

[당사가 정부 게시 중단 리포지토리에 알림을 게시한다면 이는 무엇을 의미하나요?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

당사가 지정된 날짜에 알림을 받았다는 의미입니다. 이는 해당 콘텐츠가 불법이거나 잘못된 것임을 의미하지 *않습니다*. 이는 알림에서 신원이 식별된 사용자가 잘못된 행동을 했음을 의미하지 *않습니다*. GitHub는 사용자가 제기하는 청구의 가치에 관한 판단을 내리거나 묵시하지 않습니다. GitHub는 이러한 알림과 요청을 오로지 정보 제공 목적으로만 게시합니다.

[GitHub 서비스 약관 위반에 따른 정부 게시 중단](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

경우에 따라 GitHub는 정부 관리로부터 GitHub 서비스 약관 위반에 관한 보고를 받습니다. GitHub는 다른 사람이 보고한 서비스 약관 위반을 처리하는 것처럼 이러한 위반을 처리합니다. 그러나 당사는 영향을 받는 사용자에게 해당 보고서가 정부에서 제공되었음을 알리고 다른 경우와 마찬가지로 이의를 제기할 기회를 허용합니다.

[투명성 보고](#transparency-reporting)
----------

당사는 `github/gov-takedowns` 리포지토리에 정부의 테이크다운 통지를 게시할 뿐만 아니라 투명성 보고서에서도 이에 대해 보고합니다. 또한 GitHub의 서비스 약관 위반에 따른 정부 게시 중단에 관한 투명성 보고서에서 추적 및 보고를 진행합니다.
