GitHub interrumpiendo la experiencia de otros usuarios - Documentación de GitHub(function(){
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
4. Alteración de la experiencia de otros usuarios

[Site policy](/es/site-policy)
----------

GitHub interrumpiendo la experiencia de otros usuarios
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-disrupting-the-experience-of-other-users.md)

Ser parte de una comunidad incluye reconocer cómo su comportamiento afecta a los demás y participar en interacciones significativas y productivas con las personas y la plataforma en la que confían.

No permitimos comportamientos que interrumpan significativa o continuamente la experiencia de otros usuarios. Esto incluye:

* Publicar comentarios fuera de tema
* Abrir propuestas vacías o sin sentido o solicitudes de incorporación de cambios
* Protagonizar y/o seguir cuentas o repositorios en gran volumen en un corto periodo de tiempo
* Crear revisiones de código sin sentido o irrelevantes
* Interactuar con las funciones de la plataforma de una manera que genera notificaciones excesivas para otros usuarios
* Usar cualquier otra característica de la plataforma de una manera que genere interrupciones

Si bien alentamos a los mantenedores a moderar sus propios proyectos de forma individual, el personal de GitHub puede tomar medidas restrictivas adicionales contra las cuentas que se involucran en este tipo de comportamientos.

Tenga en cuenta que la conducta anterior también puede infringir otras restricciones de nuestras [Directivas de uso aceptable](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies). Por ejemplo, según la naturaleza y la gravedad de la actividad, puede llegar al nivel de [acoso y agresión](/es/site-policy/acceptable-use-policies/github-bullying-and-harassment).
