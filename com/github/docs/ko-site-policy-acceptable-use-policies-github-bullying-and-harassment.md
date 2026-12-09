GitHub 따돌림 및 괴롭힘 방지 정책 - GitHub 문서(function(){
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
4. 따돌림 및 괴롭힘 방지 정책

[Site policy](/ko/site-policy)
----------

GitHub 따돌림 및 괴롭힘 방지 정책
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-bullying-and-harassment)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-bullying-and-harassment.md)

GitHub는 직접적이든 아니면 금지된 행위에 타인이 가담하도록 독려하든 간에 어떠한 유형의 괴롭힘, 따돌림 또는 학대도 용납하지 않습니다. 여기에는

* 개인을 표적으로 한 공격
* 학대나 마찬가지인 방식으로 [문제](/ko/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users) 활동을 늘리거나 조정하는 행위
* 플랫폼 주변에 있는 다른 사용자를 위협하는 방식으로 뒤따라가는 행위
* 다른 사람을 향해 성적인 접근 또는 발언을 하는 행위
* 갈등을 일으키거나 진지한 토론을 저해하는 방식으로 대화에 불성실하게 참여하는 행위
* GitHub 직원 또는 사용자가 취한 중재 조치를 피하기 위해 특별히 대체 계정을 만드는 행위

달갑지 않은 모든 행동이 반드시 괴롭힘으로 간주되는 것은 아닙니다. 예를 들어, 다른 사용자의 의견에 동의하지 않거나 그들의 의견에 반대하는 것은 GitHub 플랫폼에서 괴롭힘의 수준으로 판정되지 않을 수 있습니다. 또한 공인이나 공공 프로젝트 또는 공익 주제에 대한 비판을 공유하는 것이 반드시 이 정책의 범위에 해당하는 것은 아닙니다. 그러나 이러한 활동은 여전히 다른 사용자의 경험을 방해하는 행위에 관한 GitHub의 제한을 위반할 소지가 있으므로 다른 사용자 및 플랫폼과 소통하는 방식에 주의하는 것이 좋습니다.
