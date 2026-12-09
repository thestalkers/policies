Обязательство сотрудничества с GitHub GPL - Документация GitHub(function(){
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

Свернуть боковую панель

Развернуть боковую панель

1. [Домашняя страница](/ru)
2. [Политика сайта](/ru/site-policy)
3. [Политика компании #REF!](/ru/site-policy/github-company-policies)
4. Обязательство сотрудничества с GitHub GPL

[Site policy](/ru/site-policy)
----------

Обязательство сотрудничества с GitHub GPL
==========

Копирование markdown

Копирование markdownИспользуйте с любым LLM[Вид как Markdown (открывается в новой вкладке)Откройте страницу в другой вкладке](/api/article/body?pathname=/ru/site-policy/github-company-policies/github-gpl-cooperation-commitment)[Спросите Copilot (открывается в новой вкладке)Откройте напрямую в Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fru%2Fsite-policy%2Fgithub-company-policies%2Fgithub-gpl-cooperation-commitment.md)

Это обязательство относится к вкладу GitHub в Git, ядро Linux и другие программы под защищенными лицензиями (прокрутите до конца определения).

Наше заявление сделано на базе [шаблона для компаний](https://github.com/gplcc/gplcc/blob/master/Company/GPL%20Cooperation%20Commitment-Company-Template.md). См. [Сайт обязательств по сотрудничеству GPL](https://gplcc.github.io/gplcc/), чтобы узнать, как другие компании, отдельные лица и проекты могут принять это обязательство.

[Наше обязательство](#our-commitment)
----------

Перед подачей или продолжением судебного разбирательства или иска (кроме Защитных действий), возникающих в связи с прекращением действия Защищенной лицензии, GitHub обязуется распространить на физическое или юридическое лицо («вы»), обвиняемое в нарушении Защищенной лицензии, следующие положения, касающиеся лечение и восстановление, взятые из GPL версии 3. Используемый здесь термин «настоящая Лицензия» относится к конкретной Покрытой лицензии, принудительно применяемой.

Однако, если вы прекратите все нарушения настоящей Лицензии, ваша лицензия от конкретного правообладателя будет восстановлена (а) временно, если и до тех пор, пока правообладатель явно и окончательно не прекратит действие вашей лицензии, и (б) навсегда, если правообладатель не уведомить вас о нарушении любым разумным способом до 60 дней после прекращения.

Кроме того, ваша лицензия от определенного правообладателя восстанавливается на постоянной основе, если правообладатель уведомляет вас о нарушении каким-либо разумным образом, вы впервые получили уведомление о нарушении этой Лицензии (для любой работы) от этого правообладателя, и вы устраните нарушение в течение 30 дней после получения уведомления.

GitHub предполагает, что это Обязательство будет безотзывным, обязательным и подлежащим исполнению в отношении GitHub и правопреемников или правопреемников авторских прав GitHub.

GitHub может изменить это обязательство, опубликовав новую редакцию на этой странице или в другом месте.

Определения

«Покрываемая лицензия» означает Стандартную общественную лицензию GNU версии 2 (GPLv2), Стандартную общественную лицензию ограниченного использования GNU версии 2.1 (LGPLv2.1) или Стандартную общественную лицензию GNU для библиотек версии 2 (LGPLv2), опубликованные Фонд свободного программного обеспечения.

«Защитное действие» означает судебное разбирательство или претензию, которую GitHub предъявляет вам в ответ на предыдущую судебную процедуру или претензию, инициированную вами или вашим аффилированным лицом.

«GitHub» означает GitHub, Inc. и ее дочерние компании.

Эта работа доступна под лицензией Creative Commons Attribution-ShareAlike 4.0 International.
