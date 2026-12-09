Términos del programa de investigación de GitHub - Documentación de GitHub(function(){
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
4. Términos del programa de investigación de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Términos del programa de investigación de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-research-program-terms)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-research-program-terms.md)

En este artículo
----------

* [A. Sus Comentarios](#a-your-feedback)

* [B. Confidencialidad](#b-confidentiality)

* [C. Reserva de Derechos](#c-reservation-of-rights)

* [D. Privacidad](#d-privacy)

* [E. Términos de Servicios y de Software de GitHub](#e-github-services-and-software-terms)

* [F. Renuncia de Garantías](#f-disclaimer-of-warranties)

* [G. Limitación de responsabilidad](#g-limitation-of-liability)

* [H. Disposiciones adicionales](#h-miscellaneous)

¡Bienvenido al Programa de investigación de GitHub (el "Programa")! Para participar, necesitaremos que acepte un conjunto especial de términos, el Acuerdo del programa de investigación de GitHub ("Acuerdo").

Este Acuerdo es un acuerdo legal entre usted ("usted", "su") y GitHub, Inc. ("GitHub", "nosotros" o "nosotros"). Asegúrese de leer este Acuerdo detenidamente: solo puede ser un participante del Programa si acepta todos los términos de este Acuerdo. Al participar en el Programa de cualquier manera, por ejemplo, al acceder a información sobre productos o servicios de GitHub que aún no están disponibles para el público en general, usted acepta estar sujeto a todos los términos de este Acuerdo.

[A. Sus Comentarios](#a-your-feedback)
----------

Siempre estamos tratando de mejorar nuestros productos y servicios, y sus comentarios como participante del Programa nos ayudarán a hacerlo. Si elige darnos ideas, conocimientos, algoritmos, contribuciones de código, sugerencias, solicitudes de mejora, recomendaciones o cualquier otro comentario sobre nuestros productos o servicios a través del Programa (colectivamente, "Comentarios"), entonces necesitamos los derechos legales utilizar y analizar esa información para esos fines. En términos legales, eso significa que otorgas a GitHub una licencia libre de regalías, totalmente pagada, mundial, transferible, sublicenciable, irrevocable y perpetua para implementar, usar, modificar, explotar comercialmente y/o incorporar los Comentarios en nuestros productos y servicios. y documentación.

[B. Confidencialidad](#b-confidentiality)
----------

GitHub puede brindarle acceso a información especial que no está disponible para el resto del mundo con el fin de proporcionarnos comentarios a través del Programa (el "Propósito"). Debido a la naturaleza confidencial de esta información, es importante que nos aseguremos de que la mantenga en secreto.

Usted acepta que cualquier información no pública que compartamos con usted o a la que pueda tener acceso como participante del Programa se considerará información confidencial de GitHub (colectivamente, "Información confidencial"), independientemente de si está marcada o identificada como tal. Usted acepta usar dicha Información Confidencial únicamente para el Propósito mencionado anteriormente, y no para ningún otro propósito. Debe tener el mismo grado de cuidado que tendría con su información confidencial, pero no menos que las precauciones razonables para evitar cualquier uso, divulgación, publicación o difusión no autorizados de nuestra Información confidencial. Usted promete no divulgar, publicar o difundir ninguna Información Confidencial a ningún tercero.

Usted comprende que la divulgación o el uso no autorizados de nuestra Información confidencial podría causarnos un daño irreparable y una lesión significativa que puede ser difícil de cuantificar para nosotros. En consecuencia, acepta que tendremos derecho a solicitar medidas cautelares inmediatas para asegurarnos de que cumple con este Acuerdo, además de cualquier otro derecho y recurso que podamos tener. Si la ley, el reglamento o una orden vinculante válida de un tribunal de jurisdicción competente le exige que divulgue nuestra Información confidencial, puede hacerlo, pero solo si nos notifica antes de hacerlo y hace todo lo posible para limitar dicha divulgación y para buscar un tratamiento confidencial y protector de dicha información.

Las obligaciones de esta sección 2 no se aplicarán a aquella información que pueda acreditar que: (i) estaba a disposición del público de forma general antes de que se la reveláramos; (ii) pasó a estar a disposición del público de forma general después de que se la reveláramos, sin que mediara acción u omisión por su parte, o por parte de sus empleados o personal subcontratado; (iii) tenía conocimiento de ella antes de que se la reveláramos a usted; (iv) le fue revelada por un tercero, que no tenía ninguna obligación de confidencialidad con respecto a ella; (v) la desarrolló usted de forma independiente sin vulnerar ninguna obligación de confidencialidad con nosotros o con terceros; o (vi) le dimos permiso para revelarla, en un escrito firmado por uno de nuestros representantes autorizados.

[C. Reserva de Derechos](#c-reservation-of-rights)
----------

Toda la información confidencial sigue siendo propiedad única y exclusiva de GitHub. Ninguna de las partes adquiere ningún derecho de propiedad intelectual en virtud de este Acuerdo, a menos que se especifique expresamente en este documento.

[D. Privacidad](#d-privacy)
----------

Al participar en este Programa, acepta que usemos su información personal para fines de investigación y no para otros fines. Como parte del Programa, podemos usar su información personal para comunicarnos con usted o conservar su información para comunicarnos con usted en una fecha posterior. La información personal no incluye información de identificación no personal agregada. Podemos utilizar información agregada u otra información de identificación no personal recopilada a través del programa para operar, analizar y mejorar nuestros productos y servicios.

Puede retirar su consentimiento en cualquier momento y solicitar el acceso o la eliminación de la información personal que tenemos sobre usted. Para obtener más información sobre cómo acceder, actualizar, modificar o eliminar la información personal que GitHub recopila a través del Programa, consulte la [Declaración de privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement) o póngase en contacto con nosotros a través de nuestro[Formulario de contacto de privacidad](https://github.com/contact/privacy).

[E. Términos de Servicios y de Software de GitHub](#e-github-services-and-software-terms)
----------

Si se requiere acceso a los servicios o al software de GitHub para participar en determinados estudios o actividades del Programa, entonces se aplicarán los servicios o el acuerdo de software aplicables a su uso de esos productos (los "Términos de aplicación general"). En el caso de un conflicto directo entre este Acuerdo y los Términos de aplicación general, prevalecerán sus Términos de aplicación general, excepto con respecto a cualquier uso de Información confidencial (como se define a continuación), en cuyo caso prevalecerá este Acuerdo.

[F. Renuncia de Garantías](#f-disclaimer-of-warranties)
----------

Toda la Información confidencial y otros materiales que reciba a través del Programa se proporcionan "tal cual" y sin garantía de ningún tipo. Sin limitar esto, renunciamos expresamente a todas las garantías, ya sean expresas, implícitas o legales, con respecto al Programa, incluidas, entre otras, cualquier garantía de comerciabilidad, idoneidad para un propósito particular, título, seguridad, precisión y no infracción.

[G. Limitación de responsabilidad](#g-limitation-of-liability)
----------

Salvo que lo prohíba la ley, usted comprende y acepta que no seremos responsables ante usted ni ante terceros por ninguna pérdida de ganancias, uso, fondo de comercio o datos, ni por ningún daño incidental, indirecto, especial, consecuente o ejemplar.

Nuestra responsabilidad es limitada ya sea que hayamos sido informados o no de la posibilidad de dichos daños, e incluso si se determina que un remedio establecido en este Acuerdo no ha cumplido con su propósito esencial. No tendremos ninguna responsabilidad por cualquier falla o retraso debido a asuntos fuera de nuestro control razonable.

[H. Disposiciones adicionales](#h-miscellaneous)
----------

### [1. Legislación Aplicable](#1-governing-law) ###

Excepto en la medida en que la ley aplicable disponga lo contrario, este Acuerdo entre usted y GitHub y cualquier acceso o uso del Sitio web o el Servicio se rigen por las leyes federales de los Estados Unidos de América y las leyes del Estado de California, sin importar a las disposiciones sobre conflicto de leyes. Usted y GitHub aceptan someterse a la jurisdicción y competencia exclusivas de los tribunales ubicados en la ciudad y el condado de San Francisco, California.

### [2. No Transferibilidad](#2-non-assignability) ###

GitHub puede ceder o delegar este Acuerdo, en su totalidad o en parte, a cualquier persona o entidad en cualquier momento con o sin su consentimiento, incluida la concesión de licencia en la Sección A. No puede ceder ni delegar ningún derecho u obligación en virtud de este Acuerdo sin nuestro consentimiento previo por escrito, y cualquier cesión y delegación no autorizada por su parte es nula.

### [3. Conservación, no renuncia y subsistencia](#3-severability-no-waiver-and-survival) ###

Si alguna parte de este Acuerdo se considera inválida o inaplicable, esa parte del Acuerdo se interpretará para reflejar la intención original de las partes. Las partes restantes permanecerán en plena vigencia y efecto. Cualquier falla por parte de GitHub para hacer cumplir cualquier disposición de este Acuerdo no se considerará una renuncia a nuestro derecho a hacer cumplir dicha disposición. Nuestros derechos bajo este Acuerdo sobrevivirán a cualquier terminación de este Acuerdo.

### [4. Enmiendas; Acuerdo completo](#4-amendments-complete-agreement) ###

Este Acuerdo solo podrá modificarse mediante una enmienda por escrito firmada por un representante autorizado de GitHub. Este Acuerdo, junto con los Términos de aplicación general y la Declaración de privacidad de GitHub, representan la declaración completa y exclusiva del acuerdo entre usted y nosotros. Este Acuerdo reemplaza cualquier propuesta o acuerdo anterior oral o escrito, y cualquier otra comunicación entre usted y GitHub relacionada con el tema de estos términos, incluidos los acuerdos de confidencialidad o no divulgación.
