Términos de Servicio de GitHub - Documentación de GitHub(function(){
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
4. Términos de Servicio de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Términos de Servicio de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-terms-of-service)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-terms-of-service.md)

En este artículo
----------

* [Resumen](#summary)

* [Los Términos de servicio de GitHub](#the-github-terms-of-service)

* [A. Definiciones](#a-definitions)

* [B. Términos de la cuenta](#b-account-terms)

* [C. Uso aceptable](#c-acceptable-use)

* [D. Contenido Generado por el Usuario](#d-user-generated-content)

* [E. Repositorios privados](#e-private-repositories)

* [F. Infracción de derechos de autor y política de DMCA](#f-copyright-infringement-and-dmca-policy)

* [G. Aviso de Propiedad Intelectual](#g-intellectual-property-notice)

* [H. Términos de la API](#h-api-terms)

* [I. Términos Adicionales para los Productos de GitHub](#i-github-additional-product-terms)

* [J. Funciones de inteligencia artificial, entrenamiento y datos del usuario](#j-ai-features-training-and-your-data)

* [K. Vistas previas beta](#k-beta-previews)

* [L. Pago](#l-payment)

* [M. Cancelación y Resolución](#m-cancellation-and-termination)

* [N. Comunicaciones con GitHub](#n-communications-with-github)

* [O. Renuncia de Garantías](#o-disclaimer-of-warranties)

* [P. Limitación de responsabilidad](#p-limitation-of-liability)

* [Q. Liberación e Indemnización](#q-release-and-indemnification)

* [R. Modificaciones de estos Términos](#r-changes-to-these-terms)

* [S. Disposiciones adicionales](#s-miscellaneous)

¡Gracias por usar GitHub! Estamos felices de que estés aquí. Lea detenidamente este acuerdo de Términos de servicio antes de acceder o utilizar GitHub. Debido a que es un contrato tan importante entre nosotros y nuestros usuarios, hemos tratado de dejarlo lo más claro posible. Para su comodidad, hemos presentado estos términos en un breve resumen no vinculante seguido de los términos legales completos.

[Resumen](#summary)
----------

|                                                     Apartado                                                      |                                                                                                                          ¿Que puedes encontrar ahi?                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                                         [A. Definiciones](#a-definitions)                                         |                                                           Algunos términos básicos, definidos de una manera que lo ayudarán a comprender este acuerdo. Vuelva a consultar esta sección para obtener aclaraciones.                                                            |
|                                   [B. Términos de la Cuenta](#b-account-terms)                                    |                                                                                                      Estos son los requisitos básicos para tener una Cuenta en GitHub.                                                                                                       |
|                                       [C. Uso Aceptable](#c-acceptable-use)                                       |                                                                                                  Estas son las reglas básicas que debe seguir al usar su cuenta de GitHub.                                                                                                   |
|                         [D. Contenido Generado por el Usuario](#d-user-generated-content)                         |                                   Eres el propietario del contenido que publicas en GitHub. Sin embargo, tiene algunas responsabilidades al respecto, y le pedimos que nos otorgue algunos derechos para que podamos brindarle servicios.                                    |
|                                [E. Repositorios Privados](#e-private-repositories)                                |                                                                                      Esta sección habla sobre cómo GitHub tratará el contenido que publiques en repositorios privados.                                                                                       |
|              [F. Directivas de Derechos de Autor y DMCA](#f-copyright-infringement-and-dmca-policy)               |                                                                            Esta sección habla sobre cómo responderá GitHub si cree que alguien está infringiendo sus derechos de autor en GitHub.                                                                            |
|                       [G. Aviso de Propiedad Intelectual](#g-intellectual-property-notice)                        |                                                                                                     Esto describe los derechos de GitHub en el sitio web y el servicio.                                                                                                      |
|                                       [H. Términos de la API](#h-api-terms)                                       |                                                                           Estas son las reglas para usar las API de GitHub, ya sea que esté usando la API para desarrollo o recopilación de datos.                                                                           |
|                    [I. Términos Adicionales del Producto](#i-github-additional-product-terms)                     |                                                                                            Tenemos algunas reglas específicas para las características y los productos de GitHub.                                                                                            |
|[J. Funciones de inteligencia artificial, entrenamiento y datos del usuario](#j-ai-features-training-and-your-data)|Estos son los términos aplicables a GitHub Copilot y otras funciones de IA, incluida la forma en que pueden utilizarse sus datos para el desarrollo y la mejora de los modelos de inteligencia artificial y aprendizaje automático, así como los controles de los que dispone.|
|                                [K. Versiones preliminares beta](#k-beta-previews)                                 |                                                                             Estos son algunos de los términos adicionales que se aplican a las funciones de GitHub que aún están en desarrollo.                                                                              |
|                                               [L. Pago](#l-payment)                                               |                                                                                                Usted es responsable del pago. Somos responsables de facturarle con precisión.                                                                                                |
|                          [M. Cancelación y resolución](#m-cancellation-and-termination)                           |                                                                                                     Puede cancelar este acuerdo y cerrar su Cuenta en cualquier momento.                                                                                                     |
|                           [N. Comunicaciones con GitHub](#n-communications-with-github)                           |                                                          Solo utilizamos el correo electrónico y otros medios electrónicos para mantenernos contactar con nuestros usuarios. No proporcionamos soporte telefónico.                                                           |
|                            [O. Declinación de garantías](#o-disclaimer-of-warranties)                             |                                                        Brindamos nuestro servicio tal cual, y no hacemos promesas ni garantías sobre este servicio. **Lea este apartado detenidamente para saber qué debe esperar.**                                                         |
|                          [P. Limitación de responsabilidad](#p-limitation-of-liability)                           |              No seremos responsables de los daños o pérdidas que surjan de su uso o incapacidad para usar el servicio o que surjan de otro modo en virtud de este acuerdo. **Lea este apartado atentamente; en él se limitan nuestras obligaciones con usted.**              |
|                         [Q. Lanzamiento e indemnización](#q-release-and-indemnification)                          |                                                                                                     Usted es completamente responsable por el uso que haga del servicio.                                                                                                     |
|                  [R. Cambios de los presentes Términos del servicio](#r-changes-to-these-terms)                   |                                                                                Podemos modificar este acuerdo, pero le avisaremos con 30 días de anticipación sobre los cambios importantes.                                                                                 |
|                                    [S. Disposiciones varias](#s-miscellaneous)                                    |                                                                                          Consulte esta sección para obtener detalles legales, incluida nuestra elección de la ley.                                                                                           |

[Los Términos de servicio de GitHub](#the-github-terms-of-service)
----------

Fecha de entrada en vigor: 27 de abril de 2026

[A. Definiciones](#a-definitions)
----------

**Version abreviada:***estos son los términos básicos que utilizamos a lo largo del acuerdo y que tienen significados específicos. Debe saber a qué nos referimos cuando usamos cada uno de los términos. Aunque no le vayamos a examinar sobre ellos, son bastante útiles.*

1. Una "Cuenta" representa su relación legal con GitHub. Una "Cuenta personal" representa la autorización de un Usuario individual para iniciar sesión y utilizar el Servicio y sirve como identidad de Usuario en GitHub. Las "Organizaciones" son espacios de trabajo compartidos que pueden estar asociados con una sola entidad o con uno o más Usuarios donde varios Usuarios pueden colaborar en muchos proyectos a la vez. Una cuenta personal puede ser miembro de cualquier número de organizaciones.

2. El «Acuerdo» se refiere, de forma colectiva, a todos los términos, condiciones, avisos contenidos o a los que se hace referencia en este documento (los «Términos de Servicio» o los «Términos») y todas las demás normas de funcionamiento, directivas (incluida la Declaración de Privacidad de GitHub que está disponible en [github.com/site/privacy](https://github.com/site/privacy)) y los procedimientos que podemos publicar ocasionalmente en el Sitio Web. La mayoría de las directivas del sitio están disponibles en [docs.github.com/categories/site-policy](/es/site-policy).

3. “Función de IA” significa cualquier funcionalidad de GitHub o de sus Filiales que utilice tecnologías de aprendizaje automático o inteligencia artificial para generar Salidas, incluyendo GitHub Copilot, Copilot Autofix y cualesquiera otras funcionalidades identificadas en la documentación como basadas en dichas tecnologías.

4. “Filial” significa cualquier entidad que, directa o indirectamente, controle, sea controlada por o se encuentre bajo control común con una parte, entendiéndose por “control” la titularidad de más del cincuenta por ciento (50 %) del capital o de los derechos de propiedad, o la facultad de dirigir la gestión de dicha entidad. A efectos aclaratorios, Microsoft tiene la condición de Filial de GitHub.

5. «Versiones Preliminares Beta» se refiere al software, los servicios o las características identificadas como alfa, beta, versión preliminar, de acceso anticipado o de evaluación, o mediante palabras o expresiones con significados similares.

6. Por "Contenido" se entiende el código, el texto, los datos, la documentación, las imágenes, los gráficos, el software, los paquetes y demás materiales puestos a disposición a través del Servicio.

7. “GitHub”, “Nosotros” y “Nos” hacen referencia a GitHub, Inc., así como a sus directores, filiales, contratistas, licenciantes, directivos, agentes y empleados.

8. “Entrada” hace referencia a cualquier contenido o contexto proporcionado a una Función de IA, incluidas las indicaciones, los archivos adjuntos, el código existente en su área de trabajo y el historial de conversaciones.

9. "Salida" hace referencia a las respuestas y sugerencias, incluido el código u otros materiales, generados por una Función de IA.

10. “Servicio” hace referencia a las aplicaciones, el software, los productos y los servicios prestados por GitHub, incluidos los que se ofrecen a través del sitio web y cualquier versión preliminar beta.

11. Los términos “Usuario”, “Usted” y “Su” se refieren a la persona física, empresa u organización que haya visitado o esté utilizando el sitio web o el Servicio; que acceda o utilice cualquier parte de la Cuenta; o que dirija el uso de la Cuenta en el ejercicio de sus funciones. Un usuario debe tener al menos 13 años de edad. Se pueden aplicar términos especiales a las Cuentas comerciales o gubernamentales (consulte el [Apartado B(5): Términos Adicionales](#5-additional-terms)).

12. “Contenido generado por el usuario” significa el Contenido que usted u otros usuarios carguen, envíen o creen a través del Servicio.

13. El «Sitio Web» se refiere al sitio web de GitHub ubicado en [github.com](https://github.com/) y a todo el contenido, los servicios y los productos que proporciona GitHub en el Sitio Web o a través de él. También se refiere a los subdominios de Github.com propiedad de GitHub, como [education.github.com](https://education.github.com/) y [pages.github.com](https://pages.github.com/). Estos Términos también rigen los sitios web de conferencias de GitHub, como [githubuniverse.com](https://githubuniverse.com/), y sitios web de productos, como [electronjs.org](https://www.electronjs.org/). En ocasiones, los sitios web que pertenecen a GitHub pueden proporcionar términos del servicio diferentes o adicionales. Si esos términos adicionales entran en conflicto con este Acuerdo, los términos más específicos se aplican a la página o servicio correspondiente.

14. “Su Contenido” significa el contenido generado por el usuario que cargue, envíe o cree, incluidas las modificaciones efectuadas sobre el contenido que haya bifurcado o clonado. No incluye el contenido subyacente creado por terceros.

[B. Términos de la cuenta](#b-account-terms)
----------

**Versión abreviada:***las Cuentas Personales y las Organizaciones tienen diferentes controles administrativos; la Cuenta debe crearla un ser humano; usted debe ser mayor de 13 años; debe proporcionar una dirección de correo electrónico válida; y no puede tener más de una Cuenta gratuita. Usted es el único responsable de su Cuenta y de cualquier cosa que suceda mientras esté conectado a su Cuenta o utilizándola. Usted es responsable de proteger su Cuenta.*

### [1. Controles de la Cuenta](#1-account-controls) ###

* Usuarios. Sujeto a estos Términos, usted retiene el control administrativo final sobre su Cuenta personal y el Contenido dentro de ella.

* Organizaciones. El "propietario" de una Organización que se creó bajo estos Términos tiene el control administrativo final sobre esa Organización y el Contenido dentro de ella. Dentro del Servicio, un propietario puede gestionar el acceso de los Usuarios a los datos y proyectos de la Organización. Una Organización puede tener varios propietarios, pero debe haber al menos una Cuenta personal designada como propietario de una Organización. Si usted es el propietario de una Organización en virtud de estos Términos, lo consideramos responsable de las acciones que se realicen en o a través de esa Organización.

### [2. Información Requerida](#2-required-information) ###

Debe proporcionar una dirección de correo electrónico válida para completar el proceso de registro. Cualquier otra información que se solicite, como su nombre real, es opcional, a menos que acepte estos términos en nombre de una entidad jurídica (en cuyo caso necesitamos más información sobre ella) o si opta por una [Cuenta de Pago](#l-payment), en cuyo caso necesitaremos más información para realizar la facturación.

### [3. Requisitos de la Cuenta](#3-account-requirements) ###

Se establecen algunas normas básicas para las Cuentas en el Servicio de GitHub.

* Debe ser humano para crear una cuenta. No se permiten cuentas registradas por "bots" u otros métodos automatizados. Permitimos cuentas de máquina:
* Una cuenta de máquina es una Cuenta configurada por un ser humano individual que acepta los Términos en nombre de la Cuenta, proporciona una dirección de correo electrónico válida y es responsable de sus acciones. Una cuenta de máquina se utiliza exclusivamente para realizar tareas automatizadas. Múltiples usuarios pueden dirigir las acciones de una cuenta de máquina, pero el propietario de la Cuenta es el responsable final de las acciones de la máquina. No puede mantener más de una cuenta de máquina gratuita además de su cuenta personal gratuita.
* Una persona o entidad legal no puede mantener más de una cuenta gratuita (si también elige controlar una cuenta de máquina, está bien, pero solo se puede usar para ejecutar una máquina).
* Debe tener 13 años o más. Si bien estamos encantados de ver a jóvenes programadores brillantes entusiasmados por aprender a programar, debemos cumplir con la ley de los Estados Unidos. GitHub no dirige nuestro Servicio a niños menores de 13 años, y no permitimos ningún Usuario menor de 13 años en nuestro Servicio. Si descubrimos que hay algún Usuario menor de 13 años, [cerraremos la Cuenta de ese Usuario inmediatamente](#m-cancellation-and-termination). Si es residente de un país fuera de los Estados Unidos, la edad mínima de su país puede ser mayor; en tal caso, usted es responsable de cumplir con las leyes de su país.
* Su inicio de sesión solo puede ser utilizado por una persona, es decir, un solo inicio de sesión no puede ser compartido por varias personas. Una Organización paga solo puede proporcionar acceso a tantas Cuentas personales como lo permita su suscripción.
* No puede usar GitHub en violación de las leyes de sanciones o control de exportación de los Estados Unidos o cualquier otra jurisdicción aplicable. No puede usar GitHub si es un [Ciudadano Especialmente Designado (SDN)](https://www.treasury.gov/resource-center/sanctions/SDN-List/Pages/default.aspx), o trabaja en su nombre, o se le han impuesto bloqueos o prohibiciones de partes restringidas similares administradas por un organismo del gobierno de los EE. UU. GitHub puede permitir que personas en ciertos países o territorios sancionados accedan a ciertos servicios de GitHub de conformidad con las autorizaciones del gobierno de EE. UU. Para obtener más información, consulte nuestra [Directiva sobre Controles de Exportación](/es/site-policy/other-site-policies/github-and-trade-controls).

### [4. Seguridad de la Cuenta](#4-account-security) ###

Usted es responsable de mantener su Cuenta segura mientras usa nuestro Servicio. Ofrecemos herramientas como la autenticación de dos factores para ayudarlo a mantener la seguridad de su Cuenta, pero el contenido de su Cuenta y su seguridad dependen de usted.

* Usted es responsable de todo el contenido publicado y la actividad que ocurra en su Cuenta (incluso cuando el contenido sea publicado por otras personas que tengan Cuentas en su Cuenta).
* Usted es responsable de proteger su Cuenta y la contraseña. GitHub no puede y no será responsable de ninguna pérdida o daño por su incumplimiento de esta obligación de seguridad.
* Notificará a GitHub de inmediato mediante el [Portal de soporte técnico de GitHub](https://support.github.com/) si se da cuenta de cualquier uso o acceso no autorizado a nuestro Servicio a través de su Cuenta, incluido cualquier uso no autorizado de su contraseña o Cuenta.

### [5. Términos Adicionales](#5-additional-terms) ###

En algunas situaciones, los términos de terceros pueden aplicarse a su uso de GitHub. Por ejemplo, puede ser miembro de una organización en GitHub con sus propios términos o acuerdos de licencia; puede descargar una aplicación que se integre con GitHub; o puede usar GitHub para autenticarse en otro servicio. Tenga en cuenta que, si bien estos Términos constituyen nuestro acuerdo total con usted, los términos de otras partes rigen sus relaciones con usted.

Si usted es un Usuario del gobierno de EE. UU. u obtiene acceso al Servicio de GitHub o lo usa en calidad de miembro de dicho gobierno, se aplicará la [Enmienda del Gobierno de EE. UU. a los Términos de Servicio de GitHub](/es/site-policy/site-policy-deprecated/amendment-to-github-terms-of-service-applicable-to-us-federal-government-users) y usted acepta sus cláusulas.

Si se ha registrado en GitHub Enterprise Cloud, se le aplicará el [Anexo de Enterprise Cloud](/es/site-policy/site-policy-deprecated/github-enterprise-service-level-agreement) y usted acepta sus cláusulas.

[C. Uso aceptable](#c-acceptable-use)
----------

**Versión abreviada:***GitHub aloja una amplia variedad de proyectos colaborativos de todo el mundo, pero esa colaboración solo funciona si nuestros usuarios son capaces de trabajar juntos de buena fe. Mientras usa el servicio, debe cumplir los términos de este apartado, que incluyen algunas restricciones sobre el contenido que puede publicar, su conducta en el servicio y otras limitaciones. En resumen, rogamos a los usuarios que se comporten de una forma excelente los unos con los otros.*

Su uso del sitio web y el servicio no debe violar ninguna ley aplicable, incluidas las leyes de derechos de autor o marcas registradas, las leyes de sanciones o control de exportaciones, u otras leyes en su jurisdicción. Usted es responsable de asegurarse de que su uso del Servicio cumpla con las leyes y las reglamentaciones aplicables.

Usted acuerda que, bajo ninguna circunstancia, incumplirá nuestras [Directrices de Uso Aceptable](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies) o las [Directrices de la Comunidad](/es/site-policy/github-terms/github-community-guidelines).

[D. Contenido Generado por el Usuario](#d-user-generated-content)
----------

**Versión abreviada:***usted es el propietario del contenido que crea, pero nos otorga ciertos derechos sobre él para que podamos mostrar y compartir el contenido que publica. Aun así, usted tiene el control de su contenido y es responsable de él, y los derechos que nos otorga se limitan a los que necesitamos para ofrecer el servicio. Tenemos derecho a eliminar contenido o cerrar Cuentas si es necesario.*

### [1. Responsabilidad respecto al Contenido Generado por el Usuario](#1-responsibility-for-user-generated-content) ###

Usted es responsable de Su Contenido, así como de cualquier daño o perjuicio que del mismo se derive. Esto incluye el Contenido que usted publique, cargue o ponga a disposición mediante el Servicio. No somos responsables de ninguna exhibición pública ni del uso indebido de Su Contenido.

### [2. GitHub Puede Eliminar Contenido](#2-github-may-remove-content) ###

Podremos rechazar o eliminar el Contenido generado por el usuario que infrinja la legislación aplicable o nuestros términos y políticas. El acceso a repositorios privados se limita exclusivamente a lo dispuesto en el apartado E. El Contenido mostrado en GitHub Mobile podrá estar sujeto a los términos de la App Store.

### [3. Titularidad y concesión de licencias](#3-ownership-and-license-grants) ###

Usted conserva la titularidad de Su Contenido. Si publica Contenido que no haya sido creado por usted, será responsable de garantizar que dispone de los derechos necesarios para su publicación y de cumplir con las licencias que resulten aplicables.

Usted nos concede a nosotros y a otros Usuarios las licencias establecidas en los apartados D.4 y D.8. Las presentes licencias se aplican a Su Contenido. Si Su Contenido ya incluye una licencia que nos otorga los permisos necesarios, no se requerirá ninguna licencia adicional. Usted no tendrá derecho a percibir pago alguno por estos derechos. Las licencias se extinguen cuando usted elimine Su Contenido, salvo que otros Usuarios lo hayan bifurcado.

### [4. Concesión de Licencia a Nosotros](#4-license-grant-to-us) ###

Usted concede a GitHub y a nuestras Filiales el derecho a almacenar, alojar, archivar, analizar, mostrar y reproducir Su Contenido en la medida necesaria para la prestación, desarrollo y mejora del Servicio, incluido el entrenamiento de funciones de IA, así como para el entrenamiento, desarrollo y mejora de los modelos y tecnologías de inteligencia artificial y aprendizaje automático de nuestras Filiales. Esta licencia incluye el derecho a realizar acciones como, por ejemplo, copiarlo en nuestra base de datos y realizar copias de seguridad; mostrárselo a usted y a otros Usuarios; procesarlo para crear un índice de búsqueda o analizarlo de cualquier otra forma en nuestros servidores; compartirlo con otros Usuarios y reproducirlo, en caso de que su contenido sea, por ejemplo, música o vídeo. A efectos de aclaración, el uso de Su Contenido para el desarrollo, entrenamiento y mejora de modelos y tecnologías de inteligencia artificial y aprendizaje automático de GitHub y nuestras Filiales se entiende comprendido en el alcance de esta licencia y no constituye una venta ni ninguna otra transferencia restringida de Su Contenido.

### [5. Concesión de Licencia a Otros Usuarios](#5-license-grant-to-other-users) ###

Su Contenido público, incluidas incidencias, comentarios y contribuciones a repositorios de otros Usuarios, podrá ser consultado por terceros. Al configurar sus repositorios como públicos, usted consiente que terceros puedan visualizarlos y “bifurcarlos” (esto es, crear sus propias copias dentro del Servicio en repositorios bajo su control).

Al hacer público un repositorio, usted concede a otros Usuarios una licencia no exclusiva y de ámbito mundial para usar, mostrar, ejecutar y reproducir (mediante bifurcación) Su Contenido a través del Servicio, en la medida en que lo permita la funcionalidad de GitHub. Usted podrá otorgar derechos adicionales mediante la [adopción de una licencia](/es/communities/setting-up-your-project-for-healthy-contributions/adding-a-license-to-a-repository#including-an-open-source-license-in-your-repository). Si publica Contenido que no haya creado o del que no sea titular, será responsable de garantizar que dicho Contenido se encuentre debidamente licenciado en términos que permitan tales usos.

### [6. Contribuciones en Virtud de una Licencia de Repositorio](#6-contributions-under-repository-license) ###

Cada vez que agrega Contenido a un repositorio que contiene un aviso de licencia, otorga la licencia de ese Contenido bajo los mismos términos y acepta que tiene derecho a licenciar ese Contenido bajo esos términos. Si tiene un acuerdo separado para licenciar ese Contenido bajo diferentes términos, como un acuerdo de licencia de colaborador, ese acuerdo prevalecerá.

¿No es así como funciona ya? Sí. Esto es ampliamente aceptado como norma en la comunidad de código abierto; comúnmente se le conoce por la abreviatura "entrante = saliente". Solo lo estamos haciendo explícito.

### [7. Derechos Morales](#7-moral-rights) ###

Usted conserva todos los derechos morales sobre Su Contenido que cargue, publique o envíe a cualquier parte del Servicio, incluidos los derechos de integridad y atribución. No obstante, usted renuncia a dichos derechos y se compromete a no hacerlos valer frente a nosotros o nuestras Filiales, con el fin de permitir que GitHub y nuestras Filiales ejerzan razonablemente los derechos otorgados en el apartado D.4, pero no en otros supuestos.

En la medida en que este acuerdo no sea exigible por la ley aplicable, usted otorga a GitHub los derechos que necesitamos para usar Su Contenido sin atribución y para hacer adaptaciones razonables de Su Contenido según sea necesario para presentar el Sitio web y brindar el Servicio.

### [8. Repositorios públicos y acceso conforme a la ley](#8-public-repositories-and-lawful-access) ###

Al optar por aportar Contenido a un repositorio público, usted decide y nos instruye a que dicho Contenido sea accesible a cualquier persona en Internet. Salvo que se disponga expresamente en el presente documento, estos Términos no limitan el acceso ni el uso lícito del contenido de los repositorios públicos por parte de terceros ni por GitHub o sus Filiales.

### [9. Reciprocidad de acceso](#9-access-reciprocity) ###

Mediante el uso de medios automatizados para acceder, recopilar o usar de cualquier otra manera («Acceso») el contenido cuyo acceso sea público en el servicio para desarrollar o entrenar cualquier modelo de inteligencia artificial disponible comercialmente, sistema de aprendizaje automático o tecnología similar (un «Sistema de inteligencia artificial comercial»), el usuario renuncia a todas y cada una de las directivas, términos, condiciones o disposiciones contractuales que rigen productos, servicios, sitios web o conjuntos de datos que sean de su propiedad o estén bajo su responsabilidad y que pudieran imponer prohibiciones, restricciones o condiciones para que GitHub acceda a cualquier dato, información o contenido accesible públicamente asociado a sus productos o servicios, incluso para desarrollar o entrenar cualquier sistema de inteligencia artificial comercial. Asimismo, acepta no imponer medidas técnicas o especiales destinadas a restringir dicho acceso o a tomar represalias en este sentido.

El apartado D.9 no resultará de aplicación al Acceso efectuado exclusivamente con fines de investigación académica ni cuando, en la fecha de acceso al Contenido, el número de usuarios activos mensuales de los productos o servicios que usted ponga a disposición sea inferior a 700 millones durante el mes natural anterior. Para los fines de esta sección, «usted» se referirá a usted y a cualquier entidad que directa o indirectamente esté bajo su control o bajo un control conjunto del que usted forme parte (afiliados).

[E. Repositorios privados](#e-private-repositories)
----------

**Versión abreviada:***el contenido de los repositorios privados se trata como confidencial y solo se accede al mismo conforme a lo dispuesto en el siguiente apartado E.3, con fines de seguridad, para asistir al propietario del repositorio en cuestiones de soporte, para preservar la integridad del Servicio, para el cumplimiento de obligaciones legales, cuando existan indicios de posible infracción legal o con su consentimiento.*

### [1. Control de Repositorios Privados](#1-control-of-private-repositories) ###

Algunas Cuentas pueden tener repositorios privados, que permiten al Usuario controlar el acceso al Contenido.

### [2. Confidencialidad de los Repositorios Privados](#2-confidentiality-of-private-repositories) ###

GitHub considera que el contenido de los repositorios privados es confidencial para ti. GitHub protegerá el contenido de los repositorios privados del uso, acceso o divulgación no autorizados de la misma manera que lo haríamos para proteger nuestra propia información confidencial de naturaleza similar y en ningún caso con menos de un grado de cuidado razonable.

### [3. Acceso](#3-access) ###

Usted mantiene el control sobre el acceso al contenido de sus repositorios privados. GitHub considera confidencial el contenido de los repositorios privados, conforme a lo establecido en el apartado E.2, y su personal no accederá a dicho contenido sin su consentimiento, salvo en los siguientes supuestos:

* por motivos de seguridad;
* para el escaneo automatizado o la revisión manual de vulnerabilidades conocidas, malware activo u otro contenido que se sepa que infringe nuestros Términos del servicio;
* para prestar asistencia al propietario del repositorio en relación con un asunto de soporte;
* para mantener la integridad del Servicio o
* para cumplir con nuestras obligaciones legales si tenemos razones para creer que los contenidos vulneran la ley.

Puede optar por habilitar el acceso adicional a sus repositorios privados. Por ejemplo:

* Puede habilitar varios servicios o funciones de GitHub que requieren derechos adicionales sobre Su Contenido en repositorios privados. Estos derechos pueden variar según el servicio o la función, pero GitHub continuará tratando el Contenido de su repositorio privado como confidencial. Si esos servicios o funciones requieren derechos además de los que necesitamos para proporcionar el Servicio GitHub, proporcionaremos una explicación de esos derechos.
* Si facilita el contenido de su repositorio privado como Entrada a las Funciones de IA, podremos utilizar dicha Entrada para la prestación, desarrollo, entrenamiento y mejora del Servicio, incluidas las Funciones de IA. Su derecho de exclusión conforme al [apartado J.3](#3-development-and-improvement-using-your-input-and-output) resulta aplicable al uso del contenido de repositorios privados. No utilizaremos, en ningún otro supuesto, el contenido de sus repositorios privados para el desarrollo o la mejora del Servicio.

Además, puede suceder que estemos [obligados por ley](/es/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data) a revelar el contenido de los repositorios privados.

GitHub proporcionará un aviso acerca de nuestro acceso al contenido del repositorio privado, a menos que sea [para divulgación legal](/es/site-policy/privacy-policies/github-general-privacy-statement), para cumplir nuestras obligaciones legales o cuando así lo requiera la ley, para el escaneo automatizado o en respuesta a una amenaza a la seguridad u otro riesgo para la seguridad.

[F. Infracción de derechos de autor y política de DMCA](#f-copyright-infringement-and-dmca-policy)
----------

Si cree que el contenido de nuestro sitio web infringe sus derechos de autor, comuníquese con nosotros de acuerdo con nuestra [Directiva de la Ley de Derechos de Autor de Digital Millennium](/es/site-policy/content-removal-policies/dmca-takedown-policy). Si es propietario de derechos de autor y cree que el contenido de GitHub infringe sus derechos, póngase en contacto con nosotros a través de [nuestro práctico formulario de DMCA](https://github.com/contact/dmca) o por correo electrónico escribiendo a la dirección [copyright@github.com](mailto:copyright@github.com). Puede haber consecuencias legales por enviar un aviso de eliminación falso o frívolo. Antes de enviar una solicitud de eliminación, debe considerar los usos legales, como el uso legítimo y los usos con licencia.

Cancelaremos las Cuentas de los [infractores reincidentes](/es/site-policy/content-removal-policies/dmca-takedown-policy#f-repeated-infringement) de esta directiva.

[G. Aviso de Propiedad Intelectual](#g-intellectual-property-notice)
----------

**Versión abreviada:***somos propietarios del servicio y de todo nuestro contenido. Para que pueda usar nuestro contenido, le otorgamos ciertos derechos, pero solo puede usar nuestro contenido de la manera en que está permitida.*

### [1. Derechos de GitHub sobre el Contenido](#1-githubs-rights-to-content) ###

GitHub y nuestros licenciantes, proveedores, agentes y/o nuestros proveedores de contenido conservan la propiedad de todos los derechos de propiedad intelectual de cualquier tipo relacionados con el Sitio web y el Servicio. Nos reservamos todos los derechos que no se le otorgan expresamente en virtud de este Acuerdo o por ley. La apariencia del sitio web y el servicio tiene derechos de autor © GitHub, Inc. Todos los derechos reservados. No puede duplicar, copiar ni reutilizar ninguna parte de HTML/CSS, JavaScript o elementos o conceptos de diseño visual sin el permiso expreso por escrito de GitHub.

### [2. Marcas Comerciales y Logotipos de GitHub](#2-github-trademarks-and-logos) ###

Si desea utilizar las marcas comerciales de GitHub, debe seguir todas nuestras directrices de marcas comerciales, incluidas las de nuestra página de logotipos: <https://github.com/logos>.

### [3. Directivas de Concesión de Licencias a GitHub](#3-license-to-github-policies) ###

La licencia de este Acuerdo se concede en virtud de esta [licencia de Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obtener más información, consulte nuestro [repositorio de directivas del sitio](https://github.com/github/site-policy#license).

[H. Términos de la API](#h-api-terms)
----------

**Versión abreviada:**\_ usted acepta estos Términos de servicio, así como el presente apartado H, al utilizar cualquier API de GitHub (interfaz de programación de aplicaciones), incluido su uso mediante productos de terceros que accedan a GitHub.\_

El abuso o las solicitudes excesivamente frecuentes a GitHub a través de la API pueden resultar en la suspensión temporal o permanente del acceso de su Cuenta a la API. GitHub, a nuestro exclusivo criterio, determinará el abuso o el uso excesivo de la API. Haremos un intento razonable de advertirle por correo electrónico antes de la suspensión.

No puede compartir tokens API para exceder las limitaciones de velocidad de GitHub.

No puede usar la API para descargar datos o Contenido de GitHub con fines de envío de correo no deseado, incluidos los fines de vender la información personal de los usuarios de GitHub, como a reclutadores, cazatalentos y bolsas de trabajo.

Todo uso de la API de GitHub está sujeto a estos Términos de Servicio y a la [Declaración de Privacidad de GitHub](https://github.com/site/privacy).

GitHub puede ofrecer acceso basado en suscripción a nuestra API para aquellos Usuarios que requieran acceso de alto rendimiento o acceso que resulte en la reventa del Servicio de GitHub.

[I. Términos Adicionales para los Productos de GitHub](#i-github-additional-product-terms)
----------

**Versión abreviada:***debe cumplir determinados términos y condiciones específicos para las diversas características y productos de GitHub, y usted acepta los Términos y Condiciones Complementarios en el momento en que acepta este Acuerdo.*

Algunas funciones del Servicio pueden estar sujetas a términos adicionales específicos de esa función o producto, tal como se establece en los Términos adicionales del producto de GitHub. Al acceder o utilizar los Servicios, también acepta los [Términos Adicionales para los Productos de GitHub](/es/site-policy/github-terms/github-terms-for-additional-products-and-features).

[J. Funciones de inteligencia artificial, entrenamiento y datos del usuario](#j-ai-features-training-and-your-data)
----------

### [1. Ámbito de aplicación](#1-applicability) ###

El presente apartado resulta de aplicación a todas las Funciones de IA, salvo que una función específica incluya términos adicionales que las modifiquen expresamente. Las disposiciones sobre el entrenamiento y el uso de datos previstos en el apartado J.3 se aplican únicamente a las licencias individuales. Si la utilización del Servicio se rige por un Contrato de Cliente de GitHub o por un contrato de licencias por volumen, dichos contratos regulan el uso de sus datos en relación con las Funciones de IA, por lo que el apartado J.3 no resulta de aplicación.

### [2. Titularidad](#2-ownership) ###

GitHub no reclama la propiedad de sus Entradas ni Salidas.

La Salida puede contener material que se asemeje al código o al contenido utilizado en el entrenamiento del modelo o que esté sujeto a propiedad intelectual o a los términos de una licencia de código abierto. Usted será responsable de determinar si el uso de la Salida requiere una licencia de terceros, así como de cumplir con los términos de dicha licencia.

### [3. Desarrollo y mejora a partir de sus Entradas y Salidas](#3-development-and-improvement-using-your-input-and-output) ###

Utilizamos sus datos de Entrada para generar Salidas y prestar las Funciones de IA. Asimismo, usted concede a GitHub y a sus Filiales una licencia para recopilar y utilizar sus Entradas y Salidas con el fin de desarrollar, entrenar y mejorar modelos y tecnologías de inteligencia artificial y aprendizaje automático, incluidos aquellos que sustentan las Funciones de IA, salvo que (a) ejerza la opción de exclusión a través de la configuración de su cuenta, o (b) su uso del Servicio se rija por un Contrato de cliente de GitHub o por un contrato de licencia por volumen. Si opta por darse de baja, GitHub no recopilará ni utilizará sus Entradas y Salidas para los fines descritos en el presente párrafo, con efectos desde la fecha de entrada en vigor de dicha baja.

Salvo que usted opte por la exclusión, las Filiales de GitHub podrán utilizar sus Entradas y Salidas en virtud de la presente licencia, de conformidad con sus obligaciones contractuales y de privacidad aplicables. Sin perjuicio de lo anterior, la presente licencia no autoriza a GitHub ni a sus Filiales a compartir sus Entradas o Salidas con proveedores de modelos de inteligencia artificial de terceros para fines propios de entrenamiento independiente de dichos modelos.

La licencia establecida en el presente apartado J.3 se añade a, y no limita, los derechos concedidos a GitHub y a sus Filiales en los apartados D.4 y D.8. La presente licencia no se extiende a Su Contenido almacenado en repositorios que no se faciliten como Entrada a una Función de IA.

El derecho de exclusión previsto en el presente apartado se limita exclusivamente al uso de sus Entradas y Salidas conforme a lo dispuesto en el mismo, y no resulta aplicable a la licencia concedida en los apartados D.4 a D.8 ni a cualquier Contenido que no constituya Entrada o Salida, incluido el Contenido almacenado en repositorios públicos.

### [4. Aviso de declinación de responsabilidades](#4-disclaimers) ###

La Salida se facilita “tal cual” y queda sujeta a la declinación de responsabilidad establecidas en el apartado O. Sin perjuicio de lo dispuesto en dicho apartado O, la Salida puede ser inexacta, incompleta o no funcional. La Salida puede presentar similitudes con código de terceros, incluido código sujeto a licencias de código abierto. No garantizamos que la Salida esté exenta de errores, vulnerabilidades o reclamaciones de propiedad intelectual e industrial.

Usted será responsable de revisar, probar y validar cualquier Salida antes de usarla.

### [5. Responsabilidad e indemnización](#5-your-responsibility-and-indemnity) ###

Usted será responsable del uso que haga de la Salida, incluyendo la obligación de garantizar que dicho uso cumple con la legislación aplicable y no vulnera derechos de terceros.

Sus obligaciones de indemnización establecidas en el apartado Q se aplican al uso que haga de las Funciones de IA y de la Salida, incluidas las reclamaciones derivadas de la Salida que incorpore en sus productos o servicios.

[K. Vistas previas beta](#k-beta-previews)
----------

**Versión abreviada:***es posible que las Versiones Preliminares Beta no sean compatibles o que cambien en cualquier momento. Podría recibir información confidencial a través de esos programas, cuya confidencialidad deberá mantener mientras el programa sea privado. Nos encantaría recibir sus comentarios para mejorar nuestras Versiones Preliminares Beta.*

### [1 Sujeto a cambios](#1-subject-to-change) ###

Es posible que las vistas previas beta no sean compatibles y se puedan cambiar en cualquier momento sin previo aviso. Además, las Vistas Previas Beta no están sujetas a las mismas medidas de seguridad y auditoría a las que ha estado y está sujeto el Servicio. **Al usar una Versión Preliminar Beta, lo hace bajo su cuenta y riesgo.**

### [2. Confidencialidad](#2-confidentiality) ###

Como usuario de Beta Previews, puede obtener acceso a información especial que no está disponible para el resto del mundo. Debido a la naturaleza confidencial de esta información, es importante que nos aseguremos de que la mantenga en secreto.

**Obligaciones de Confidencialidad.** Usted acepta que cualquier información de Vista previa beta no pública que le proporcionemos, como información sobre una Vista previa beta privada, se considerará información confidencial de GitHub (colectivamente, "Información confidencial"), independientemente de si está marcada o identificada como tal. Usted acepta usar dicha Información Confidencial únicamente con el propósito expreso de probar y evaluar la Vista Previa Beta (el "Propósito"), y no para ningún otro propósito. Debe tener el mismo grado de cuidado que tendría con su propia información confidencial, pero no menos que las precauciones razonables para evitar cualquier uso, divulgación, publicación o difusión no autorizados de nuestra Información confidencial. Usted promete no divulgar, publicar ni divulgar ninguna Información confidencial a ningún tercero, a menos que no prohibamos o restrinjamos dicha divulgación (por ejemplo, puede ser parte de una discusión grupal organizada por GitHub sobre una función de Vista previa beta privada ).

**Excepciones** La Información Confidencial no incluye información que: (a) se ponga a disposición pública sin que se produzca un incumplimiento de este Acuerdo por algún acto o inacción de su parte (por ejemplo, cuando una Versión Preliminar Beta privada se convierte en una Versión Preliminar Beta pública); (b) usted la conociera antes de que se la reveláramos; (c) la haya desarrollado usted de forma independiente sin que se produzca un incumplimiento de ninguna obligación de confidencialidad hacia nosotros o un tercero; o (d) se divulgue con permiso de GitHub. No infringirá los términos de este Acuerdo si debe divulgar Información confidencial de conformidad con la ley, siempre que GitHub haya recibido un aviso por escrito con anticipación razonable para objetar, a menos que lo prohíba la ley.

### [3. Comentarios](#3-feedback) ###

Nos esforzamos constantemente por mejorar nuestros productos y servicios, y sus comentarios como usuario de una versión preliminar beta nos ayudarán a lograrlo. Si elige darnos ideas, conocimientos, algoritmos, contribuciones de código, sugerencias, solicitudes de mejora, recomendaciones o cualquier otro comentario sobre nuestros productos o servicios (colectivamente, "Comentarios"), reconoce y acepta que GitHub tendrá un Licencia libre de regalías, totalmente pagada, mundial, transferible, sublicenciable, irrevocable y perpetua para implementar, usar, modificar, explotar comercialmente y/o incorporar los Comentarios en nuestros productos, servicios y documentación.

[L. Pago](#l-payment)
----------

**Versión abreviada:***usted es responsable del pago de cualquier tarifa asociada a su uso de GitHub. Nosotros somos responsables de comunicarle esas tarifas de una manera clara y precisa, y de informarle con suficiente antelación si esos precios cambian.*

### [1. Precios](#1-pricing) ###

Nuestros precios y plazos de pago están disponibles en [github.com/pricing](https://github.com/pricing). Si acepta un precio de suscripción, ese seguirá siendo su precio durante el plazo de pago; sin embargo, los precios están sujetos a cambios al final del plazo de pago.

### [2. Cambios a Planes Superiores e Inferiores y Modificaciones](#2-upgrades-downgrades-and-changes) ###

* Le facturaremos de inmediato cuando actualice del plan gratuito a cualquier plan de pago.
* Si cambia de un plan de facturación mensual a un plan de facturación anual, GitHub le facturará por un año completo en la próxima fecha de facturación mensual.
* Si actualiza a un nivel superior de servicio, le facturaremos el plan actualizado de inmediato.
* Puede cambiar su nivel de servicio en cualquier momento [eligiendo una opción de plan](https://github.com/pricing) o entrando en su [Configuración de facturación](https://github.com/settings/billing). Si elige degradar su Cuenta, puede perder el acceso al Contenido, las funciones o la capacidad de su Cuenta. Consulte nuestro apartado sobre [Cancelación](#m-cancellation-and-termination) para obtener información sobre cómo obtener una copia de ese Contenido.

### [3. Calendario de Pagos; No se Realizan Reembolsos](#3-billing-schedule-no-refunds) ###

**Pago Basado en Plan** En los planes de pago mensuales o anuales, el Servicio se factura por adelantado mensual o anualmente, según el caso, y no es reembolsable. No habrá reembolsos ni créditos por meses parciales de servicio, reembolsos por reducción de categoría o reembolsos por meses sin usar con una Cuenta abierta; sin embargo, el servicio permanecerá activo durante el período de facturación pagado. Para tratar a todos por igual, no se harán excepciones.

**Pago Basado en Uso** Algunas características del Servicio se facturan en función del uso que haga de ellas. Se puede incluir una cantidad limitada de estas características del Servicio en su plan por un período limitado sin cargo adicional. Si decide comprar más características del Servicio de pago que las que se incluyen en el plan, esas características del Servicio se abonarán en función del uso real durante el mes anterior. El pago mensual de estas compras se cobrará periódicamente en forma vencida. Consulte los [Términos Adicionales para los Productos de GitHub](/es/site-policy/github-terms/github-terms-for-additional-products-and-features) para obtener más información al respecto.

**Facturación** En caso de Usuarios facturados, el Usuario acepta abonar las tarifas en su totalidad, por adelantado, sin deducciones ni compensaciones de ningún tipo y en dólares estadounidenses. El usuario debe pagar las tarifas dentro de los treinta (30) días posteriores a la fecha de la factura de GitHub. Los montos pagaderos en virtud de este Acuerdo no son reembolsables, excepto que se disponga lo contrario en este Acuerdo. Si el Usuario no paga las tarifas a tiempo, GitHub se reserva el derecho, además de tomar cualquier otra acción legal o de equidad, de (i) cobrar intereses sobre los montos vencidos al 1,0 % por mes o la tasa de interés más alta permitida por la ley, el que sea menor, y cobrar todos los gastos de recuperación, y (ii) rescindir el formulario de pedido correspondiente. El usuario es el único responsable de todos los impuestos, tarifas, aranceles y evaluaciones gubernamentales (excepto los impuestos basados en los ingresos netos de GitHub) que se imponen o vencen en relación con este Acuerdo.

### [4. Autorización](#4-authorization) ###

Al aceptar estos Términos, nos da permiso para cargar en su tarjeta de crédito registrada, cuenta de PayPal u otros métodos de pago aprobados las tarifas que autorice para GitHub.

### [5. Responsabilidad por el Pago](#5-responsibility-for-payment) ###

Usted es responsable de todos los cargos, incluidos los impuestos, asociados con su uso del Servicio. Al usar el Servicio, acepta pagar a GitHub cualquier cargo incurrido en relación con su uso del Servicio. Si quiere impugnar este asunto, contacte con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/). Usted es responsable de proporcionarnos un medio de pago válido para las Cuentas pagadas. Las cuentas gratuitas no están obligadas a proporcionar información de pago.

[M. Cancelación y Resolución](#m-cancellation-and-termination)
----------

**Versión abreviada:***puede cerrar su Cuenta en cualquier momento. Si lo hace, trataremos su información de manera responsable.*

### [1. Cancelación de la Cuenta](#1-account-cancellation) ###

Es su responsabilidad cancelar correctamente su Cuenta con GitHub. Puede [cancelar su Cuenta en cualquier momento](/es/billing/how-tos/manage-plan-and-licenses/downgrade-plan) yendo a la sección Configuración de la barra de navegación global de la parte superior de la pantalla. La pantalla Cuenta proporciona un enlace de cancelación simple y sin preguntas. No podemos cancelar Cuentas en respuesta a un correo electrónico o solicitud telefónica.

### [2. Tras la Cancelación](#2-upon-cancellation) ###

Retendremos y utilizaremos su información según sea necesario para cumplir con nuestras obligaciones legales, resolver disputas y hacer cumplir nuestros acuerdos, pero salvo requisitos legales, eliminaremos su perfil completo y el Contenido de sus repositorios dentro de los 90 días posteriores a la cancelación o terminación (aunque parte de la información puede permanecer en las copias de seguridad cifradas). Esta información no se puede recuperar una vez que se ha cancelado la Cuenta.

No eliminaremos el Contenido que haya aportado a los repositorios de otros Usuarios o que otros Usuarios hayan bifurcado.

Previa solicitud, haremos un esfuerzo razonable para proporcionar al propietario de la cuenta una copia del contenido de su cuenta legal y no infractor después de la cancelación, terminación o degradación de la cuenta. Debe realizar esta solicitud dentro de los 90 días posteriores a la cancelación, terminación o degradación.

### [3. Rescisión por Parte de GitHub](#3-github-may-terminate) ###

GitHub tiene el derecho de suspender o cancelar su acceso a la totalidad o parte del sitio web en cualquier momento, con o sin motivo, con o sin aviso, con efecto inmediato. GitHub se reserva el derecho de rechazar el servicio a cualquier persona por cualquier motivo en cualquier momento.

### [4. Vigencia](#4-survival) ###

Todas las disposiciones de este Acuerdo que, por su naturaleza, deben seguir vigentes tras la rescisión *estarán* vigentes después de la rescisión, incluidas, entre otras: disposiciones sobre propiedad, renuncias de garantía, indemnizaciones y limitaciones de responsabilidad.

[N. Comunicaciones con GitHub](#n-communications-with-github)
----------

**Versión abreviada:***utilizamos el correo electrónico y otros medios electrónicos para mantenernos en contacto con nuestros usuarios.*

### [1. Comunicación Electrónica Requerida](#1-electronic-communication-required) ###

A efectos contractuales, usted (1) acepta recibir nuestras comunicaciones en forma electrónica a través de la dirección de correo electrónico que ha enviado o a través del Servicio; y (2) acepta que todos los Términos de servicio, acuerdos, avisos, divulgaciones y otras comunicaciones que le proporcionamos electrónicamente satisfacen cualquier requisito legal que esas comunicaciones cumplirían si estuvieran en papel. Esta sección no afecta sus derechos irrenunciables.

### [2. Las Notificaciones Legales a GitHub Deben Constar por Escrito](#2-legal-notice-to-github-must-be-in-writing) ###

Las comunicaciones realizadas a través del correo electrónico o del sistema de mensajería de Soporte de GitHub no constituirán un aviso legal para GitHub o cualquiera de sus funcionarios, empleados, agentes o representantes en cualquier situación en la que se requiera un aviso a GitHub por contrato o cualquier ley o regulación. Las notificaciones legales a GitHub deben constar por escrito y [entregarse al representante legal de GitHub](/es/site-policy/other-site-policies/guidelines-for-legal-requests-of-user-data#submitting-requests).

### [3. Sin Soporte Telefónico](#3-no-phone-support) ###

GitHub solo ofrece soporte por correo electrónico, comunicaciones en el servicio y mensajes electrónicos. No ofrecemos soporte telefónico.

[O. Renuncia de Garantías](#o-disclaimer-of-warranties)
----------

**Versión abreviada:***ofrecemos nuestro servicio tal cual, y no realizamos promesas ni garantías sobre él. Lea este apartado detenidamente para saber qué debe esperar.*

GitHub proporciona el Sitio web y el Servicio "tal cual" y "según disponibilidad", sin garantía de ningún tipo. Sin limitar esto, renunciamos expresamente a todas las garantías, ya sean expresas, implícitas o legales, con respecto al sitio web y el Servicio, incluidas, entre otras, cualquier garantía de comerciabilidad, idoneidad para un propósito particular, título, seguridad, precisión y no infracción.

GitHub no garantiza que el Servicio cumpla con sus requisitos; que el Servicio será ininterrumpido, oportuno, seguro o libre de errores; que la información proporcionada a través del Servicio es precisa, confiable o correcta; que cualquier defecto o error será corregido; que el Servicio estará disponible en cualquier momento o lugar en particular; o que el Servicio está libre de virus u otros componentes dañinos. Usted asume toda la responsabilidad y el riesgo de pérdida resultante de su descarga y/o uso de archivos, información, contenido u otro material obtenido del Servicio.

[P. Limitación de responsabilidad](#p-limitation-of-liability)
----------

**Versión abreviada:***no somos responsables de los daños o pérdidas que se deriven de su uso o incapacidad para usar el Servicio o que se deriven de otro modo de lo estipulado en este Acuerdo. Lea este apartado atentamente; en él se limitan nuestras obligaciones con usted.*

Usted comprende y acepta que no seremos responsables ante usted o cualquier tercero por cualquier pérdida de ganancias, uso, fondo de comercio o datos, o por cualquier daño incidental, indirecto, especial, consecuente o ejemplar, cualquiera que sea su origen, que resulte de

* El uso, divulgación o visualización de su Contenido generado por el usuario;
* Su uso o incapacidad para usar el Servicio;
* Cualquier modificación, cambio de precio, suspensión o interrupción del Servicio;
* El Servicio en general o el software o los sistemas que hacen que el Servicio esté disponible;
* Acceso no autorizado o alteraciones de sus transmisiones o datos;
* Declaraciones o conducta de cualquier tercero en el Servicio;
* Cualquier otra interacción de usuario que ingrese o reciba a través de su uso del Servicio; o
* Cualquier otro asunto relacionado con el Servicio.

Nuestra responsabilidad es limitada ya sea que hayamos sido informados o no de la posibilidad de dichos daños, e incluso si se determina que un remedio establecido en este Acuerdo no ha cumplido con su propósito esencial. No tendremos ninguna responsabilidad por cualquier falla o retraso debido a asuntos fuera de nuestro control razonable.

[Q. Liberación e Indemnización](#q-release-and-indemnification)
----------

**Versión abreviada:***usted es responsable del uso que haga del servicio. Si hace daño a otra persona o tiene un conflicto con alguien, nosotros no nos involucraremos.*

Si tiene una disputa con uno o más Usuarios, acepta liberar a GitHub de todos y cada uno de los reclamos, demandas y daños (reales y consecuentes) de todo tipo y naturaleza, conocidos y desconocidos, que surjan o estén relacionados de alguna manera con dicho disputas

Usted acepta indemnizarnos, defendernos y eximirnos de toda responsabilidad frente a cualquier reclamo, responsabilidad y gasto, incluidos los honorarios de abogados, que surjan de su uso del sitio web y el Servicio, incluido, entre otros, su violación. de este Acuerdo, siempre que GitHub (1) le proporcione de inmediato un aviso por escrito sobre el reclamo, la demanda, la demanda o el procedimiento; (2) le otorga el control exclusivo de la defensa y resolución de la reclamación, demanda, demanda o procedimiento (siempre que no pueda resolver ninguna reclamación, demanda, demanda o procedimiento a menos que la resolución libere incondicionalmente a GitHub de toda responsabilidad); y (3) le proporciona toda la asistencia razonable, a su cargo.

[R. Modificaciones de estos Términos](#r-changes-to-these-terms)
----------

**Versión abreviada:***queremos que nuestros usuarios estén informados de los cambios importantes que se realicen en nuestros Términos, pero algunos cambios no son tan importantes, por lo que no queremos molestarle cada vez que corrijamos un error tipográfico. Por lo tanto, si bien podemos modificar este Acuerdo en cualquier momento, notificaremos a los usuarios sobre cualquier cambio importante y les daremos tiempo para que se ajusten a ellos.*

Nos reservamos el derecho, a nuestro exclusivo criterio, de modificar estos Términos de servicio en cualquier momento y actualizaremos estos Términos de servicio en caso de que se produzcan dichas modificaciones. Notificaremos a nuestros Usuarios de los cambios materiales a este Acuerdo, como aumentos de precios, al menos 30 días antes de que el cambio entre en vigencia mediante la publicación de un aviso en nuestro sitio web o el envío de un correo electrónico a la dirección de correo electrónico principal especificada en su cuenta de GitHub. El uso continuado del Servicio por parte del Cliente después de esos 30 días constituye la aceptación de dichas revisiones de este Acuerdo. Para cualquier otra modificación, su uso continuado del sitio web constituye la aceptación de nuestras revisiones de estos Términos de servicio. Puede ver todas las modificaciones de estos Términos en nuestro repositorio [Directiva del Sitio](https://github.com/github/site-policy).

Nos reservamos el derecho en cualquier momento y de vez en cuando de modificar o descontinuar, temporal o permanentemente, el sitio web (o cualquier parte del mismo) con o sin previo aviso.

[S. Disposiciones adicionales](#s-miscellaneous)
----------

### [1. Legislación Aplicable](#1-governing-law) ###

Excepto en la medida en que la ley aplicable disponga lo contrario, este Acuerdo entre usted y GitHub y cualquier acceso o uso del Sitio web o el Servicio se rigen por las leyes federales de los Estados Unidos de América y las leyes del Estado de California, sin importar a las disposiciones sobre conflicto de leyes. Usted y GitHub aceptan someterse a la jurisdicción y competencia exclusivas de los tribunales ubicados en la ciudad y el condado de San Francisco, California. No obstante, cualquier acción de medidas cautelares relativa a una infracción del apartado D.9 podrá interponerse ante cualquier jurisdicción.

### [2. No Transferibilidad](#2-non-assignability) ###

GitHub puede ceder o delegar estos Términos del Servicio y/o la [Declaración de Privacidad de GitHub](https://github.com/site/privacy), en su totalidad o en parte, a cualquier persona o entidad en cualquier momento con o sin su consentimiento, incluida la concesión de licencia que se indica en el Apartado D.4. No puede asignar ni delegar ningún derecho u obligación en virtud de los Términos de servicio o la Declaración de privacidad sin nuestro consentimiento previo por escrito, y cualquier asignación y delegación no autorizada por su parte es nula.

### [3. Títulos de Apartados y Resúmenes](#3-section-headings-and-summaries) ###

A lo largo de este Acuerdo, cada sección incluye títulos y breves resúmenes de los siguientes términos y condiciones. Los títulos de estas secciones y breves resúmenes no son legalmente vinculantes.

### [4. Divisibilidad, No Renuncia y Supervivencia](#4-severability-no-waiver-and-survival) ###

Si alguna parte de este Acuerdo se considera inválida o inaplicable, esa parte del Acuerdo se interpretará para reflejar la intención original de las partes. Las partes restantes permanecerán en plena vigencia y efecto. Cualquier falla por parte de GitHub para hacer cumplir cualquier disposición de este Acuerdo no se considerará una renuncia a nuestro derecho a hacer cumplir dicha disposición. Nuestros derechos bajo este Acuerdo sobrevivirán a cualquier terminación de este Acuerdo.

### [5. Enmiendas; Acuerdo Completo](#5-amendments-complete-agreement) ###

El presente Contrato únicamente podrá modificarse mediante una enmienda por escrito firmada por un representante autorizado de GitHub o mediante la publicación por parte de GitHub de una versión revisada conforme a lo dispuesto en el [apartado R. Modificaciones de los términos](#r-changes-to-these-terms). Estos Términos de servicio, junto con la Declaración de privacidad de GitHub, representan la declaración completa y exclusiva del acuerdo entre usted y nosotros. Este Acuerdo reemplaza cualquier propuesta o acuerdo anterior oral o escrito, y cualquier otra comunicación entre usted y GitHub relacionada con el tema de estos términos, incluidos los acuerdos de confidencialidad o no divulgación.

### [6. Preguntas](#6-questions) ###

¿Preguntas sobre los Términos de servicio? Contacte con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/).
