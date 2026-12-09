GitHub 혐오 발언 및 차별 금지 방침 - GitHub 문서(function(){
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
4. 혐오 발언 및 차별 금지 방침

[Site policy](/ko/site-policy)
----------

GitHub 혐오 발언 및 차별 금지 방침
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-hate-speech-and-discrimination.md)

GitHub는 연령, 체구, 능력, 민족성, 젠더 정체성 및 표현, 경력(경험 수준), 국적, 외모, 인종, 종교, 성 정체성 또는 성적 지향 등 정체성을 근거로 하여 개인 또는 집단을 공격하거나 그들을 대상으로 증오심을 조장하는 발언을 용납하지 않습니다. 여기에는

* 상기의 신념이나 특성을 근거로 하여 개인 또는 집단을 조롱하거나 공격하거나 배제하는 행위
* 알려진 [테러리스트 또는 폭력적인 과격 단체](/ko/site-policy/acceptable-use-policies/github-terrorism-and-violent-extremism)와의 명백한 결연 또는 일체성을 과시하는 행위
* 증오 집단 또는 증오 기반 음모론을 지지하거나 조장하는 행위
* 증오를 의미하는 상징물(기호) 또는 이미지를 공유하는 행위
* 유해한 고정 관념, 비방 또는 비인격적 발언을 사용하는 행위
* 인지된 성별(젠더)에 근거하여 한 개인을 공격하는 행위
* 개 휘파람(Dog whistling) 행위, 또는 모욕 또는 증오심을 조장하기 위해 코드화되거나 암시적인 언어 및/또는 기호를 사용하는 행위

GitHub는 플랫폼의 모든 모욕 및 괴롭힘 사례를 심각하게 받아들이고 있으며, 특히 과거부터 그러한 모욕의 표적이 되었던 공동체에 지나치게 영향을 미치는 증오 기반 모욕 행위를 퇴치하기 위해 최선을 다하고 있습니다. 당사는 GitHub를 누구나 환대를 받고 안심할 수 있는 곳으로 만드는 것을 목표로 삼고 있습니다.
