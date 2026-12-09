Suplantación de GitHub - Documentación de GitHub(function(){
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
4. Suplantación

[Site policy](/es/site-policy)
----------

Suplantación de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-impersonation)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-impersonation.md)

No puede tergiversar su identidad o su asociación con otra persona u organización. Esto incluye hacer cualquiera de las siguientes cosas de una manera que induzca a error o engañe a otros:

* Copiar el avatar de otro usuario u otra información de perfil personal
* Publicar contenido bajo la dirección de correo electrónico de otro usuario
* Usar un nombre de usuario, nombre de organización u otro espacio de nombres engañosamente similar
* Acceso a una cuenta u organización con el token o las credenciales de otro usuario
* De lo contrario, haciéndose pasar por otra persona u organización.

La suplantación de identidad es una forma de acoso y la violación de esta política puede dar lugar a la pérdida de acceso a su cuenta.

Tenga en cuenta que tener un nombre de usuario similar a otro no es necesariamente una suplantación de identidad. GitHub tendrá en cuenta el contexto. Por ejemplo, como en los casos que implican reclamaciones de [información falsa o desinformación](/es/site-policy/acceptable-use-policies/github-misinformation-and-disinformation), generalmente permitimos la parodia y la sátira que esté en línea con nuestras [Directivas de uso aceptable](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies).
