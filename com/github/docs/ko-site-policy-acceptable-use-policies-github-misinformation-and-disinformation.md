GitHub 잘못된 정보 및 허위 정보 방침 - GitHub 문서(function(){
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
4. 허위 정보 정책

[Site policy](/ko/site-policy)
----------

GitHub 잘못된 정보 및 허위 정보 방침
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-misinformation-and-disinformation)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-misinformation-and-disinformation.md)

귀하는 정확하지 않거나 거짓(잘못된 정보)이거나 기만적의 의도가 있는(허위 정보) 정보인지 여부에 관계없이 현실에 대한 왜곡된 견해를 나타내는 콘텐츠로서 일반 대중에게 피해를 입힐 가능성이 있거나 또는 누구나 자유롭고 열린 사회에 참여할 공정하고 평등한 기회를 저해할 가능성이 있는 콘텐츠를 게시할 수 없습니다. 여기에는 다음이 포함됩니다.

* 공중 보건 또는 안전을 위협하는 주장으로서 부정확하거나 과학적 근거가 없는 의학적 주장
* 공익을 저해할 수 있는 방식으로 사실을 오도하거나 기만할 가능성이 있는 조작된 시청각 미디어
* 개인의 시민 활동 참여 능력을 저해할 수 있는 허위 콘텐츠 또는 사실을 오도하는 콘텐츠
* 특정 집단에 속한 사람들에 대한 증오 또는 표적 괴롭힘을 조장할 수 있는 근거 없는 주장

당사는 여러 가지 아이디어, 관점 및 경험의 표현에 적극 참여할 것을 권장하며, 개인 계정이나 관찰에 대해 이의를 제기할 수 없습니다. GitHub는 일반적으로 당사의 [사용 제한 정책](/ko/site-policy/acceptable-use-policies/github-acceptable-use-policies)에 부합하는 패러디와 풍자를 허용하며, 정보를 받고 이해하는 방식에서 맥락(컨텍스트)을 중요하게 생각합니다. 이 정책에 따라 콘텐츠를 검토할 때 GitHub는 콘텐츠에 명확한 고지 사항이 명시되었는지 여부, 신뢰할 수 있는 출처에 대한 인용 여부, 또는 공유 중인 정보의 정확성을 명확히 밝히고 있는 그 밖의 세부 정보가 콘텐츠에 포함되어 있는지 여부 등 시청자를 안내하는 데 도움이 될만한 각종 요인의 영향을 고려합니다.
