Политика имени пользователя GitHub - Документация GitHub(function(){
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
4. Политика имени пользователя GitHub

[Site policy](/ru/site-policy)
----------

В этой статье

Политика имени пользователя GitHub
==========

Копирование markdown

Копирование markdownИспользуйте с любым LLM[Вид как Markdown (открывается в новой вкладке)Откройте страницу в другой вкладке](/api/article/body?pathname=/ru/site-policy/other-site-policies/github-username-policy)[Спросите Copilot (открывается в новой вкладке)Откройте напрямую в Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fru%2Fsite-policy%2Fother-site-policies%2Fgithub-username-policy.md)

В этой статье
----------

* [Что делать, если нужное мне имя пользователя уже занято?](#what-if-the-username-i-want-is-already-taken)

* [Политика в отношении товарных знаков](#trademark-policy)

* [Политика сквоттинга имен](#name-squatting-policy)

Имена учетных записей GitHub доступны в порядке очереди и предназначены для немедленного и активного использования.

[Что делать, если нужное мне имя пользователя уже занято?](#what-if-the-username-i-want-is-already-taken)
----------

Имейте в виду, что не все действия на GitHub видны всем; учетные записи без видимой активности могут активно использоваться.

Мы не принимаем запросы на освобождение, передачу или возвращение имен пользователей на том основании, что они кажутся неактивными или неиспользуемыми. Если желаемое имя пользователя уже заявлено, вам нужно будет выбрать другое доступное имя, если только вы не подаете жалобу на товарный знак, как описано ниже.

Если нужное вам имя пользователя уже было заявлено, рассмотрите другие имена или уникальные варианты. Использование числа, дефиса или альтернативного написания может помочь вам определить желаемое имя пользователя, которое все еще доступно.

[Политика в отношении товарных знаков](#trademark-policy)
----------

Если вы считаете, что чья-то учетная запись нарушает ваши права на товарный знак, вы можете найти дополнительную информацию о подаче жалобы на товарный знак на странице [Политика GitHub в отношении товарных знаков](/ru/site-policy/content-removal-policies/github-trademark-policy). Действительные жалобы, связанные с товарными знаками, — это единственные запросы, которые мы рассматриваем c целью возможного освобождения уже заявленного имени пользователя.

[Политика сквоттинга имен](#name-squatting-policy)
----------

GitHub запрещает сквотирование имен учетных записей, и имена учетных записей не могут быть зарезервированы или неактивно сохранены для использования в будущем. Учетные записи, нарушающие эту политику сквоттинга имен, могут быть удалены или переименованы без предварительного уведомления. Попытки продать, купить или запросить другие формы оплаты в обмен на имена учетных записей запрещены и могут привести к бессрочной блокировке учетной записи.
