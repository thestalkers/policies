GitHub 외설적 콘텐츠 - GitHub 문서(function(){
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
4. 외설적 콘텐츠

[Site policy](/ko/site-policy)
----------

GitHub 외설적 콘텐츠
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

GitHub는 [미성년자가 관련된 경우](/ko/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse)를 포함하여 다른 개인에 대한 성 착취 또는 학대와 관련된 콘텐츠를 용인하지 않습니다. GitHub는 성욕을 자극하거나 충격적인 반응을 부추기는 것 외에는 목적이 없거나 거의 없는 성적 주제를 다루거나 성적으로 도발적인 콘텐츠를 허용하지 않으며, 특히 이 콘텐츠가 프로필 또는 기타 소셜 컨텍스트에 배치되어 증폭되는 경우를 허용하지 않습니다. 여기에는

* 포르노 콘텐츠
* 동의 없는 은밀한 성적 이미지
* 사진, 동영상, 애니메이션, 그림, 컴퓨터 생성 이미지 또는 텍스트 기반 콘텐츠를 포함한 성 행위의 상세한 묘사

GitHub는 누드 또는 성 관련 콘텐츠가 모두 외설적인 것은 아니라는 점을 인정합니다. GitHub는 예술, 교육, 역사 또는 언론 맥락에서 또는 피해자 옹호와 관련이 있는 시각적 및/또는 텍스트 묘사를 허용할 수 있습니다. 경우에 따라 책임의 부인이 프로젝트의 맥락을 전달하는 데 도움이 될 수 있습니다. 그러나 GitHub는 사용자에게 콘텐츠를 보기 전에 옵트인 옵션을 제공하여 콘텐츠를 제한하기로 선택할 수 있음을 이해하시기 바랍니다.
