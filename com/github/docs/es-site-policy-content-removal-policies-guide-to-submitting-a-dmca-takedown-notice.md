Guía para enviar un aviso de eliminación de DMCA - Documentación de GitHub(function(){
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
4. Guía para enviar un aviso de eliminación de DMCA

[Site policy](/es/site-policy)
----------

En este artículo

Guía para enviar un aviso de eliminación de DMCA
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fcontent-removal-policies%2Fguide-to-submitting-a-dmca-takedown-notice.md)

En este artículo
----------

* [Antes de que empieces](#before-you-start)

* [Su queja debe...](#your-complaint-must-)

* [Quejas sobre la tecnología antielusión](#complaints-about-anti-circumvention-technology)

* [Cómo presentar su queja](#how-to-submit-your-complaint)

Esta guía describe la información que GitHub necesita para procesar una solicitud de eliminación de DMCA. Si tiene preguntas más generales sobre qué es la DMCA o cómo procesa GitHub las solicitudes de eliminación de la DMCA, consulte nuestra [Directiva de eliminación de la DMCA](/es/site-policy/content-removal-policies/dmca-takedown-policy).

Debido al tipo de contenido que aloja GitHub (principalmente código de software) y la forma en que se administra el contenido (con Git), necesitamos que las quejas sean lo más específicas posible. Estas directrices están diseñadas para hacer que el procesamiento de los avisos de presuntas infracciones sea lo más sencillo posible. Nuestro formulario de notificación, que se incluye a continuación, utiliza el formato sugerido por el estatuto de la DMCA, que se puede encontrar en el sitio web oficial de la Oficina de derechos de autor de EE. UU.: <https://www.copyright.gov>.

Como con todos los asuntos legales, siempre es mejor consultar con un profesional acerca de sus preguntas o situaciones específicas. Le recomendamos encarecidamente que lo haga antes de emprender cualquier acción que pueda afectar a sus derechos. Esta guía no es un consejo legal y no debe tomarse como tal.

[Antes de que empieces](#before-you-start)
----------

***Diga la verdad.*** La DMCA exige que jure los hechos en su reclamación de derechos de autor *bajo pena de perjurio*. Es un delito federal mentir intencionalmente en una declaración jurada. (*Consulte el*[Código de EE. UU., Título 18, Sección 1621](https://www.gpo.gov/fdsys/pkg/USCODE-2011-title18/html/USCODE-2011-title18-partI-chap79-sec1621.htm)). Enviar información falsa también podría acarrear responsabilidad civil, es decir, podría ser demandado por daños económicos. La propia DMCA prevé [la imposición de una indemnización por daños y perjuicios](https://en.wikipedia.org/wiki/Online_Copyright_Infringement_Liability_Limitation_Act#%C2%A7_512(f)_Misrepresentations) a cualquier persona que, a sabiendas, tergiverse de forma importante el material o la actividad que está infringiendo.

***Investigue.*** Millones de usuarios y organizaciones vierten su corazón y alma en los proyectos que crean y en los que contribuyen en GitHub. Presentar una queja de DMCA contra un proyecto de este tipo es una acusación legal grave que tiene consecuencias reales para personas reales. Por eso, le pedimos que realice una investigación exhaustiva y consulte con un abogado antes de enviar una eliminación para asegurarse de que el uso no esté realmente permitido.

***Pregunte educadamente primero.*** Un excelente primer paso antes de enviarnos un aviso de eliminación es tratar de contactar al usuario directamente. Es posible que hayan enumerado la información de contacto en su página de perfil público o en el LÉAME del repositorio, o puede ponerse en contacto abriendo un problema o una solicitud de extracción en el repositorio. Esto no es estrictamente necesario, pero es elegante.

***Envíe la solicitud correcta.*** Solo podemos aceptar avisos de eliminación de DMCA para trabajos que están protegidos por derechos de autor y que identifican un trabajo específico sujeto a derechos de autor. Si tiene una queja sobre el uso indebido de marcas comerciales, consulte nuestra [Directiva de marcas registradas](/es/site-policy/content-removal-policies/github-trademark-policy). Si desea eliminar datos confidenciales, como contraseñas, consulte nuestra [Directiva sobre datos confidenciales](/es/site-policy/content-removal-policies/github-private-information-removal-policy). Si se trata de una difamación u otro comportamiento abusivo, consulte nuestras [Directrices de la comunidad](/es/site-policy/github-terms/github-community-guidelines).

***El código no es igual que otro contenido creativo.*** GitHub está diseñado para la colaboración en código de software. Esto hace que la identificación de una infracción de derechos de autor válida sea más complicada de lo que sería, por ejemplo, para fotos, música o videos.

Hay varias razones por las que el código es diferente de otro contenido creativo. Por ejemplo:

* Un repositorio puede incluir fragmentos de código de muchas personas diferentes, pero solo un archivo o incluso una subrutina dentro de un archivo infringe sus derechos de autor.
* El código mezcla la funcionalidad con la expresión creativa, pero los derechos de autor solo protegen los elementos expresivos, no las partes que son funcionales.
* A menudo hay licencias a considerar. El hecho de que una pieza de código tenga un aviso de derechos de autor no significa necesariamente que esté infringiendo. Es posible que el código se esté utilizando de acuerdo con una licencia de código abierto.
* Un uso determinado puede ser [justo](https://www.lumendatabase.org/topics/22) si solo se utiliza una pequeña cantidad del contenido protegido por derechos de autor, el contenido se utiliza de una manera transformadora o con fines educativos, o se da alguna combinación de estos usos. Debido a que el código se presta naturalmente a tales usos, cada caso de uso es diferente y debe considerarse por separado.
* Se puede alegar que el Código infringe de muchas maneras diferentes, lo que requiere explicaciones e identificaciones detalladas de las obras.

Esta lista no es exhaustiva, por lo que es doblemente importante hablar con un profesional legal sobre su queja propuesta cuando se trata de código.

***Sin bots.*** Debe hacer que un profesional capacitado evalúe los hechos de cada aviso de eliminación que envíe. Si está subcontratando sus esfuerzos a un tercero, asegúrese de saber cómo funcionan y asegúrese de que no estén utilizando bots automatizados para enviar quejas de forma masiva. ¡Estas quejas a menudo no son válidas y procesarlas da como resultado la eliminación innecesaria de proyectos!

***Los asuntos relacionados con los derechos de autor son complicados.*** Puede ser muy difícil determinar si una obra en particular está o no protegida por derechos de autor. Por ejemplo, los hechos (incluidos los datos) generalmente no tienen derechos de autor. Las palabras y frases cortas generalmente no tienen derechos de autor. Las direcciones URL y los nombres de dominio generalmente no tienen derechos de autor. Dado que solo puede usar el proceso de la DMCA para dirigirse a contenido que está protegido por derechos de autor, debe hablar con un abogado si tiene preguntas sobre si su contenido está protegido o no.

***Podría recibir una contranotificación.*** Cualquier usuario afectado por su notificación de eliminación podría decidir enviarle una [contranotificación](/es/site-policy/content-removal-policies/guide-to-submitting-a-dmca-counter-notice). Si lo hacen, volveremos a habilitar su contenido dentro de 10 a 14 días, a menos que nos notifique que ha iniciado una acción legal para evitar que el usuario participe en actividades infractoras relacionadas con el contenido en GitHub.

***Su queja se publicará.*** Como se señala en nuestra [Directiva de eliminación de la DMCA](/es/site-policy/content-removal-policies/dmca-takedown-policy#e-transparency), después de eliminar la información personal, publicamos todas las notificaciones sobre eliminaciones completas y procesables en <https://github.com/github/dmca>.

***GitHub no es el juez.*** GitHub ejerce poca discreción en el proceso aparte de determinar si los avisos cumplen con los requisitos mínimos de la DMCA. Corresponde a las partes (y sus abogados) evaluar el mérito de sus reclamaciones, teniendo en cuenta que las notificaciones deben hacerse bajo pena de perjurio.

[Su queja debe...](#your-complaint-must-)
----------

1. **Incluya la siguiente declaración: «He leído y entiendo la Guía de GitHub para presentar una notificación a la DMCA».** No nos negaremos a procesar una queja completa si no incluye esta declaración. Pero sabremos que no ha leído estas pautas y es posible que le pidamos que vuelva y lo haga.

2. **Identifique la obra protegida por derechos de autor que cree que se ha infringido.** Esta información es importante porque ayuda al usuario afectado a evaluar su reclamo y le brinda la posibilidad de comparar su trabajo con el de ellos. La especificidad de su identificación dependerá de la naturaleza del trabajo que crea que se ha infringido. Si ha publicado su trabajo, es posible que pueda volver a vincularlo a una página web donde se encuentre. Si es propietario y no está publicado, puede describirlo y explicar que es propietario. Si lo ha registrado en la Oficina de derechos de autor, debe incluir el número de registro. Si alega que el contenido alojado es una copia directa y literal de su trabajo, también puede explicar ese hecho.

3. **Identifique el material que alega que está infringiendo la obra protegida por derechos de autor que se indica en el punto 2 anterior.** Es importante ser lo más específico posible en su identificación. Esta identificación debe ser razonablemente suficiente para permitir que GitHub localice el material. Como mínimo, esto significa que debe incluir la URL del material que presuntamente infringe sus derechos de autor. Si alega que menos de un repositorio completo infringe, identifique los archivos específicos o los números de línea dentro de un archivo que alega que infringe. Si alega que todo el contenido de una URL infringe, sea explícito al respecto también.

   * Tenga en cuenta que GitHub *no* deshabilita automáticamente las [bifurcaciones](/es/site-policy/content-removal-policies/dmca-takedown-policy#b-what-about-forks-or-whats-a-fork) al deshabilitar un repositorio principal. Si ha investigado y analizado las bifurcaciones de un repositorio y cree que también están infringiendo, identifique explícitamente cada bifurcación presuntamente infractora. Confirme también que ha investigado cada caso individual y que sus declaraciones juradas se aplican a cada bifurcación identificada. En casos excepcionales, es posible que esté alegando una infracción de derechos de autor en un repositorio completo que se está bifurcando activamente. Si en el momento en que envió su notificación, identificó todas las bifurcaciones existentes de ese repositorio como presuntamente infractoras, procesaríamos un reclamo válido contra todas las bifurcaciones en esa red en el momento en que procesemos la notificación. Haríamos esto dada la probabilidad de que todas las bifurcaciones recién creadas tuvieran el mismo contenido. Además, si la red denunciada que contiene el contenido presuntamente infractor tiene más de cien (100) repositorios y, por lo tanto, sería difícil revisarla en su totalidad, podemos considerar deshabilitar toda la red si indica en su aviso que, "Basado sobre el número representativo de bifurcaciones que ha revisado, creo que todas o la mayoría de las bifurcaciones están infringiendo en la misma medida que el repositorio principal". Su declaración jurada se aplicaría a esta declaración.

4. **Explique qué tendría que hacer el usuario afectado para subsanar la infracción de derechos.** Una vez más, la especificidad es importante. Cuando transmitamos su queja al usuario, esto le indicará lo que debe hacer para evitar que se deshabilite el resto de su contenido. ¿El usuario solo necesita agregar una declaración de atribución? ¿Necesitan eliminar ciertas líneas dentro de su código o archivos completos? Por supuesto, entendemos que, en algunos casos, se puede alegar que todo el contenido de un usuario infringe y no hay nada que puedan hacer salvo eliminarlo todo. Si ese es el caso, por favor aclare eso también.

5. **Proporcione su información de contacto.** Incluya su dirección de correo electrónico, nombre, número de teléfono y dirección física.

6. **Proporcione la información de contacto, si la conoce, del presunto infractor.** Por lo general, esto se cumplirá proporcionando el nombre de usuario de GitHub asociado con el contenido presuntamente infractor. Pero puede haber casos en los que tenga conocimiento adicional sobre el presunto infractor. Si es así, por favor comparta esa información con nosotros.

7. **Incluya la siguiente declaración: «Creo de buena fe que el uso de los materiales con derechos de autor descritos anteriormente en las páginas web infractoras no está autorizado por su propietario, su representante o la ley. He tenido en cuenta la doctrina del uso justo».**

8. **Incluya también la siguiente declaración: «Juro, bajo pena de perjurio, que la información contenida en esta notificación es exacta y que soy el propietario de los derechos de autor o estoy autorizado para actuar en nombre del propietario de un derecho exclusivo que supuestamente se infringe».**

9. **Incluya su firma física o electrónica.**

[Quejas sobre la tecnología antielusión](#complaints-about-anti-circumvention-technology)
----------

La Ley de derechos de autor también prohíbe la elusión de las medidas tecnológicas que controlan efectivamente el acceso a obras protegidas por derechos de autor. Si considera que el contenido alojado en GitHub vulnera esta prohibición, envíenos un informe a través de nuestro[Formulario de reclamaciones de copyright](https://github.com/contact/dmca). Un reclamo de elusión debe incluir los siguientes detalles sobre las medidas técnicas implementadas y la forma en que el proyecto acusado las elude. Específicamente, el aviso a GitHub debe incluir declaraciones detalladas que describan:

1. Cuáles son las medidas técnicas;
2. Cómo controlan efectivamente el acceso al material protegido por derechos de autor; y
3. Cómo el proyecto acusado está diseñado para eludir sus medidas tecnológicas de protección descritas anteriormente.

[Cómo presentar su queja](#how-to-submit-your-complaint)
----------

La vía más rápida para obtener una respuesta consiste en facilitar su información y responder a la totalidad de las preguntas en nuestro[Formulario de reclamaciones de copyright](https://github.com/contact/dmca).

También puede enviar una notificación por correo electrónico a [copyright@github.com](mailto:copyright@github.com). Puede incluir un archivo adjunto si lo desea, pero también incluya una versión de texto sin formato de su carta en el cuerpo de su mensaje.

Si debe enviar su notificación por correo postal, también puede hacerlo, pero tardaremos *mucho* más tiempo en recibirlo y responder. Los avisos que recibimos por correo electrónico de texto sin formato tienen una respuesta mucho más rápida que los archivos adjuntos en PDF o el correo físico. Si aún desea enviarnos su aviso por correo, nuestra dirección física es:

```
GitHub, Inc
Attn: DMCA Agent
88 Colin P Kelly Jr St
San Francisco, CA. 94107

```
