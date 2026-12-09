Политика GitHub в отношении правительственных запретов - Документация GitHub(function(){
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
3. [Другие правила сайта](/ru/site-policy/other-site-policies)
4. Политика GitHub в отношении правительственных запретов

[Site policy](/ru/site-policy)
----------

В этой статье

Политика GitHub в отношении правительственных запретов
==========

Копирование markdown

Копирование markdownИспользуйте с любым LLM[Вид как Markdown (открывается в новой вкладке)Откройте страницу в другой вкладке](/api/article/body?pathname=/ru/site-policy/other-site-policies/github-government-takedown-policy)[Спросите Copilot (открывается в новой вкладке)Откройте напрямую в Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fru%2Fsite-policy%2Fother-site-policies%2Fgithub-government-takedown-policy.md)

В этой статье
----------

* [Что это?](#what-is-this)

* [Как отправить запрос на правительства на удаление контента](#how-to-submit-a-government-takedown-request)

* [Что происходит, когда мы получаем полный запрос на удаление от правительства?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)

* [Почему мы открыто публикуем уведомления об удалении?](#why-do-we-publicly-post-takedown-notices)

* [Что означает, если мы опубликуем уведомление в нашем репозиторий gov-takedowns?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)

* [Правительственные блокировки на основании нарушений Условий использования GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)

* [Отчетность о прозрачности](#transparency-reporting)

[Что это?](#what-is-this)
----------

Время от времени GitHub получает запросы от правительств на удаление контента, объявленного незаконным в их местной юрисдикции. Хотя мы не всегда согласны с этими законами, нам может потребоваться заблокировать контент, если мы получим полный запрос от государственного чиновника, чтобы наши пользователи в этой юрисдикции могли продолжать иметь доступ к GitHub для совместной работы и создания программного обеспечения.

[Как отправить запрос на правительства на удаление контента](#how-to-submit-a-government-takedown-request)
----------

Если вы являетесь государственным чиновником и хотите запросить удаление контента в рамках этой политики, вы можете отправить свой запрос с помощью [формы запросов правительства на удаление контента](https://support.github.com/contact/government-takedown).

Чтобы считаться полным, запрос должен

* исходить от соответствующего официального государственного учреждения
* идентифицировать нелегальный контент
* указывать источник незаконности в этой юрисдикции (закон или постановление суда).

[Что происходит, когда мы получаем полный запрос на удаление от правительства?](#what-happens-when-we-receive-a-complete-takedown-request-from-a-government)
----------

Когда мы получаем уведомление от соответствующего официального государственного учреждения, в котором указывается незаконный контент и указывается источник незаконности, мы

* уведомляем затронутых пользователей о конкретном контенте, который предположительно нарушает закон, и о том, что это законный запрос на удаление контента
* позволяем затронутым пользователям обжаловать решение в рамках этого уведомления
* по возможности ограничиваем географический охват охвата и включить это в уведомление.
* публикуем официальный запрос, который спровоцировал удаление, в нашем общедоступном репозитории [gov-takedowns repository](https://github.com/github/gov-takedowns).

[Почему мы открыто публикуем уведомления об удалении?](#why-do-we-publicly-post-takedown-notices)
----------

Мы обеспокоены проблемой цензуры в Интернете и считаем, что прозрачность на конкретном и постоянном уровне является необходимым условием эффективного управления. Открыто публикуя уведомления, мы можем лучше информировать общественность о том, какой контент скрыт от GitHub и почему. Мы размещаем уведомления о снятии ограничений, чтобы зафиксировать, что они могут привести к ограничению свободы слова.

[Что означает, если мы опубликуем уведомление в нашем репозиторий gov-takedowns?](#what-does-it-mean-if-we-post-a-notice-in-our-gov-takedowns-repository)
----------

Это означает, что мы получили уведомление в указанную дату. Это \_не\_означает, что содержание было незаконным или неправильным. Это *не* означает, что пользователь, указанный в уведомлении, совершил какое-либо нарушение. Мы не высказываем и не подразумеваем никаких суждений относительно обоснованности выдвигаемых утверждений. Мы размещаем эти уведомления и запросы только в информационных целях.

[Правительственные блокировки на основании нарушений Условий использования GitHub](#government-takedowns-based-on-violations-of-githubs-terms-of-service)
----------

В некоторых случаях GitHub получает сообщения от государственных чиновников о нарушениях Условий обслуживания GitHub. Мы рассматриваем эти нарушения так же, как мы рассматривали бы нарушение Условий предоставления услуг, о котором сообщает любой другой пользователь. Однако мы уведомляем затронутых пользователей о том, что отчет поступил от правительства, и, как и в любом другом случае, предоставляем им возможность подать апелляцию.

[Отчетность о прозрачности](#transparency-reporting)
----------

Помимо размещения в нашем `github/gov-takedowns`репозитории уведомлений об удалении по требованию государственных органов, мы сообщаем о них в нашем информационном отчете. Мы также отслеживаем и сообщаем в нашем отчете о прозрачности о санкциях правительства на основании нарушений Условий обслуживания GitHub.
