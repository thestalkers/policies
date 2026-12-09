Declaración contra el soborno de GitHub - Documentación de GitHub(function(){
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
3. [Políticas de empresa de GitHub](/es/site-policy/github-company-policies)
4. Declaración contra el soborno de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Declaración contra el soborno de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-company-policies/github-anti-bribery-statement)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-company-policies%2Fgithub-anti-bribery-statement.md)

En este artículo
----------

* [Políticas de GitHub que prohíben el soborno](#github-policies-prohibiting-bribery)

* [Formación para nuestros empleados](#training-for-our-employees)

* [Involucrar a nuestros socios](#engaging-our-partners)

GitHub mantiene nuestro compromiso con las prácticas comerciales éticas, incluida la prohibición del soborno y la corrupción. Como explica [Transparencia Internacional](https://www.transparency.org/what-is-corruption), el coste de la corrupción es

* **político**, pues plantea un grave obstáculo a la democracia y el estado de derecho
* **económico**, porque agotar la riqueza nacional
* **social**, porque socava la confianza de la población en la sociedad, las instituciones y los líderes políticos y
* **medioambiental**, porque facilita el incumplimiento de las leyes y normativas medioambientales.

[Políticas de GitHub que prohíben el soborno](#github-policies-prohibiting-bribery)
----------

GitHub deja claro nuestro compromiso contra el soborno en varias políticas de la empresa. Como parte de la familia Microsoft, GitHub también está comprometido con la Política anticorrupción de Microsoft, que se aplica a todos los empleados y contratistas de GitHub, además de las políticas descritas aquí.

En el **Código Ético** de GitHub se prohíbe que los empleados y contratistas participen en o contribuyan a actividades de soborno o corrupción y se estipulan los requisitos de mantenimiento de registros:

>
>
> Nunca debe pagar, ofrecer pagar, prometer pagar, inducir, aceptar o autorizar el pago de cualquier otra cosa de valor a nadie, incluso a cualquier persona en una posición de poder o autoridad, como funcionarios gubernamentales o en transacciones comerciales. para obtener o mantener negocios, o asegurar cualquier otra ventaja indebida para GitHub o Microsoft. Tampoco debe solicitar ni aceptar sobornos, comisiones ilícitas ni ningún otro pago en efectivo inapropiado. ... [Los empleados de GitHub] deben mantener registros precisos y justos de todas las transacciones que involucren cualquier gasto realizado en nombre de GitHub, por ejemplo, conservando los recibos y ofreciendo descripciones precisas de sus gastos, o cualquier otra transacción que involucre la disposición o transferencia de activos de GitHub. Dichas acciones son requeridas por la Ley de Prácticas Corruptas en el Extranjero de EE. UU., el Reino Unido Ley contra el soborno de 2010 y las leyes contra el soborno de otras jurisdicciones en las que GitHub hace negocios y también son simplemente lo correcto.
>
>

El Código de ética de GitHub desarrolla ciertas situaciones, incluidos los obsequios, los viajes y el entretenimiento; facilitar los pagos; donaciones de caridad; trabajos; y trabajar con representantes, así como sobre quién se considera un funcionario del gobierno.

Los Estándares de conducta de GitHub prohíben:

>
>
> Sobornar a funcionarios del gobierno u otras personas para obtener una ventaja injusta y aceptar sobornos de cualquier persona.
>
>

En la **Directiva de obsequios y entretenimiento de GitHub** se explica que el soborno no está permitido en relación con los viajes y el entretenimiento y se aportan ejemplos que ilustran las conductas indebidas. La política describe los gastos de obsequios, viajes y entretenimiento adecuados e inadecuados; procesos de la empresa para la entrega de obsequios por parte de directores, funcionarios, empleados y agentes de GitHub y requisitos para el mantenimiento de registros, sanciones; y denuncia de infracciones. Incluye umbrales monetarios claros para obsequios junto con limitaciones anuales, con excepciones limitadas para obsequios aprobados por la gerencia correspondiente. La política es clara y de fácil acceso para los empleados y contratistas de GitHub.

[Formación para nuestros empleados](#training-for-our-employees)
----------

Los empleados de GitHub deben participar en capacitaciones sobre corrupción, incluido el soborno. También proporcionamos formación adicional para personas y equipos especialmente relevantes, como nuestro equipo de ventas. La capacitación explica elementos relevantes de la Ley de Prácticas Corruptas en el Extranjero de EE. UU. y el Reino Unido Ley de Soborno de 2010. Por ejemplo,

* Definición y efectos estructurales de la corrupción
* Quién está cubierto, incluyendo
  * Funcionarios públicos u otros en una posición de poder
  * terceros;

* Qué tipo de actividad está cubierta, incluyendo
  * Dinero en efectivo, regalos, viajes y entretenimiento
  * Facilitación de pagos
  * Contribuciones benéficas y patrocinio

* Con qué propósito, incluyendo
  * intención
  * Ventaja o influencia indebida

* Diligencia debida y banderas rojas
* Requisitos de mantenimiento de registros

Además, la capacitación cubre las políticas internas de GitHub relacionadas con la anticorrupción y el soborno, incluida nuestra política de no represalias (denunciantes).

Mientras que la FCPA de EE. UU. se centra en las interacciones con los funcionarios gubernamentales, el Reino Unido La Ley de Soborno es más amplia y se extiende a sobornar a cualquier persona, independientemente de si es un funcionario del gobierno. Ambas leyes pueden extenderse a las acciones de GitHub en otras partes del mundo. Las políticas de GitHub prohíben sobornar a cualquier persona, en cualquier parte del mundo.

[Involucrar a nuestros socios](#engaging-our-partners)
----------

* Los **acuerdos de reventa con socios de canal** de GitHub incluyen cláusulas anticorrupción obligatorias. En el futuro, GitHub ahora requiere que nuestros socios de canal se comprometan a cumplir con esta declaración anticorrupción.
* Además, a partir de ahora, en los **contratos de proveedores** de GitHub se exige un compromiso de cumplimiento del Código de conducta del proveedor de Microsoft o de esta Declaración anticorrupción.
