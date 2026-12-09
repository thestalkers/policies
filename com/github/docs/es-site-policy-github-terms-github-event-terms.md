Términos del evento de GitHub - Documentación de GitHub(function(){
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
3. [Términos de GitHub](/es/site-policy/github-terms)
4. Términos del evento de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Términos del evento de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-event-terms)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-event-terms.md)

En este artículo
----------

* [1. Requisitos básicos para asistir, incluido el Código de conducta del Evento](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)

* [2. Imágenes y videos](#2-pictures-and-videos)

* [3. Uso compartido de la información](#3-information-sharing)

* [4. Riesgo, responsabilidad e indemnización](#4-risk-liability-and-indemnity)

* [5. Rescisión](#5-termination)

* [6. Elección de legislación y fuero](#6-choice-of-law-and-venue)

* [7. Disposiciones varias](#7-miscellaneous-terms)

Al confirmar la asistencia o asistir a un evento de GitHub, incluidos todos los eventos o actividades organizados por GitHub en asociación con el evento de GitHub (colectivamente, el "Evento"), indica que ha leído, comprendido y aceptado los siguientes Términos del Evento de GitHub (en adelante los "Términos del Evento").

[1. Requisitos básicos para asistir, incluido el Código de conducta del Evento](#1-basic-requirements-to-attend---including-the-event-code-of-conduct)
----------

Para participar en el Evento, usted declara que

* Usted tiene la capacidad y la autoridad que se necesitan para aceptar estos Términos del Evento;
* Ha leído y comprendido estos Términos del Evento y el [Términos de Servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service);
* Usted acepta cumplir con el [Código de Conducta del Evento](/es/site-policy/github-terms/github-event-code-of-conduct); y
* Si se sirve alcohol en el Evento, deberá tener al menos 21 años de edad o haber cumplido la mayoría de edad legal para beber en la ubicación donde se celebra el Evento.

Si se le pide que detenga el comportamiento considerado abusivo o prohibido, deberá cumplir con lo solicitado inmediatamente. Si infringiera el [Código de conducta del Evento](/es/site-policy/github-terms/github-event-code-of-conduct) o estos Términos del Evento, los organizadores del Evento pueden tomar las medidas que consideren apropiadas, incluida la advertencia al infractor o la expulsión del Evento sin reembolso. Debe obedecer en todo momento las instrucciones o indicaciones de los organizadores del Evento.

[2. Imágenes y videos](#2-pictures-and-videos)
----------

GitHub y sus socios, agentes o contratistas suelen tomar fotos y videos en el Evento. Al participar o asistir al Evento, acepta que puede aparecer en algunas de estas fotos y videos, y autoriza el uso de ellos por parte de GitHub durante y después del Evento.

Además, si toma fotos o videos en el Evento y los comparte con GitHub, nos autoriza a usarlos de la misma manera, por lo que estará declarando que los asistentes que aparecen en sus fotos y videos también han dado su consentimiento para tal uso.

[3. Uso compartido de la información](#3-information-sharing)
----------

Los patrocinadores de eventos, los expositores y otros terceros pueden solicitar directamente su información personal u otra información en sus cabinas de exposición, eventos auxiliares o presentaciones. Proporcionar cualquier información a ellos es una decisión voluntaria y opcional, por lo que usted debe revisar sus políticas de privacidad para determinar cómo tratarán su información personal y si se siente cómodo con ese tratamiento.

Si durante el evento usted proporciona su información a un patrocinador, expositor o tercero, por ejemplo al (1) confirmar asistencia o a asistir a una sesión o programa hospedado por un tercero que no sea GitHub, (2) presentar su distintivo para examinar en una cabina de expositor o sesión de interrupción, (3) solicitar que un patrocinador se comunique con usted a través de su página virtual en githubuniverse.com, o (4) participar de una rifa, sorteo o evento promocional realizado por terceros que no sean GitHub, comprende y acepta que su información irá a una entidad que no es GitHub, por lo que GitHub no asume ninguna responsabilidad sobre cómo esa empresa usa o procesa su información personal. Usted debe revisar sus políticas de privacidad para determinar cómo tratarán su información personal y si se siente cómodo con ese tratamiento.

Los patrocinadores y expositores de eventos deben cumplir con los requisitos de privacidad de GitHub y toda la legislación aplicable, incluida la protección de los datos personales contra el uso, el acceso o la divulgación no autorizados.

[4. Riesgo, responsabilidad e indemnización](#4-risk-liability-and-indemnity)
----------

### [Asunción de riesgo](#assumption-of-risk) ###

Aunque intentamos crear un entorno seguro en el Evento, no podemos garantizar a los participantes una seguridad del 100%. Por favor contribuya a ayudar a reducir las probabilidades de ser herido en el Evento.

Usted acepta considerar cuidadosamente los riesgos inherentes a cualquier actividad en la que elija participar en el Evento y tomar las precauciones razonables antes de elegir asistir o participar en un Evento. Usted es responsable de sus propias acciones y de las consecuencias resultantes. Usted acepta asumir la responsabilidad de sus acciones y su participación en la máxima medida permitida por la ley. GitHub no es responsable de las lesiones o accidentes que pueda sufrir en el Evento.

### [Liberación de responsabilidad](#release-of-liability) ###

Por el presente, usted (esto incluye a usted, sus herederos, representantes personales o cesionarios, y cualquier otra persona que pueda presentar un reclamo en su nombre) libera, renuncia, descarga y se compromete a no demandar a GitHub y sus empresas matrices, subsidiarias, afiliadas, funcionarios, directores, socios, accionistas, miembros, agentes, empleados, proveedores, patrocinadores y voluntarios de todos y cada uno de los reclamos, demandas, causas de acción, daños, pérdidas o gastos (incluidos los costos judiciales y los honorarios razonables de los abogados) que puedan surgir de, resulten de, o se relacionen de alguna manera con su asistencia al Evento. Esta exención no se aplicará si GitHub es gravemente negligente o tiene una mala conducta.

### [Indemnizaciones](#indemnity) ###

Usted acepta indemnizar y eximir de responsabilidad a GitHub, sus matrices, subsidiarias, afiliadas, funcionarios, directores, empleados, agentes y representantes, incluidos los costos, responsabilidades y honorarios legales, de cualquier reclamo o demanda realizada por un tercero debido a, relacionado o conectado con su asistencia o conducta en el Evento.

[5. Rescisión](#5-termination)
----------

GitHub se reserva el derecho de revocar su permiso para asistir al Evento o prohibir o limitar su asistencia al Evento con o sin motivo, sin previo aviso o responsabilidad de ningún tipo. La totalidad de la Sección 4 de estos Términos del Evento seguirá aplicándose si su participación en el Evento finaliza.

[6. Elección de legislación y fuero](#6-choice-of-law-and-venue)
----------

La ley de California regirá estos Términos de eventos, así como cualquier reclamo, causa de acción o disputa que pueda surgir entre usted y GitHub (un "Reclamo"), sin tener en cuenta las disposiciones sobre conflictos de leyes. PARA CUALQUIER RECLAMO PRESENTADO POR CUALQUIERA DE LAS PARTES, USTED ACEPTA SOMETERSE A LA JURISDICCIÓN PERSONAL Y EXCLUSIVA Y LA SEDE EXCLUSIVA DE LOS TRIBUNALES ESTATALES Y FEDERALES UBICADOS EN EL CONDADO DE SAN FRANCISCO, CALIFORNIA.

[7. Disposiciones varias](#7-miscellaneous-terms)
----------

Usted acepta que no se representará a sí mismo como empleado, representante o agente de GitHub (a menos, por supuesto, que en realidad sea un empleado de GitHub).

Nos reservamos el derecho de cancelar el Evento o cualquier evento relacionado en cualquier momento, por cualquier motivo y sin responsabilidad ni perjuicio.

Si GitHub no hace uso ni hace cumplir ningún derecho o disposición de estos términos no significa que renuncia a dicho derecho o disposición. Si se determina que alguna disposición de estos términos es inaplicable o inválida, esa disposición se limitará o eliminará en la medida mínima necesaria para que los Términos del evento permanezcan en pleno vigor y efecto y exigibles.

Los puntos de vista expresados por cualquier asistente de eventos, orador, expositor o patrocinador no son necesariamente los de GitHub. Todos los asistentes, oradores, expositores y patrocinadores son los únicos responsables del contenido de todas las presentaciones y cualquier otro material utilizado en el Evento.

GitHub se reserva el derecho de actualizar estos Términos del Evento a su entera discreción y sin previo aviso. Estos Términos del Evento se aplican a todos los participantes del evento (asistentes, oradores, patrocinadores, expositores, personal y equipo). Se recomienda revisar estos Términos del Evento periódicamente.

Estos Términos del Evento se actualizaron por última vez el 7 de febrero de 2024.
