GitHub 폭력의 위협 및 불필요하게 폭력적인 콘텐츠 - GitHub 문서(function(){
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
4. 폭력의 위협 및 불필요하게 폭력적인 콘텐츠

[Site policy](/ko/site-policy)
----------

GitHub 폭력의 위협 및 불필요하게 폭력적인 콘텐츠
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-threats-of-violence-and-gratuitously-violent-content.md)

폭력 행위를 조직, 조장, 장려, 위협 또는 선동하는 데 GitHub를 사용해서는 안 됩니다. 인간 또는 동물을 상대로 한 폭력 또는 신체적 위해를 묘사하거나 미화하는 콘텐츠를 게시해서는 안 됩니다. 여기에는

* 다른 개인이나 집단에 대한 폭행, 위해, 성폭력 또는 살해 위협
* 자신이나 다른 개인, 집단 또는 동물을 향한 폭력을 미화하거나 그러한 폭력의 생생한 묘사가 포함된 텍스트, 이미지 또는 오디오 콘텐츠 게시
* 다른 개인의 자해를 조장

GitHub는 폭력적인 콘텐츠를 무차별적으로 또는 프로필 아바타나 이슈 의견과 같이 다른 사용자기 피하기 힘든 방식으로 게시하는 것을 허용하지 않습니다. 그러나 GitHub는 교육적 목적이나 다큐멘터리 목적, 창의적 저작물 또는 역사적 사건의 묘사의 경우와 같이 폭력적 콘텐츠를 게시할 정당한 이유가 있을 수 있다는 것을 이해합니다. 이러한 경우, 명확한 경고 또는 책임의 부인은 사용자가 이러한 콘텐츠와 상호 작용할지 여부에 관해 정보에 근거한 결정을 내리는 데 도움이 될 수 있습니다. 그럼에도 불구하도 GitHub는 이러한 콘텐츠의 가시성을 상호 작용을 선택한 사용자로 제한하는 결정을 내릴 수 있습니다.
