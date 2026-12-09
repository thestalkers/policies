GitHub GPL 협력 약정 - GitHub 문서(function(){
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
3. [GitHub 회사 정책](/ko/site-policy/github-company-policies)
4. GitHub GPL 협력 약정

[Site policy](/ko/site-policy)
----------

GitHub GPL 협력 약정
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/github-company-policies/github-gpl-cooperation-commitment)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gpl-cooperation-commitment.md)

이 약정은 Git, Linux 커널 및 그 외 적용 라이선스에 따른 프로그램에 대한 GitHub 기여와 관련이 있습니다(정의를 보려면 끝까지 스크롤할 것).

당사는 회사를 위한 [템플릿](https://github.com/gplcc/gplcc/blob/master/Company/GPL%20Cooperation%20Commitment-Company-Template.md)을 기반으로 방침을 마련했습니다. 다른 회사, 개인 및 프로젝트가 이 약정을 채택하는 방법에 대해서는 [GPL 협력 약정 사이트](https://gplcc.github.io/gplcc/)를 참조하세요.

[당사의 약정](#our-commitment)
----------

적용 라이선스의 해지로 인해 발생하는 법적 절차 또는 청구(방어 조치 제외)를 제기하거나 계속 소추하기 전에 GitHub는 적용 라이선스를 위반한 혐의를 받는 개인 또는 단체("귀하")에게 GPL 버전 3을 출처로 한 다음의 구제 및 복원 관련 조항을 확대 적용할 것을 약정합니다. 여기서 사용된 '이 라이선스'라는 용어는 현재 중인 시행 중인 특정 적용 라이선스를 의미합니다.

그러나 이 라이선스의 모든 위반을 중단하면 특정 저작권자에게서 허여된 귀하의 라이선스는 (a) 저작권자가 라이선스를 명시적, 최종적으로 해지하지 않는 한(해지할 때까지) 임시로 복원되며 (b) 위반 중단 후 60일이 경과하기 전에 저작권자가 합당한 수단을 통해 해당 위반 사실을 귀하에게 통지하지 않을 경우에는 영구적으로 복원됩니다.

또한 특정 저작권자가 일부 합당한 수단을 통해 귀하에게 위반 사실을 알리는 경우, 해당 저작권자로부터 (저작물에 대한) 이 라이선스의 위반을 통지 받은 것이 이번이 처음일 경우 그리고 그러한 통지를 받은 후 30일 이내에 위반 사항을 시정하는 경우, 특정 저작권자에게서 허여된 귀하의 라이선스는 영구적으로 복원됩니다.

GitHub의 이 약정은 GitHub 및 GitHub 저작권의 양수인 또는 승계자에 대해 취소할 수 없고 구속력을 가지며 집행 가능한 계약을 의도합니다.

GitHub는 이 페이지 또는 후속 위치에 새 버전을 게시하여 이 약정을 수정할 수 있습니다.

용어 정의

'적용 라이선스'는 Free Software Foundation에서 발표한 GNU General Public License 버전 2(GPLv2), GNU Lesser General Public License 버전 2.1(LGPLv2.1) 또는 GNU Library General Public License 버전 2(LGPLv2)를 의미합니다.

'방어 조치'란 귀하 또는 귀하의 계열사가 시작한 이전 절차 또는 청구에 대한 응답으로 GitHub가 귀하에게 제기하는 법적 절차 또는 청구를 의미합니다.

'GitHub'란 GitHub, Inc.와 그 자회사를 의미합니다.

이 저작물은 Creative Commons Attribution-ShareAlike 4.0 International 라이선스에 따라 제공됩니다.
