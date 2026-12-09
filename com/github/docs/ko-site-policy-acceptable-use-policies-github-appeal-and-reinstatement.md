GitHub 이의 제기 및 복원 - GitHub 문서(function(){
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
4. GitHub 이의 제기 및 복원

[Site policy](/ko/site-policy)
----------

이 기사에서

GitHub 이의 제기 및 복원
==========

마크다운 복사

마크다운 복사모든 LLM과 함께 사용[Markdown으로 보기 (새 탭에서 열기)다른 탭에서 페이지 열기](/api/article/body?pathname=/ko/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)[Copilot에게 질문하기 (새 탭에서 열기)Copilot Chat에서 직접 열기](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fko%2Fsite-policy%2Facceptable-use-policies%2Fgithub-appeal-and-reinstatement.md)

이 기사에서
----------

* [이의 제기 및 복원](#appeal-and-reinstatement)

* [이의 제기 및 복구란 무엇인가요?](#what-are-appeals-and-reinstatements)

* [운영 방식](#how-this-works)

* [투명성](#transparency)

[이의 제기 및 복원](#appeal-and-reinstatement)
----------

GitHub 및 npm 커뮤니티에서 개인 간의 상호 작용은 대부분 당사의 사용 제한 정책, 커뮤니티 지침 및 오픈 소스 약관에 포함되지만 이러한 정책의 위반 사례가 때때로 발생합니다. 이러한 상황이 발생할 때 GitHub 직원은 위반 사항을 해결하기 위해 사법 조치를 취해야 할 수도 있습니다. 그러나 때로 실수가 있을 수 있다는 것을 알고 있습니다. 경우에 따라서는 GitHub 직원이 취하거나 취하지 않은 조정 조치를 번복할 수 있는 근거가 존재할 수도 있습니다. 정책과 결과가 균등하게 적용되도록 GitHub는 사용자가 복구 요청을 제출하거나 조정 결정에 이의를 제기하기 위한 추가 정보를 제공할 수 있는 내부 불만 처리 프로세스를 제공합니다.

[이의 제기 및 복구란 무엇인가요?](#what-are-appeals-and-reinstatements)
----------

이의 제기와 복구는 콘텐츠 게시를 차단하거나 콘텐츠 또는 계정에 대한 액세스를 사용하지 않도록 설정하거나 제한하는 결정과 관련하여 발생할 수 있습니다. 여기에는 다음을 수행할지 여부에 대한 결정이 포함됩니다.

* 콘텐츠의 표시 유형 제거, 액세스 사용 안 함 또는 제한
* 계정에 대한 액세스 일시 중단 또는 종료
* 서비스의 전체 또는 일부에 대한 액세스 일시 중단 또는 종료
* 콘텐츠 수익 창출 기능 일시 중단, 종료 또는 제한
* npm 콘텐츠 게시 차단

'복구'는 본인의 계정이나 콘텐츠에 다시 액세스하기를 원하고, 위반 사항을 해결하기 위해 필요한 모든 변경을 수행할 의향이 있으며, 향후 당사의 이용 약관을 위반하지 않는 데 동의하는 경우입니다.

'이의 제기'는 사용자가 위반이 발생한 것에 대해 이의를 제기하고, 다른 결정을 내릴 수 있었음을 보여주는 추가 정보를 제공하는 경우입니다.

[운영 방식](#how-this-works)
----------

GitHub나 npm에서 집행 조치에 대해 복구를 신청하거나 이의를 제기하고 싶다면, 해당 양식을 작성해 주세요.

* [GitHub 이의 제기 및 복구 양식](https://support.github.com/contact/reinstatement)
* [npm 이의 제기 및 복구 양식](https://support.github.com/support/contact/product-selection/reinstatement-requests/npm-reinstatement-request)

GitHub 계정에 로그인할 수 없는 경우, [로그인할 수 없음](https://support.github.com/contact/cannot_sign_in)을 참조하여 GitHub 지원팀에 문의하십시오. 이메일 인증을 완료하면 이의 제기 및 재가입 신청서를 이용할 수 있습니다.

GitHub에서 결정 후 최대 6개월 동안 복구를 요청하거나 조정 결정에 이의를 제기할 수 있습니다. GitHub는 재량에 따라, 결정 후 6개월이 지나서 제출된 요청에 대한 검토를 거부할 수 있습니다.

GitHub 직원은 동 요청서 양식에 기재된 정보를 검토하여 복구 또는 이의 승인을 보증하기에 충분한 정보가 있는지 판정합니다.

### [복구](#reinstatements) ###

어떤 사용자가 향후 당사의 사용 제한 정책을 준수하는 데 동의하고 위반 사항을 해결하는 데 필요한 변경을 수행했다면 당사는 최초 위반의 제반 상황 및 경중에 따라 동 사용자의 계정 또는 콘텐츠를 복원하기로 선택할 수 있습니다.

모든 합법적인 복구 요청은 먼저 GitHub 직원이 검토하고 그에 따른 응답으로 결정을 내리게 됩니다.

### [이의 제기](#appeals) ###

사용자가 어떤 결정에 이의를 제기하려는 경우, 해당 양식을 사용하여 그 결정에 이의를 제기할 만한 근거를 설명할 수 있으며 다른 결정을 내렸어야 한다고 판단되는 위반 혐의에 관한 추가 정보를 제공할 수 있습니다.

제공된 정보가 다른 결론을 도출했어야 함을 입증하는 경우, 당사는 이의 제기를 승인할 수 있습니다. GitHub는 이의 제기에 (i) 조치를 취하거나 조치를 취하지 않기로 한 결정이 잘못되었거나, (ii) 콘텐츠 또는 행위가 불법이 아니며 약관과 양립할 수 없거나, (iii) 콘텐츠 또는 행위가 취해진 조치보다 덜 심각한 조치를 취해야 한다고 판단할 충분한 근거가 있는 경우 결정을 취소하거나 수정할 것입니다.

이의 제기에 대한 모든 결정은 자동화된 수단이 아닌 인간에 의해 이루어집니다. 이의 제기에 대한 GitHub 직원 검토자가 최초 결정을 내린 자와 동일인이며 그 직원이 볼 때 처음의 결론이 옳았다고 판단하는 경우(또한 이에 근거하여 이의 제기를 거부하려는 경향을 보이는 경우) GitHub 직원 중 다른 구성원이 독립적으로 이의 제기를 검토하게 됩니다.

모든 합법적 이의 제기에 대해서는 최종 결정으로 대응합니다.

[투명성](#transparency)
----------

당사는 [투명성 보고서](https://transparencycenter.github.com/appeals/)에서 이의 제기 및 복구 이력을 추적합니다.

### [법적 권리](#legal-rights) ###

이의 제기에 대한 최종 결정이 여전히 잘못되어 있다고 생각되는 경우 특정 상황에서 현지 법에 따라 결정에 대한 검토를 요청할 추가 권리가 있을 수 있습니다. 예를 들어 유럽 연합에 있는 경우 [디지털 서비스법](https://eur-lex.europa.eu/eli/reg/2022/2065/oj#d1e2819-1-1)에 따라 법원 밖 분쟁 해결 절차에 액세스할 수 있습니다. 이 프로세스는 UNGP(유엔 기업과 인권 이행 원칙)에 명시된 국제적으로 인정된 인권, 개인정보 보호, 그리고 표현의 자유에 대한 GitHub의 약속을 반영합니다.
