Código de conducta de eventos de GitHub - Documentación de GitHub(function(){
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
4. Código de conducta de eventos de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Código de conducta de eventos de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-event-code-of-conduct)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-event-code-of-conduct.md)

En este artículo
----------

* [Código de Conducta](#code-of-conduct)

* [Informar de un incidente](#reporting-an-incident)

* [Crédito](#credit)

[Código de Conducta](#code-of-conduct)
----------

Al asistir a un evento de GitHub, incluidos cualquiera de los eventos o actividades organizados por GitHub en asociación con el evento de GitHub (colectivamente, el "Evento"), indica que ha leído, comprende y acepta el siguiente Evento de GitHub Código de conducta (en adelante el "Código de conducta"). Este Código de Conducta se aplica a todos los asistentes, oradores, expositores, patrocinadores, organizadores, personal y voluntarios (colectivamente "Participantes del evento") en el Evento.

GitHub valora la participación de todos los participantes del evento y tiene como objetivo crear un evento en el que todos los participantes del evento tengan una experiencia agradable y satisfactoria. En consecuencia, se espera que todos los participantes del evento muestren respeto y cortesía a otros participantes del evento en todo el evento.

GitHub se dedica a brindar una experiencia positiva y libre de acoso para todos, independientemente de la edad, el género, la identidad y expresión de género, la orientación sexual, la discapacidad, la apariencia personal, el tamaño del cuerpo, el origen étnico, la raza, la religión, la nacionalidad o el nivel de experiencia.

No toleramos el acoso de los participantes del evento de ninguna forma, ni toleramos ningún comportamiento que razonablemente haga que otro participante del evento se sienta inseguro o temeroso por su bienestar físico o emocional. Toda la comunicación y comportamiento deben ser apropiados para un entorno profesional que incluya personas de diferentes orígenes.

Ejemplos de comportamiento alentado que contribuye a un ambiente positivo incluyen:

* Usar un lenguaje acogedor e inclusivo
* Ser respetuoso con los diferentes puntos de vista y experiencias.
* Aceptar con gracia la crítica constructiva
* Centrarse en lo que es mejor para todos en el evento
* Mostrar empatía hacia otros y hacia los participantes del evento

El comportamiento inaceptable incluye, pero no se limita a:

* El uso de lenguaje o imágenes sexualizados
* Contacto físico inadecuado, atención sexual o avances
* Comentarios o comportamiento de trolling, insultantes o despectivos
* Ataques personales o políticos a los participantes del evento
* Interrupción sostenida de las conversaciones o cualquier otro evento o actividades organizados por GitHub en asociación con el evento
* Intimidación, acecho, seguimiento o acoso de participantes del evento
* Fotografía o grabación de participantes del evento sin su consentimiento
* Acoso de cualquier tipo, incluso en forma de broma o ironía
* Conductas que razonablemente podrían considerarse inapropiadas en un entorno profesional

Cada participante del evento es enteramente responsable de sus propias acciones.

Gracias por ayudar a hacer de este un espacio acogedor y amigable para todos.

[Informar de un incidente](#reporting-an-incident)
----------

Si está siendo hostigado, observa que otra persona está siendo acosada, tiene cualquier otra preocupación o cree que un participante del evento no actúa de manera conforme con este Código de conducta, hable directamente con un responsable de seguridad de la ubicación o un empleado de GitHub para obtener ayuda urgente, o envíenos un correo electrónico a [events@github.com](mailto:events@github.com) para problemas no urgentes. Para situaciones que amenazan la vida, marque inmediatamente el 911.

Los empleados de GitHub estarán encantados de ayudar a los participantes del evento a ponerse en contacto con la seguridad o la policía local, escoltarlos a un lugar seguro o ayudar de cualquier otra forma a las personas que sufran acoso para que se sientan seguras durante el evento.

[Crédito](#credit)
----------

Algunas partes de este Código de Conducta se basan en el ejemplo de directiva contra el acoso de la wiki Geek Feminism, creada por Ada Initiative y otros voluntarios, bajo una licencia Creative Commons Zero.
