GitHub 로고 정책 - GitHub 문서(function(){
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
4. GitHub 로고 정책

[Site policy](/ko/site-policy)
----------

GitHub 로고 정책
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/other-site-policies/github-logo-policy)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fother-site-policies%2Fgithub-logo-policy.md)

일부 시나리오에서는 귀사의 웹 사이트 또는 제3자 애플리케이션에 GitHub 로고를 추가할 수 있습니다. 로고 사용에 대한 자세한 내용 및 구체적인 지침은 [GitHub 로고 및 사용 페이지](https://github.com/logos)를 참조하세요.

또한 octocat을 개인 아바타로 사용하거나 웹 사이트에서 사용하여 GitHub 계정에 연결할 수 있지만 회사나 현재 빌드 중인 제품에는 사용할 수 없습니다. GitHub에서는 [Octodex](https://octodex.github.com/)에 광범위한 octocat 컬렉션을 제공합니다. Octodex에서 octocat을 사용하는 방법에 대한 자세한 내용은 [Octodex FAQ](https://octodex.github.com/faq/)를 참조하세요.
