Содержимое сексуального непристойного содержания на GitHub - Документация GitHub(function(){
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
4. Содержимое сексуального непристойного содержания

[Site policy](/ru/site-policy)
----------

Содержимое сексуального непристойного содержания на GitHub
==========

Копирование markdown

Копирование markdownИспользуйте с любым LLM[Вид как Markdown (открывается в новой вкладке)Откройте страницу в другой вкладке](/api/article/body?pathname=/ru/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Спросите Copilot (открывается в новой вкладке)Откройте напрямую в Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fru%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

Мы не допускаем демонстрации контента, связанного с сексуальной эксплуатацией и насилием над другими людьми, в том числе [несовершеннолетними](/ru/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse). Мы не разрешаем содержимое сексуальной тематики или непристойное содержимое, которое практически не служит никакой цели, кроме как вызвать эротическую или шокирующую реакцию, особенно если этот контент усиливается за счет его размещения в профилях или других социальных контекстах. Сюда входит следующее:

* Порнографическое содержимое
* Интимные образы без согласия
* Графические изображения половых актов, включая фотографии, видео, анимацию, рисунки, компьютерные изображения или текстовое содержимое.

Мы понимаем, что не всякая нагота или материалы, связанные с сексуальностью, являются непристойными. Мы можем разрешить визуальные и/или текстовые изображения в художественном, образовательном, историческом или журналистском контексте или в связи с защитой интересов жертв. В некоторых случаях отказ от ответственности может помочь сообщить контекст проекта. Тем не менее, пожалуйста, поймите, что мы можем ограничить содержимое, предоставив пользователям возможность подписаться перед просмотром.
