GitHub Discurso de odio y discriminación - Documentación de GitHub(function(){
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

Contraer barra lateral

Expandir barra lateral

1. [Inicio](/es)
2. [Política del sitio](/es/site-policy)
3. [Directivas de Uso Aceptable](/es/site-policy/acceptable-use-policies)
4. Discurso de odio y discriminación

[Site policy](/es/site-policy)
----------

GitHub Discurso de odio y discriminación
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-hate-speech-and-discrimination.md)

GitHub no tolera el discurso que ataca o promueve el odio hacia un individuo o grupo de personas en función de quiénes son, incluida la edad, el tamaño del cuerpo, la capacidad, el origen étnico, la identidad y expresión de género, el nivel de experiencia, la nacionalidad, la apariencia personal, la raza., religión, identidad sexual u orientación sexual. Esto incluye:

* Burlarse, atacar o excluir a una persona o grupo en función de sus creencias o las características enumeradas anteriormente
* Mostrar una afiliación o identificación clara con [organizaciones terroristas o extremistas violentas](/es/site-policy/acceptable-use-policies/github-terrorism-and-violent-extremism) conocidas
* Apoyar o promover grupos de odio o teorías de conspiración basadas en el odio
* Compartir símbolos o imágenes sinónimo de odio
* Usar estereotipos dañinos, calumnias o lenguaje deshumanizante
* Atacar a una persona en función de su género percibido
* Perro silbando; o usar lenguaje codificado o sugerente y/o símbolos para promover el abuso o el odio

Si bien GitHub toma en serio todos los casos de abuso y acoso en la plataforma, estamos especialmente comprometidos a combatir el abuso basado en el odio donde afecta de manera desproporcionada a las comunidades que históricamente han sido blanco de dicho abuso. Nuestro objetivo es hacer de GitHub un lugar donde todas las personas se sientan bienvenidas y seguras.
