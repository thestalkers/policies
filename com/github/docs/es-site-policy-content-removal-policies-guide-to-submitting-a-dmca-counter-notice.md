Guía para enviar una contranotificación de DMCA - Documentación de GitHub(function(){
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
3. [Políticas de eliminación de contenido](/es/site-policy/content-removal-policies)
4. Guía para enviar una contranotificación de DMCA

[Site policy](/es/site-policy)
----------

En este artículo

Guía para enviar una contranotificación de DMCA
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/content-removal-policies/guide-to-submitting-a-dmca-counter-notice)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fcontent-removal-policies%2Fguide-to-submitting-a-dmca-counter-notice.md)

En este artículo
----------

* [Antes de que empieces](#before-you-start)

* [Su contraaviso debe...](#your-counter-notice-must)

* [Cómo enviar su contraaviso](#how-to-submit-your-counter-notice)

Esta guía describe la información que necesita GitHub para procesar una contranotificación a una solicitud de eliminación de DMCA. Si tiene preguntas más generales sobre qué es la DMCA o cómo procesa GitHub las solicitudes de eliminación de la DMCA, consulte nuestra [Directiva de eliminación de la DMCA](/es/site-policy/content-removal-policies/dmca-takedown-policy).

Si cree que su contenido en GitHub se deshabilitó por error debido a una solicitud de eliminación de DMCA, tiene derecho a impugnar la eliminación enviando una contranotificación. Si lo hace, esperaremos de 10 a 14 días y luego volveremos a habilitar su contenido a menos que el propietario de los derechos de autor inicie una acción legal en su contra antes de esa fecha. Nuestro formulario de contranotificación, que se incluye a continuación, utiliza el formato sugerido por el estatuto de la DMCA, que se puede encontrar en el sitio web oficial de la Oficina de Derechos de Autor de EE. UU.: <https://www.copyright.gov>.

Como con todos los asuntos legales, siempre es mejor consultar con un profesional acerca de sus preguntas o situaciones específicas. Le recomendamos encarecidamente que lo haga antes de emprender cualquier acción que pueda afectar a sus derechos. Esta guía no es un consejo legal y no debe tomarse como tal.

[Antes de que empieces](#before-you-start)
----------

***Diga la verdad.*** La DMCA exige que jure *su contranotificación bajo pena de perjurio*. Es un delito federal mentir intencionalmente en una declaración jurada. (*Consulte el*[Código de EE. UU., Título 18, Apartado 1621](https://www.gpo.gov/fdsys/pkg/USCODE-2011-title18/html/USCODE-2011-title18-partI-chap79-sec1621.htm)). Enviar información falsa también podría derivar en una responsabilidad civil, es decir, podría ser demandado por daños económicos.

***Investigue.*** Enviar una contranotificación de DMCA puede tener consecuencias legales reales. Si la parte reclamante no está de acuerdo con que su aviso de eliminación fue incorrecto, es posible que decida presentar una demanda en su contra para mantener el contenido deshabilitado. Debe realizar una investigación exhaustiva de las acusaciones hechas en el aviso de eliminación y probablemente hablar con un abogado antes de enviar un contraaviso.

***Debe tener una buena razón para enviar una contranotificación.*** Para presentar una contranotificación, debe tener "una creencia de buena fe de que el material se eliminó o inhabilitó como resultado de un error o identificación errónea del material que se eliminará o inhabilitará". ([Código de EE. UU., Título 17, Apartado 512(g)](https://www.copyright.gov/title17/92chap5.html#512)). La decisión de explicar por qué cree que hay un error depende de usted y de su abogado, pero *debe* identificar un error antes de enviar una contranotificación. En el pasado, hemos recibido contranotificaciones en las que se citan errores en la notificación de eliminación como los siguientes: la parte reclamante no tiene los derechos de autor; tengo una licencia; el código se ha publicado con una licencia de código abierto que me permite usarlo; o en la reclamación no se tiene en cuenta el hecho de que el uso está protegido por la doctrina del uso justo. Por supuesto, podría haber otros defectos con el aviso de eliminación.

***Las leyes de derechos de autor son complicadas.*** A veces, un aviso de eliminación puede alegar una infracción de una manera que parece extraña o indirecta. Las leyes de derechos de autor son complicadas y pueden generar resultados inesperados. En algunos casos, un aviso de eliminación puede alegar que su código fuente infringe debido a lo que puede hacer después de compilarlo y ejecutarlo. Por ejemplo:

* En la notificación, se podría afirmar que su software se utiliza para [eludir controles de acceso](https://www.copyright.gov/title17/92chap12.html) a obras con derechos de autor.
* [Algunas veces](https://www.copyright.gov/docs/mgm/) distribuir software puede constituir una infracción de los derechos de autor si induce a los usuarios finales a utilizar el software para infringir obras protegidas por derechos de autor.
* Una reclamación de los derechos de autor también puede basarse en la [copia no literal](https://en.wikipedia.org/wiki/Substantial_similarity) de elementos de diseño del software, en lugar del código fuente en sí; dicho de otro modo, alguien ha enviado una notificación en la que dice que cree que su *diseño* se parece mucho al de él o ella.

Estos son solo algunos ejemplos de las complejidades de la ley de derechos de autor. Dado que hay muchos matices en la ley y algunas preguntas sin resolver en este tipo de casos, es especialmente importante obtener asesoramiento profesional si las acusaciones de infracción no parecen claras.

***Una contranotificación es una declaración legal.*** Le solicitamos que llene completamente todos los campos de una contranotificación, porque una contranotificación es una declaración legal, no solo para nosotros, sino también para la parte reclamante. Como mencionamos anteriormente, si la parte reclamante desea mantener el contenido deshabilitado después de recibir una contranotificación, deberá iniciar una acción legal para obtener una orden judicial que le impida participar en actividades infractoras relacionadas con el contenido en GitHub. En otras palabras, es posible que lo demanden (y usted lo acepta en la contranotificación).

***Su contranotificación se va a publicar.*** Como se señala en nuestra [Directiva de eliminación de la DMCA](/es/site-policy/content-removal-policies/dmca-takedown-policy#e-transparency), **después de eliminar la información personal,** publicamos todas las contranotificaciones completas y procesables en <https://github.com/github/dmca>. Tenga en cuenta también que, aunque solo publicaremos públicamente avisos redactados, podemos proporcionar una copia completa sin redactar de cualquier aviso que recibamos directamente a cualquier parte cuyos derechos se verían afectados por ello. Si le preocupa su privacidad, puede hacer que un abogado u otro representante legal presente la contranotificación en su nombre.

***GitHub no es el juez.*** GitHub ejerce poca discreción en este proceso además de determinar si los avisos cumplen con los requisitos mínimos de la DMCA. Corresponde a las partes (y sus abogados) evaluar el mérito de sus reclamaciones, teniendo en cuenta que las notificaciones deben hacerse bajo pena de perjurio.

***Recursos adicionales.*** Si necesita ayuda adicional, hay muchos recursos de autoayuda en línea. Lumen tiene un conjunto de guías informativas sobre los [derechos de autor](https://www.lumendatabase.org/topics/5) y el [marco de seguridad de la DMCA](https://www.lumendatabase.org/topics/14). Si participa en un proyecto de código abierto y necesita asesoramiento legal, puede comunicarse con el [Software Freedom Law Center](https://www.softwarefreedom.org/about/contact/). Y si cree que su caso es especialmente complicado, hay organizaciones sin ánimo de lucro como [Electronic Frontier Foundation](https://www.eff.org/pages/legal-assistance) que también podrían estar dispuestas a ayudarle directamente o remitirle a un abogado.

[Su contraaviso debe...](#your-counter-notice-must)
----------

1. **Incluya la siguiente declaración: «He leído y entiendo la guía de GitHub para presentar una contranotificación a la DMCA».**No nos negaremos a procesar una contranotificación completa si no incluye esta declaración; sin embargo, sabremos que no ha leído estas pautas y es posible que le pidamos que vuelva y lo haga.

2. ***Identifique el contenido que se ha deshabilitado y la ubicación donde aparecía.*** El contenido deshabilitado debería haber sido identificado por URL en el aviso de eliminación. Simplemente necesita copiar las URL que desea desafiar.

3. **Proporcione su información de contacto.**Incluya su dirección de correo electrónico, nombre, número de teléfono y dirección física.

4. ***Incluya la siguiente declaración: «Juro, bajo pena de perjurio, que creo de buena fe que el material se ha eliminado o deshabilitado como resultado de un error o de la identificación errónea del material que se va a eliminar o deshabilitar».*** También puede optar por comunicar las razones por las que cree que hubo un error o una identificación errónea. Si piensa en su contranotificación como una "nota" para la parte reclamante, esta es una oportunidad para explicar por qué no debe dar el siguiente paso y presentar una demanda en respuesta. Esta es otra razón más para trabajar con un abogado al presentar una contranotificación.

5. ***Incluya la siguiente declaración: «Acepto la jurisdicción del Tribunal de Distrito Federal correspondiente al distrito judicial en el que se encuentra mi domicilio (si se encuentra en Estados Unidos, de lo contrario, el Distrito Norte de California donde se encuentra GitHub), y aceptaré la notificación de la demanda de la persona que me ha entregado la notificación de la DMCA o un representante de dicha persona».***

6. **Incluya su firma física o electrónica.**

[Cómo enviar su contraaviso](#how-to-submit-your-counter-notice)
----------

La vía más rápida para obtener una respuesta consiste en facilitar su información y responder a la totalidad de las preguntas en nuestro[Formulario de reclamaciones de copyright](https://github.com/contact/dmca).

También puede enviar una notificación por correo electrónico a [copyright@github.com](mailto:copyright@github.com). Puede incluir un archivo adjunto si lo desea, pero también incluya una versión de texto sin formato de su carta en el cuerpo de su mensaje.

Si debe enviar la notificación por correo postal, también puede hacerlo, pero tardaremos *mucho* más tiempo en recibirla y responder, y el período de espera de 10 a 14 días comienza cuando nosotros *recibimos* su contranotificación. Los avisos que recibimos por correo electrónico de texto sin formato tienen una respuesta mucho más rápida que los archivos adjuntos en PDF o el correo físico. Si aún desea enviarnos su aviso por correo, nuestra dirección física es:

```
GitHub, Inc
Attn: DMCA Agent
88 Colin P Kelly Jr St
San Francisco, CA. 94107

```
