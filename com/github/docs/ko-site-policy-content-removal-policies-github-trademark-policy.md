GitHub 상표 정책 - GitHub 문서(function(){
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
3. [콘텐츠 제거 정책](/ko/site-policy/content-removal-policies)
4. GitHub 상표 정책

[Site policy](/ko/site-policy)
----------

이 기사에서

GitHub 상표 정책
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/content-removal-policies/github-trademark-policy)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Fcontent-removal-policies%2Fgithub-trademark-policy.md)

이 기사에서
----------

* [GitHub 상표 정책 위반인 것은 무엇입니까?](#what-is-a-github-trademark-policy-violation)

* [GitHub 상표 정책 위반이 아닌 것은 무엇입니까?](#what-is-not-a-github-trademark-policy-violation)

* [GitHub는 상표 정책 위반 신고에 어떻게 대응합니까?](#how-does-github-respond-to-reported-trademark-policy-violations)

* [상표 정책 위반을 신고하려면 어떻게 해야 합니까?](#how-do-i-report-a-trademark-policy-violation)

* [상표 정책 위반을 신고할 때 어떤 정보가 필요합니까?](#what-information-is-required-when-reporting-trademark-policy-violations)

[GitHub 상표 정책 위반인 것은 무엇입니까?](#what-is-a-github-trademark-policy-violation)
----------

회사 또는 사업체 이름, 로고 또는 기타 상표가 보호되는 자료를 브랜드 또는 사업 제휴와 관련하여 다른 사람을 오도하거나 혼동시킬 수 있는 방식으로 사용하는 것은 상표 정책 위반으로 간주될 수 있습니다.

[GitHub 상표 정책 위반이 아닌 것은 무엇입니까?](#what-is-not-a-github-trademark-policy-violation)
----------

다른 자의 상표를 상표가 부여된 제품 또는 서비스와 무관한 방식으로 사용하는 것은 상표 정책 위반이 아닙니다. GitHub 사용자 이름은 선착순으로 사용할 수 있으며, 예약할 수 없습니다. 등록된 상표와 동일한 사용자 이름을 가진 GitHub 계정은 그 자체로는 반드시 GitHub 상표 정책 위반이라 할 수 없습니다.

[GitHub는 상표 정책 위반 신고에 어떻게 대응합니까?](#how-does-github-respond-to-reported-trademark-policy-violations)
----------

GitHub는 연방 또는 국제 상표 등록 보유자로부터 상표 정책 위반 신고를 접수하면 계정을 검토하고 다음 조치를 취할 수 있습니다.

* 상표의 무단 사용을 통해 다른 사람을 오도하려는 명백한 의도가 있는 경우, GitHub는 해당 계정을 정지시키고 계정 보유자에게 알립니다.
* GitHub는 계정이 사용자를 혼동시키는 것으로 보이지만 상표 등록된 제품 또는 서비스로 가장할 의도가 없다고 판단하는 경우, 잠재적 혼동을 제거할 기회를 계정 보유자에게 제공합니다. 상표 보유자의 활성 사용을 위해 사용자 이름을 해제할 수도 있습니다.

[상표 정책 위반을 신고하려면 어떻게 해야 합니까?](#how-do-i-report-a-trademark-policy-violation)
----------

등록 상표 보유자는 [상표 정책 위반 신고 제출](https://support.github.com/contact/trademark-policy)을 통해 상표 정책 위반을 GitHub에 신고할 수 있습니다. 상표 관련 요청을 제출할 때는 회사 이메일을 사용하고, 빠르게 답변할 수 있도록 아래에 요청된 정보를 모두 포함해 주십시오. 또한 해당 계정이 왜 귀하의 상표와의 혼동을 유발할 수 있는지 또는 해당 계정이 귀하의 상표를 어떻게 약화 또는 손상시키는지 명확히 설명해 주십시오.

[상표 정책 위반을 신고할 때 어떤 정보가 필요합니까?](#what-information-is-required-when-reporting-trademark-policy-violations)
----------

상표 정책 위반을 조사할 수 있도록 다음 정보를 모두 포함해 주십시오.

* 신고된 계정의 사용자 이름

* 귀사의 회사명

* 귀사의 GitHub 계정(있는 경우)

* 회사 웹 사이트

* 상표 등록된 단어, 상징 등

* 상표 등록 번호

* 상표 등록 기관(예: USPTO)

* 혼동에 대한 설명(예: 구체적인 콘텐츠 또는 행위의 설명을 포함하여 귀사로 가장)

* 요청하는 조치(예: 위반 계정의 제거 또는 상표 등록된 사용자 이름을 기존 회사 계정으로 이전)

* 다음 진술이 포함되어야 합니다. "저는 위에 설명한 상표의 사용이 상표 소유자 또는 그 대리인 또는 법률의 허가를 받지 않았다고 선의로 믿습니다. 저는 기명적 사용 및 기타 공정 사용을 고려했습니다."

* 다음 진술도 포함되어야 합니다. "저는 이 통지의 정보가 정확하며, 제가 침해를 주장하는 독점적 권리의 상표 소유자이거나 소유자를 대신하여 행위할 권한을 부여받았음을 맹세하며 위증 시 처벌을 받겠습니다."

* 물리적 또는 전자 서명을 포함하기.

* 참고: 연방 또는 국제 상표 등록 번호가 필요합니다. 신고하는 이름이 등록 상표가 **아닌** 경우(예: 정부 기관 또는 비영리 단체), 다음을 알려 주세요.

  * 귀하의 성명
  * 직책
  * 주소
  * 전화 번호
  * 이메일(회사 도메인의 이메일이어야 합니다)
