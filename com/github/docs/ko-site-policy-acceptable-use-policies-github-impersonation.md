GitHub 가장 행위 금지 방침 - GitHub 문서(function(){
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
4. 가장 행위

[Site policy](/ko/site-policy)
----------

GitHub 가장 행위 금지 방침
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-impersonation)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-impersonation.md)

귀하는 귀하의 신원이나 다른 사람 또는 조직과의 관계를 허위로 진술해서는 안 됩니다. 여기에는 타인을 오도하거나 기만하는 방식으로 다음 중 한 가지를 수행하는 행위가 포함됩니다.

* 다른 사용자의 아바타 또는 그 외 개인 프로필 정보를 복사하는 행위
* 다른 사용자의 이메일 주소로 콘텐츠를 게시하는 행위
* 기만적으로 유사한 사용자 이름, 조직 이름 또는 그 외 네임스페이스를 사용하는 행위
* 다른 사용자의 토큰 또는 자격 증명을 사용하여 계정이나 조직에 액세스하는 행위
* 다른 개인 또는 단체로 행세하는 행위

가장 행위(사칭)는 괴롭힘의 한 형태에 속하며 이 방침을 위반하면 귀하의 계정에 액세스하지 못할 수도 있습니다.

사용자 이름이 다른 것과 비슷하다고 해서 반드시 가장(사칭)으로 간주되는 것은 아닙니다. GitHub는 컨텍스트(배경 정보)를 고려합니다. 예를 들어 [잘못된 정보 또는 허위조작 정보](/ko/site-policy/acceptable-use-policies/github-misinformation-and-disinformation)에 대한 주장과 관련된 판례에서 인정하는 것처럼 GitHub는 대체로 [사용 제한 정책](/ko/site-policy/acceptable-use-policies/github-acceptable-use-policies)에 부합하는 패러디와 풍자를 허용합니다.
