GitHub 사망 사용자 정책 - GitHub 문서(function(){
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
4. GitHub 사망 사용자 정책

[Site policy](/ko/site-policy)
----------

GitHub 사망 사용자 정책
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/other-site-policies/github-deceased-user-policy)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fother-site-policies%2Fgithub-deceased-user-policy.md)

GitHub 사용자가 사망한 경우, 허가를 받은 개인과 협력하여 해당 계정의 콘텐츠에 어떤 일이 발생하는지 판정할 수 있습니다.

귀하가 사망한 사용자의 가장 가까운 친척이거나 [미리 지정된 승계자](/ko/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/maintaining-ownership-continuity-of-your-personal-accounts-repositories), 사망한 사용자에게 권한을 위임 받은 다른 개인(협력자 또는 비즈니스 파트너를 포함)에 해당하며 그들의 계정과 관련하여 요청하는 경우, 귀하는 [GitHub 지원 포털](https://support.github.com/)을 통해 당사에 연락할 수 있습니다. 포털에서 문의\*\*처를 클릭하고 \*\*메시지에 다음 정보를 제공합니다.

* 이름
* 연락처 정보
* 사망한 계정 보유자의 이름
* 사망한 계정 보유자의 GitHub 사용자 이름
* 사망한 계정 보유자와의 관계(GitHub.com에서 귀하가 계정 승계자로 지정되었는지 여부도 함께 기재하시기 바랍니다)
* 계정 승계자로 지정된 경우 GitHub 계정의 사용자 이름
* 귀하가 요청하는 작업(예: 공용 리포지토리 이전, 계정 청구 취소)

귀하의 요청을 받게 되면 GitHub는 귀하의 요청을 처리할 수 있는 적절한 권한이 있는지 확인하기 위해 사진이 부착된 신분증 사본, 사망 증명서 사본 및 사망한 사용자의 계정과 관련하여 역할을 수행할 권한이 귀하에게 있음을 확인하는 문서 등 추가적인 정보 요청에 대한 후속 조치를 취할 수 있습니다.

귀하가 요청서에 제공한 정보는 [개인정보취급방침](/ko/site-policy/privacy-policies/github-general-privacy-statement)에 따라 수집되며 당사는 법적 의무를 준수하고 분쟁을 해결하는 데 필요한 경우에만 해당 정보를 보유합니다.
