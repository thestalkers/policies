Угрозы насилия и неоправданно жестокое содержимое на GitHub - Документация GitHub(function(){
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
3. [Политика допустимого использования](/ru/site-policy/acceptable-use-policies)
4. Угрозы насилия и неоправданно жестокое содержимое

[Site policy](/ru/site-policy)
----------

Угрозы насилия и неоправданно жестокое содержимое на GitHub
==========

Копирование markdown

Копирование markdownИспользуйте с любым LLM[Вид как Markdown (открывается в новой вкладке)Откройте страницу в другой вкладке](/api/article/body?pathname=/ru/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content)[Спросите Copilot (открывается в новой вкладке)Откройте напрямую в Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fru%2Fsite-policy%2Facceptable-use-policies%2Fgithub-threats-of-violence-and-gratuitously-violent-content.md)

Вы не можете использовать GitHub для организации, продвижения, поощрения, угроз или подстрекательства к актам насилия. Вы не можете публиковать содержимое, которое изображает или прославляет насилие или физический вред людям или животным. Сюда входит следующее:

* Угрозы другому лицу или группе жестоким обращением, причинением вреда, сексуальным насилием или смертью
* Публикация текста, изображений или аудиоконтента, прославляющего или содержащего графическое изображение насилия по отношению к себе, другому человеку, группе или животному.
* Побуждение другого человека к самоповреждению

Мы не разрешаем размещать материалы, содержащие насилие, без разбора или таким образом, чтобы другим пользователям было трудно их избежать, например, в виде аватара профиля или комментария к проблеме. Однако мы понимаем, что могут быть законные причины для размещения материалов, содержащих насилие, например, в образовательных или документальных целях, творческих работ или изображений исторических событий. В таких случаях четкое предупреждение или отказ от ответственности могут помочь пользователям принять обоснованное решение о том, хотят ли они взаимодействовать с таким содержимым. Тем не менее, GitHub может решить ограничить видимость такого содержимого теми, кто решит подписаться.
