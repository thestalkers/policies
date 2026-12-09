Contenido sexualmente obsceno de GitHub - Documentación de GitHub(function(){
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
4. Contenido Sexualmente Obsceno

[Site policy](/es/site-policy)
----------

Contenido sexualmente obsceno de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-sexually-obscene-content)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-sexually-obscene-content.md)

No toleramos el contenido asociado con la explotación o el abuso sexual de otra persona, incluso cuando [se trata de menores](/es/site-policy/acceptable-use-policies/github-child-sexual-exploitation-or-abuse). No permitimos contenido sugerente o de temática sexual que tenga poco o ningún propósito que no sea el de solicitar una respuesta erótica o impactante, particularmente cuando ese contenido se amplifica por su ubicación en perfiles u otros contextos sociales. Esto incluye:

* Contenido pornográfico
* Imágenes íntimas no consentidas
* Representaciones gráficas de actos sexuales, incluidas fotografías, videos, animaciones, dibujos, imágenes generadas por computadora o contenido basado en texto

Reconocemos que no toda la desnudez o el contenido relacionado con la sexualidad es obsceno. Podemos permitir representaciones visuales y/o textuales en contextos artísticos, educativos, históricos o periodísticos, o en relación con la defensa de las víctimas. En algunos casos, un descargo de responsabilidad puede ayudar a comunicar el contexto del proyecto. Sin embargo, comprenda que podemos optar por limitar el contenido dando a los usuarios la opción de participar antes de verlo.
