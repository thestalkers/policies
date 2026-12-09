Apelación y restablecimiento de GitHub - Documentación de GitHub(function(){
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
4. Apelación y restablecimiento de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Apelación y restablecimiento de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-appeal-and-reinstatement)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-appeal-and-reinstatement.md)

En este artículo
----------

* [Apelación y Restablecimiento](#appeal-and-reinstatement)

* [¿Qué son las apelaciones y los restablecimientos?](#what-are-appeals-and-reinstatements)

* [Como funciona esto](#how-this-works)

* [Transparencia](#transparency)

[Apelación y Restablecimiento](#appeal-and-reinstatement)
----------

Aunque la mayoría de las interacciones entre los miembros de las comunidades de GitHub y npm tienen lugar de conformidad con nuestras Políticas de uso aceptable, Directrices de la comunidad y Términos sobre código abierto, en ocasiones se producen incumplimientos de estas normas. Cuando lo hacen, es posible que el personal de GitHub deba tomar medidas de cumplimiento para abordar las infracciones. Sin embargo, entendemos que a veces podríamos cometer errores. En algunos casos puede haber una base para revertir una acción de moderación realizada (o no realizada) por el personal de GitHub. Para garantizar que nuestras directivas y resultados se aplican uniformemente, GitHub proporciona un proceso interno de control de quejas en el que los usuarios pueden enviar solicitudes de restablecimiento o proporcionar información adicional para recurrir a una decisión de moderación.

[¿Qué son las apelaciones y los restablecimientos?](#what-are-appeals-and-reinstatements)
----------

Tanto las Apelaciones como las Reincorporaciones pueden plantearse en relación con decisiones de bloquear la publicación de contenido o de deshabilitar o limitar el acceso a contenido o a una cuenta, incluidas las decisiones relativas a si:

* Quitar, deshabilitar el acceso a o restringir la visibilidad del contenido
* Suspender o finalizar el acceso a una cuenta
* Suspender o finalizar el acceso al servicio, en su totalidad o en parte
* Suspender, finalizar o restringir la capacidad de monetizar el contenido
* Bloquear la publicación de contenido en npm

Un "restablecimiento" es cuando un usuario desea recuperar el acceso a su cuenta o contenido y está dispuesto a realizar los cambios necesarios para abordar la infracción; asimismo, acepta no infringir nuestros términos en el futuro.

Una “apelación” se da cuando un usuario no está de acuerdo con que se haya producido una infracción y puede proporcionar información adicional para demostrar que se debería haber tomado una decisión diferente.

[Como funciona esto](#how-this-works)
----------

Si desea solicitar la Reincorporación o presentar una Apelación contra una medida de ejecución en GitHub o npm, cumplimente el formulario correspondiente:

* [Formulario de Apelación y Reincorporación de GitHub](https://support.github.com/contact/reinstatement)
* [Formulario de Apelación y Reincorporación de npm](https://support.github.com/support/contact/product-selection/reinstatement-requests/npm-reinstatement-request)

Si no puede iniciar sesión en su cuenta de GitHub, consulte [No puede iniciarse la sesión](https://support.github.com/contact/cannot_sign_in) para ponerse en contacto con el soporte de GitHub. Una vez que verifique su dirección de correo electrónico, podrá acceder a los formularios de recurso y restablecimiento.

En GitHub, puede solicitar la Reincorporación o presentar una Apelación respecto de una decisión de moderación hasta seis meses después de su adopción. GitHub podrá, a su discreción, rechazar cualquier solicitud presentada una vez transcurridos más de seis meses desde su adopción.

El personal de GitHub revisará la información indicada en el formulario para determinar si es suficiente para justificar el restablecimiento o la concesión de una apelación.

### [Restablecimientos](#reinstatements) ###

Cuando un usuario puede aceptar cumplir con nuestras Políticas de uso aceptable en el futuro y ha realizado los cambios necesarios para abordar las infracciones, podemos optar por restablecer su cuenta o contenido según las circunstancias y la gravedad de la infracción inicial.

Todas las solicitudes legítimas de restablecimiento serán revisadas inicialmente por el personal de GitHub y serán respondidas con una decisión.

### [Apelaciones](#appeals) ###

Cuando un usuario busca disputar una decisión, puede usar el formulario para explicar su base para disputar la decisión y proporcionar cualquier información adicional sobre la supuesta violación que cree que debería haber llevado a una decisión diferente.

Si la información proporcionada demuestra que se debería haber llegado a una conclusión diferente, es posible que podamos conceder una apelación. GitHub revertirá o modificará su decisión cuando la apelación contenga motivos suficientes para determinar que (i) nuestra decisión de actuar o no actuar fue errónea; (ii) que el contenido o conducta no era ilegal y no incompatible con nuestros términos; o (iii) que el contenido o conducta garantiza una gravedad menor de la medida adoptada.

Todas las decisiones de apelación son tomadas por personas y no por ningún medio automatizado. Si el revisor del personal de GitHub de la apelación es la misma persona que tomó la determinación inicial y ese miembro del personal cree que su conclusión inicial fue correcta (y, por lo tanto, se inclinaría a denegar la apelación), otro miembro del personal de GitHub revisará la apelación de forma independiente.

Todas las apelaciones legítimas serán contestadas con una decisión final.

[Transparencia](#transparency)
----------

Realizamos un seguimiento de las apelaciones y de los restablecimientos en nuestro [Centro de transparencia](https://transparencycenter.github.com/appeals/).

### [Derechos legales](#legal-rights) ###

Si crees que una decisión final tomada en apelación sigue siendo incorrecta, puedes, en determinadas circunstancias, tener derechos adicionales para buscar la revisión de la decisión en virtud de tu legislación local. Por ejemplo, si te encuentras en la Unión Europea, podría ser posible acceder a un proceso de solución de controversias fuera del tribunal en virtud de la [Ley de Servicios Digitales](https://eur-lex.europa.eu/eli/reg/2022/2065/oj#d1e2819-1-1). Este proceso refleja el compromiso de GitHub con los derechos humanos reconocidos internacionalmente establecidos en los Principios Rectores sobre las empresas y los derechos humanos de las Naciones Unidas (UNGP, por su siglas en inglés), privacidad y libre expresión.
