Condiciones de servicio corporativas de GitHub - Documentación de GitHub(function(){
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
4. Condiciones de servicio corporativas de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Condiciones de servicio corporativas de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-corporate-terms-of-service)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-corporate-terms-of-service.md)

En este artículo
----------

* [Condiciones de servicio corporativas de GitHub](#github-corporate-terms-of-service)

* [A. Definiciones](#a-definitions)

* [B. Términos de la cuenta](#b-account-terms)

* [C. De acuerdo con las leyes; uso aceptable; Privacidad](#c-compliance-with-laws-acceptable-use-privacy)

* [D. Responsabilidad de contenido; Propiedad; Derechos de licencia](#d-content-responsibility-ownership-license-rights)

* [E. Repositorios privados](#e-private-repositories)

* [F. Aviso de Propiedad Intelectual](#f-intellectual-property-notice)

* [G. Términos Adicionales para los Productos de GitHub](#g-github-additional-product-terms)

* [H. Licencias de Suscripción](#h-subscription-licenses)

* [I. Entidades Afiliadas](#i-affiliates)

* [J. Pago](#j-payment)

* [K. Vigencia; Rescisión; Suspensión](#k-term-termination-suspension)

* [L. Comunicaciones con GitHub](#l-communications-with-github)

* [M. Garantía limitada; Descargo de responsabilidad](#m-limited-warranty-disclaimer)

* [N. Limitación de Responsabilidad](#n-limitations-of-liability)

* [O. Defensa frente a Reclamaciones; Exoneración](#o-defense-of-claims-release)

* [P. Confidencialidad](#p-confidentiality)

* [Q. Servicios Profesionales](#q-professional-services)

* [R. Cambios en el Servicio o los Términos](#r-changes-to-the-service-or-terms)

* [S. Soporte Técnico.](#s-support)

* [T. Disposiciones adicionales](#t-miscellaneous)

Nota:

Los términos de servicio corporativos de GitHub han quedado en desuso a partir del 30 de noviembre de 2021 y ya no se usan para nuevos clientes. Los términos siguientes *solo* se aplican a los clientes de GitHub con acuerdos ejecutados que hacen referencia explícita a los Términos de servicio corporativos. Todos los demás clientes empresariales o de instituciones se dirigen a los términos del Acuerdo de cliente de GitHub disponibles en [github.com/customer-terms](https://github.com/customer-terms).

[Condiciones de servicio corporativas de GitHub](#github-corporate-terms-of-service)
----------

Fecha de Entrada en Vigor de la Versión: 16 de noviembre de 2020

Este Acuerdo se aplica a los siguientes productos y servicios de GitHub, conforme a lo definido más adelante (colectivamente, los **«Productos»**):

* el Servicio;
* Cualquier Vista Previa Beta;
* Cualquier Soporte relacionado; y
* Cualquier servicio profesional relacionado.

[A. Definiciones](#a-definitions)
----------

**«Entidad Afiliada»** se refiere a cualquier entidad que, directa o indirectamente, controle, sea controlada por o esté bajo el control común de una parte; en este contexto, «control» o «controlar» se refiere a poseer más del cincuenta por ciento (50 %) de la titularidad o del derecho de dirigir la administración de la entidad.

**«Acuerdo»** se refiere, colectivamente, a todos los términos, condiciones y avisos contenidos en este documento o a los que se hace referencia en el presente, así como a todas las demás normas, directivas y procedimientos operativos que GitHub publique en el Servicio en cada momento. Las directivas del sitio de GitHub están disponibles en [https://docs.github.com/categories/site-policy](/es/site-policy).

**«Todos los Usuarios»** se refiere, colectivamente, a los Usuarios del Cliente y a los Usuarios Externos que utilizan el Servicio.

**«Continente Americano»** se refiere a los Estados Unidos, Canadá, México o cualquier otro país de Centroamérica, Sudamérica o el Caribe.

**«Versiones Preliminares Beta»** se refiere al software, los servicios o las características identificadas como alfa, beta, versión preliminar, de acceso anticipado o de evaluación, o mediante palabras o expresiones con significados similares.

**«Información confidencial»** se refiere a toda información no pública revelada por cualquiera de las Partes a las demás, ya sea por escrito, oralmente o por otros medios, que se designe como confidencial o que la Parte receptora sepa, o debería saber razonablemente, en virtud de las circunstancias en que se produzca la revelación y de la naturaleza de la información, que la Parte reveladora la considera confidencial. Para evitar dudas, ningún Contenido publicado en el Servicio se considerará Información confidencial, excepto el Contenido del cliente almacenado únicamente en los Repositorios privados del Cliente. La información confidencial no incluye ninguna información que (i) haya sido o se haga pública sin culpa de la parte receptora; (ii) fue legítimamente conocida o llega a ser legítimamente conocida por la Parte receptora sin restricción confidencial o de propiedad de una fuente distinta de la parte reveladora que tiene derecho a divulgarla; (iii) esté aprobado por la Parte divulgadora para su divulgación sin restricciones en un documento escrito que esté firmado por un funcionario debidamente autorizado de dicha Parte divulgadora; (iv) la Parte receptora desarrolla independientemente sin acceso o uso de la Información Confidencial de la otra Parte; o (v) está o ha sido almacenado o publicado en el Servicio y fuera de los Repositorios privados del Cliente.

**«Contenido»** se refiere, sin que sirva de limitación, al código, el texto, los datos, los artículos, las imágenes, los paquetes, las fotografías, los gráficos, el software, las aplicaciones, los diseños, las funciones y demás materiales que figuren, se muestren o estén disponibles a través del Servicio.

**«Cuenta Corporativa»** se refiere a una cuenta creada por un Usuario en nombre de una entidad.

**«Cliente»** se refiere a la empresa u organización que ha celebrado este Acuerdo con GitHub al hacer clic en el botón «ACEPTO» o similar o al obtener acceso a los Productos.

**«Contenido del Cliente»** se refiere al Contenido que el Cliente cree o posea o de cuyos derechos sea titular.

**«Documentación»** se refiere a cualquier manual, documentación y otros materiales de apoyo relacionados con los Productos que GitHub proporciona al Cliente o pone a su disposición.

**«Fecha de Entrada en Vigor»** se refiere a la fecha en que el Cliente (i) haga clic en «Acepto» para aceptar los términos y condiciones de este Acuerdo o (ii) realice por primera vez un pedido de los Productos, lo que suceda primero.

**«Usuario Externo»** se refiere a una persona física, excluidos los Usuarios del Cliente, que visita o usa el Servicio.

**«Comentarios»** se refiere a las ideas, los conocimientos, los algoritmos, las contribuciones de código, las sugerencias, las solicitudes de mejora, las recomendaciones o cualesquiera otros comentarios sobre los productos o servicios de GitHub.

**«Tarifas»** se refiere a las tarifas que el Cliente está obligado a abonar a GitHub para (i) usar los Productos durante el Periodo de Vigencia aplicable o (ii) recibir los Servicios Profesionales, tal y como tales Tarifas queden reflejadas en un Formulario de Pedido o una declaración de trabajo (SOW).

**«Bifurcación/Bifurcar»** se refiere a copiar el Contenido de un repositorio en otro repositorio.

**«GitHub»** se refiere a GitHub, Inc., sus Entidades Afiliadas y sus Representantes.

**«Contenido de GitHub»** se refiere al Contenido que GitHub cree o posea o de cuyos derechos sea titular.

**«Cuenta Automática»** se refiere a una cuenta registrada por una persona física que acepta los términos del servicio aplicables en nombre de la Cuenta Automática, proporciona una dirección de correo electrónico válida y es responsable de sus acciones. Una cuenta de máquina se utiliza exclusivamente para realizar tareas automatizadas. Múltiples Usuarios pueden dirigir las acciones de una Cuenta de Máquina, pero el propietario de la cuenta es el responsable final de las acciones de la máquina.

**«Formulario de Pedido»** se refiere a la documentación escrita o electrónica (que incluya un presupuesto) que las Partes utilicen para solicitar los Productos.

**«Organización»** se refiere a un espacio de trabajo compartido que puede estar asociado con una sola entidad o con uno o más Usuarios y en el que varios Usuarios pueden colaborar en varios proyectos al mismo tiempo. Un Usuario puede ser miembro de más de una Organización.

**«Repositorio Privado»** se refiere a un repositorio que permite a un Usuario controlar el acceso al Contenido.

**«Servicios Profesionales»** se refiere a los servicios de formación, consultoría o implementación que GitHub presta al Cliente de conformidad con una declaración de trabajo (SOW) celebrada entre ambos. Los Servicios Profesionales no incluyen Soporte.

**«Repositorio Público»** se refiere a un repositorio cuyo Contenido está visible para Todos los Usuarios.

**«Representantes»** se refiere a los empleados, ejecutivos, agentes, contratistas independientes, consultores y asesores financieros y jurídicos de una Parte.

**«Extracción» o «Extraer»** se refiere a obtener datos del Servicio mediante un proceso automatizado, como un bot o un agente de búsqueda, y no incluye la recopilación de información a través de la API de GitHub.

**«Servicio»** se refiere al servicio hospedado de GitHub y a toda la Documentación aplicable.

**«SOW»** son las siglas de Statement of Work y se refiere a una declaración de trabajo en la que se detallen los Servicios Profesionales que GitHub prestará, las Tarifas correspondientes y las obligaciones pertinentes de cada Parte.

**«Licencia de Suscripción»** se refiere a la licencia asignada a cada Usuario para, en nombre del Cliente, instalar, administrar y usar el Servicio y obtener acceso a él. El Cliente solo puede asignar una Licencia de Suscripción por Usuario en sus Organizaciones. Para mayor claridad, una vez que el Cliente asigna una Licencia de Suscripción a un Usuario, el Cliente tiene prohibido bifurcar la Licencia de Suscripción para que un Usuario pueda usar una Licencia de Suscripción en una Organización mientras que otro Usuario usa la misma Licencia de Suscripción en otra Organización.

**«Soporte»** se refiere al soporte técnico por el Servicio que GitHub preste.

**«Usuario»** se refiere a una persona física o a una Cuenta Automática que (a) obtenga acceso al Servicio o lo use, (b) obtenga acceso a cualquier parte de la cuenta del Cliente o la use, o (c) dirija el uso de la cuenta del Cliente en la ejecución de funciones, en cada caso en nombre del Cliente. El número de Usuarios no debe exceder el número de Licencias de Suscripción que el Cliente haya adquirido.

**«Contenido Generado por el Usuario»** se refiere al Contenido creado por o propiedad de un tercero o Usuario Externo.

[B. Términos de la cuenta](#b-account-terms)
----------

### [1. Controles de la Cuenta.](#1-account-controls) ###

* *Usuarios*. El Cliente reconoce que los Usuarios retienen el control administrativo final sobre sus cuentas individuales y el Contenido dentro de ellas. [Los Términos de servicio de GitHub estándar](/es/site-policy/github-terms/github-terms-of-service) rigen el uso del Servicio por parte de los Usuarios, excepto en relación con las actividades de los Usuarios en virtud de este apartado B.

* *Organizaciones.* El Cliente retiene el control administrativo final sobre cualquier Organización creada en nombre del Cliente y el Contenido generado por el usuario publicado en los repositorios dentro de sus Organizaciones, sujeto a esta Sección B. Esta Sección B regirá el uso de las Organizaciones del Cliente.

### [2. Requisitos de la Cuenta](#2-account-requirements) ###

Para crear una cuenta, el Cliente debe cumplir con lo siguiente:

* El cliente no debe crear una cuenta para uso de cualquier persona menor de 13 años. Si GitHub se entera de algún Usuario menor de 13 años, cancelará la cuenta de ese Usuario de inmediato. Si el Cliente o sus Usuarios se encuentran en un país fuera de los Estados Unidos, la edad mínima de ese país puede ser mayor; en tal caso, el Cliente es responsable de cumplir con las leyes de ese país.

* El inicio de sesión de un usuario no puede ser compartido por varias personas.

* El Cliente no debe usar los Productos (a) de ningún modo que infrinja las leyes de control de las exportaciones o de sanciones de los Estados Unidos o de cualquier otra jurisdicción aplicable; (b) si se encuentra o reside habitualmente en un país o territorio sujeto a sanciones integrales administradas por la Oficina de Control de Activos Extranjeros (OFAC) de EE. UU.; ni (c) si se encuentra en o trabaja en nombre de un [Nacional Especialmente Designado (SDN)](https://www.treasury.gov/resource-center/sanctions/SDN-List/Pages/default.aspx) o de una persona física o jurídica sujeta a bloqueos similares o prohibiciones de partes denegadas. Para obtener más información, consulte nuestra [Directiva sobre Controles de Exportación](/es/site-policy/other-site-policies/github-and-trade-controls).

### [3. Seguridad de la Cuenta](#3-account-security) ###

El cliente es responsable de: (i) todo el Contenido publicado y de la actividad que tenga lugar en su Cuenta corporativa; (ii) mantener la seguridad de las credenciales de inicio de sesión de su cuenta; y (iii) [notificar de inmediato a GitHub](https://github.com/contact) en caso de tener conocimiento de cualquier uso o acceso no autorizados al Servicio a través de su cuenta. GitHub no será responsable de ninguna pérdida o daño por el incumplimiento por parte del Cliente de esta Sección B.

### [4. Términos de Terceros](#4-third-party-terms) ###

En algunas situaciones, los términos de terceros pueden aplicarse al uso de GitHub por parte del Cliente. Por ejemplo, el Cliente puede ser miembro de una Organización con sus propios términos o acuerdos de licencia; El Cliente puede descargar una aplicación que se integra con el Servicio; o el Cliente puede usar el Servicio para autenticarse en otro servicio. Si bien este Acuerdo es el acuerdo completo de GitHub con el Cliente, los términos de otras partes rigen sus relaciones con el Cliente.

### [5. Términos de la Administración Federal de EE. UU.](#5-us-federal-government-terms) ###

Si el Cliente es una entidad de la administración pública de EE. UU. u obtiene acceso al Servicio o lo usa en calidad de miembro de dicha administración, será de aplicación la [Enmienda del Gobierno de EE. UU. a los Términos de Servicio de GitHub](/es/site-policy/site-policy-deprecated/amendment-to-github-terms-of-service-applicable-to-us-federal-government-users) y el Cliente acepta sus estipulaciones.

### [6. Acuerdo de Nivel de Servicio de Enterprise Cloud](#6-enterprise-cloud-service-level-agreement) ###

El compromiso de tiempo de actividad trimestral de GitHub para GitHub Enterprise Cloud figura en el [Acuerdo de Nivel de Servicio Empresarial](/es/site-policy/site-policy-deprecated/github-enterprise-service-level-agreement). Si el Cliente se registró en GitHub Enterprise Cloud, entonces el Cliente tendrá derecho a un crédito de servicio si GitHub no cumple con su nivel de servicio.

[C. De acuerdo con las leyes; uso aceptable; Privacidad](#c-compliance-with-laws-acceptable-use-privacy)
----------

### [1. Cumplimiento de la Legislación y la Normativa](#1-compliance-with-laws-and-regulations) ###

El uso de los Productos por parte del Cliente no debe infringir ninguna ley aplicable, incluidas las leyes de derechos de autor o marcas registradas, las leyes de control de exportaciones o los reglamentos de su jurisdicción.

### [2. Uso Aceptable](#2-acceptable-use) ###

El uso del Servicio por parte del Cliente debe cumplir las [Directivas de Uso Aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies) y las [Pautas de la Comunidad de GitHub](/es/site-policy/github-terms/github-community-guidelines). El Cliente no debe usar el Servicio en ninguna jurisdicción para Contenido o actividad ilegal, obscena, ofensiva o fraudulenta, como defender o causar daño, interferir o violar la integridad o seguridad de una red o sistema, evadir filtros, enviar correo no solicitado, abusivo, o mensajes engañosos, virus o códigos dañinos, o que violen los derechos de terceros.

### [3. Privacidad](#3-privacy) ###

La [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement) y el [Acuerdo de Protección de Datos de GitHub](https://github.com/customer-terms) contienen información detallada sobre las prácticas de GitHub en materia de privacidad y uso de datos, así como sobre las obligaciones de tratamiento y seguridad de GitHub con respecto a los Datos Personales de los Clientes. Cualquier persona, entidad o servicio que recopile datos del Servicio debe cumplir la Declaración de Privacidad de GitHub, en concreto en lo que respecta a la recopilación de datos personales (según lo definido en la Declaración de Privacidad de GitHub). Si el Cliente recopila cualquier información personal de GitHub, el Cliente la utilizará exclusivamente con los fines para los cuales el Usuario Externo haya autorizado. El Cliente protegerá razonablemente dicha Información personal, y el Cliente responderá con prontitud a las quejas, solicitudes de eliminación y solicitudes de "no contactar" de GitHub o Usuarios externos.

[D. Responsabilidad de contenido; Propiedad; Derechos de licencia](#d-content-responsibility-ownership-license-rights)
----------

### [1. Responsabilidad respecto al Contenido Generado por el Usuario](#1-responsibility-for-user-generated-content) ###

El Cliente puede crear o cargar Contenido generado por el usuario mientras utiliza el Servicio. El Cliente es el único responsable de cualquier Contenido generado por el usuario que publique, cargue, vincule o ponga a disposición de otro modo a través del Servicio, independientemente de la forma de ese Contenido generado por el usuario. GitHub no es responsable de ninguna exhibición pública o mal uso del Contenido generado por el usuario.

### [2. Propiedad del Contenido, Derecho de Publicación y Concesión de Licencias](#2-ownership-of-content-right-to-post-and-license-grants) ###

El Cliente conserva la propiedad del Contenido del Cliente que el Cliente crea o posee. El Cliente confirma que: (a) es responsable del Contenido del Cliente, (b) solo enviará Contenido del Cliente que el Cliente tenga derecho a publicar (incluidos el Contenido de terceros o el Contenido Generado por el Usuario), y (c) el Cliente cumplirá íntegramente las licencias de terceros relacionadas con el Contenido del Cliente que el Cliente publique.
El Cliente otorga los derechos establecidos en las Secciones D.3 a D.6, sin cargo y para los fines identificados en esas secciones hasta el momento en que el Cliente elimine el Contenido del cliente de los servidores de GitHub, excepto el Contenido que el Cliente haya publicado y que los Usuarios externos han bifurcado, en cuyo caso la licencia es perpetua hasta el momento en que todas las bifurcaciones del contenido del cliente se hayan eliminado de los servidores de GitHub. Si el Cliente carga Contenido del Cliente que ya viene con una licencia que otorga a GitHub los permisos que necesita para ejecutar el Servicio, no se requiere ninguna licencia adicional.

### [3. Concesión de Licencia a Nosotros](#3-license-grant-to-us) ###

El Cliente le otorga a GitHub el derecho de almacenar, archivar, analizar y mostrar el Contenido del Cliente, y hacer copias incidentales, solo según sea necesario para proporcionar el Servicio, incluida la mejora del Servicio con el tiempo. Esta licencia incluye el derecho de copiar el Contenido del Cliente a la base de datos de GitHub y hacer copias de seguridad; mostrar el Contenido del Cliente al Cliente y a aquellos a quienes el Cliente elija mostrárselo; analizar el Contenido del cliente en un índice de búsqueda o analizarlo de otro modo en los servidores de GitHub; compartir Contenido del Cliente con Usuarios Externos con quienes el Cliente elija compartirlo; y realizar Contenido del cliente, en caso de que sea algo como música o video. Estos derechos se aplican tanto a los Repositorios públicos como a los Privados. Esta licencia no otorga a GitHub el derecho de vender Contenido del Cliente. Tampoco le otorga a GitHub el derecho de distribuir o usar el Contenido del cliente fuera de nuestra prestación del Servicio, excepto que, como parte del derecho de archivar el Contenido del cliente, GitHub puede permitir que nuestros socios almacenen y archiven el Contenido del cliente en repositorios públicos en conexión con GitHub Arctic Code Vault y GitHub Archive Program. El Cliente otorga a GitHub los derechos que necesita para usar el Contenido del cliente sin atribución y para realizar adaptaciones razonables del Contenido del cliente según sea necesario para proporcionar el Servicio.

### [4. Concesión de Licencia a Usuarios Externos](#4-license-grant-to-external-users) ###

Cualquier Contenido que el Cliente publique públicamente, incluidos problemas, comentarios y contribuciones a los repositorios de Usuarios Externos, puede ser visto por otros. Al configurar sus repositorios para que se vean públicamente, el Cliente acepta permitir que los Usuarios externos vean y forquen los repositorios del Cliente.
Si el Cliente configura sus páginas y repositorios para que se vean públicamente, el Cliente otorga a los Usuarios externos una licencia mundial no exclusiva para usar, mostrar y ejecutar el Contenido del cliente a través del Servicio y para reproducir el Contenido del cliente únicamente en el Servicio según lo permitido a través de la funcionalidad proporcionada por GitHub. (por ejemplo, a través de Forking). El Cliente puede conceder otros derechos sobre el Contenido del Cliente si el Cliente adopta una licencia. Si el Cliente está cargando Contenido del cliente que no creó ni posee, el Cliente es responsable de garantizar que el Contenido del cliente que cargue tenga licencia según los términos que otorgan estos permisos a Usuarios externos.

### [5. Contribuciones en virtud de una Licencia de Repositorio](#5-contributions-under-repository-license) ###

Cada vez que el Cliente agrega Contenido a un repositorio que contiene un aviso de licencia, otorga la licencia de ese Contenido bajo los mismos términos y acepta que tiene el derecho de licenciar ese Contenido bajo esos términos. Si el Cliente tiene un acuerdo por separado para licenciar ese Contenido bajo diferentes términos, como un acuerdo de licencia de colaborador, ese acuerdo prevalecerá.

### [6. Derechos Morales](#6-moral-rights) ###

El Cliente conserva todos los derechos morales sobre el Contenido del Cliente que cargue, publique o envíe a cualquier parte del Servicio, incluidos los derechos de integridad y atribución. Sin embargo, el Cliente renuncia a estos derechos y acepta no ejercerlos contra GitHub, únicamente para permitir que GitHub ejerza razonablemente los derechos otorgados en la Sección D, pero no de otra manera.

[E. Repositorios privados](#e-private-repositories)
----------

### [1. Control](#1-control) ###

El Cliente es responsable de gestionar el acceso a sus Repositorios Privados, incluidas las invitaciones, el control administrativo de Organizaciones y equipos, y del acceso.

### [2. Confidencialidad](#2-confidentiality) ###

GitHub considera el Contenido del Cliente en los Repositorios Privados del Cliente como Información Confidencial del Cliente. GitHub protegerá y mantendrá estrictamente confidencial el Contenido del Cliente de los Repositorios Privados de acuerdo con la Sección P.

### [3. Acceso](#3-access) ###

El personal de GitHub solo puede obtener acceso a los Repositorios Privados del Cliente en las situaciones descritas en la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement#private-repositories-github-access).

El Cliente puede optar por habilitar el acceso adicional a sus Repositorios Privados. Por ejemplo, el Cliente puede habilitar varios servicios o funciones de GitHub que requieren derechos adicionales sobre el Contenido del Cliente en Repositorios Privados. Estos derechos pueden variar según el servicio o la función, pero GitHub seguirá tratando el Contenido del Cliente en los Repositorios privados del Cliente como Información confidencial del Cliente. Si esos servicios o funciones requieren derechos además de los que necesita para proporcionar el Servicio, GitHub proporcionará una explicación de esos derechos.

Además, puede suceder que estemos [obligados por ley](/es/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data) a revelar el contenido de los repositorios privados.

GitHub proporcionará un aviso acerca de nuestro acceso al contenido del repositorio privado, a menos que sea [para divulgación legal](/es/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data), para cumplir nuestras obligaciones legales o cuando así lo requiera la ley, para el escaneo automatizado o en respuesta a una amenaza a la seguridad u otro riesgo para la seguridad.

[F. Aviso de Propiedad Intelectual](#f-intellectual-property-notice)
----------

### [1. Derechos de GitHub sobre el Contenido](#1-githubs-rights-to-content) ###

La apariencia del Servicio tiene derechos de autor © GitHub, Inc. Todos los derechos reservados. El Cliente no puede duplicar, copiar ni reutilizar ninguna parte de HTML/CSS, JavaScript o elementos o conceptos de diseño visual sin el permiso expreso por escrito de GitHub.

### [2. Marcas Comerciales y Logotipos de GitHub](#2-github-trademarks-and-logos) ###

Si el Cliente desea utilizar las marcas comerciales de GitHub, debe seguir todas las pautas sobre marcas comerciales de GitHub, incluidas las que figuran en la [página de logotipos](https://github.com/logos) de GitHub.

### [3. Directivas de Concesión de Licencias a GitHub](#3-license-to-github-policies) ###

La licencia de este Acuerdo se concede en virtud de la [Licencia Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obtener más información, consulte nuestro [repositorio de directivas del sitio](https://github.com/github/site-policy#license).

### [4. Infracción de Derechos de Autor y Directiva de DMCA](#4-copyright-infringement-and-dmca-policy) ###

Si el Cliente es propietario de derechos de autor y considera que el Contenido del Servicio infringe los derechos de autor del Cliente, el Cliente puede notificárselo a GitHub de conformidad con la [Política de retiro de DMCA](/es/site-policy/content-removal-policies/dmca-takedown-policy) (Ley estadounidense sobre derechos de autor en el milenio digital) de GitHub a través del [formulario de DMCA](https://github.com/contact/dmca) o enviando un correo electrónico a [copyright@github.com](mailto:copyright@github.com).

### [5. Derechos de Propiedad Intelectual Reservados](#5-intellectual-property-rights-reserved) ###

Entre las Partes, GitHub posee todos los derechos, títulos e intereses, incluidos todos los derechos de propiedad intelectual, en y para los Productos. GitHub se reserva todos los derechos sobre los Productos no otorgados expresamente al Cliente en virtud de este Acuerdo.

[G. Términos Adicionales para los Productos de GitHub](#g-github-additional-product-terms)
----------

Algunas características del Servicio pueden estar sujetas a términos adicionales según lo estipulado en los [Términos Adicionales para los Productos de GitHub](/es/site-policy/github-terms/github-terms-for-additional-products-and-features). Al acceder o usar estas funciones, el Cliente acepta los Términos de productos adicionales de GitHub.

[H. Licencias de Suscripción](#h-subscription-licenses)
----------

Las Licencias de Suscripción se otorgan por Usuario y múltiples Usuarios no pueden usar la misma Licencia de Suscripción. El Cliente puede reasignar una Licencia de suscripción a un nuevo Usuario solo después de noventa (90) días a partir de la última reasignación de esa misma Licencia de suscripción, a menos que la reasignación se deba a (i) falla o pérdida permanente del hardware, (ii) terminación del empleo del Usuario o contrato, o (iii) reasignación temporal de Licencias de Suscripción para cubrir la ausencia de un Usuario. Cuando el Cliente reasigna una Licencia de Suscripción de un Usuario a otro, el Cliente debe bloquear el acceso del Usuario anterior a la Licencia de Suscripción ya las Organizaciones del Cliente.

[I. Entidades Afiliadas](#i-affiliates)
----------

Los Afiliados del Cliente están autorizados a usar los Productos de acuerdo con este Acuerdo, siempre que el Cliente siga siendo totalmente responsable de su acceso y uso de los Productos.

[J. Pago](#j-payment)
----------

### [1. Precios; Tarifas](#1-pricing-fees) ###

**Términos de pago** Nuestros precios están disponibles en [github.com/pricing](https://github.com/pricing) (a no ser que se negocie otra cosa entre las Partes y se haga constar en un Formulario de Pedido). El Cliente acepta pagar las Tarifas en su totalidad, por adelantado, sin deducciones ni compensaciones de ningún tipo, en dólares estadounidenses. El Cliente debe pagar las Tarifas dentro de los treinta (30) días posteriores a la fecha de la factura de GitHub. Los montos pagaderos en virtud de este Acuerdo no son reembolsables, excepto que se disponga lo contrario en este Acuerdo. Si el Cliente no paga las Tarifas a tiempo, GitHub se reserva el derecho, además de tomar cualquier otra acción legal o de equidad, de (i) cobrar intereses sobre los montos vencidos al 1,0 % por mes o la tasa de interés más alta permitida por la ley, el que sea menor, y cobrar todos los gastos de recuperación, y (ii) rescindir el Formulario de Pedido o SOW aplicable. El Cliente es el único responsable de todos los impuestos, tarifas, aranceles y evaluaciones gubernamentales (excepto los impuestos basados en los ingresos netos de GitHub) que se imponen o vencen en relación con este Acuerdo.

**Facturación basada en uso** Algunas características del Servicio se facturan en función del uso que el Cliente haga de ellas. Se puede incluir una cantidad limitada de estas características del Servicio en su plan por un período limitado sin cargo adicional. Si elige comprar funciones de Servicio pagas más allá de la cantidad incluida en su plan, paga esas funciones de Servicio en función de su uso real en el mes anterior. El pago mensual de estas compras se cobrará periódicamente en forma vencida, siempre que para los clientes facturados, las funciones pagadas del Servicio se facturen por adelantado. Consulte los [Términos Adicionales para los Productos de GitHub](/es/site-policy/github-terms/github-terms-for-additional-products-and-features) para obtener más información al respecto.

### [2. Compra de Licencias de Suscripción Adicionales](#2-purchasing-additional-subscription-licenses) ###

El Cliente puede obtener Licencias de suscripción adicionales en virtud de este Acuerdo enviando una solicitud a través del Servicio o a través de su equipo de ventas. Si el Cliente compra las Licencias de Suscripción adicionales, el Cliente debe pagar las Tarifas vigentes en ese momento por ellas, prorrateadas por el saldo del Plazo de Suscripción aplicable. Tras la renovación de las Licencias de Suscripción del Cliente por otro Plazo de Suscripción, GitHub facturará todas las Licencias de Suscripción a la vez anualmente, a menos que se especifique lo contrario en un Formulario de Pedido.

### [3. Autorización](#3-authorization) ###

El Cliente autoriza a GitHub a cargar las Tarifas en la tarjeta de crédito registrada, la cuenta de PayPal u otros métodos de pago aprobados.

[K. Vigencia; Rescisión; Suspensión](#k-term-termination-suspension)
----------

### [1. Vigencia](#1-term) ###

Este Acuerdo comienza en la Fecha de entrada en vigencia y continuará vigente hasta que una Parte lo rescinda de conformidad con esta Sección K.

### [2. Resolución por Conveniencia; Cancelación de la Cuenta](#2-termination-for-convenience-account-cancellation) ###

Cualquiera de las Partes puede rescindir un Formulario de pedido (si corresponde) o este Acuerdo, sin causa, con un aviso por escrito con al menos treinta (30) días de anticipación. Si el Cliente elige rescindir un Formulario de pedido o Acuerdo, es responsabilidad del Cliente cancelar correctamente su cuenta con GitHub accediendo a Configuración en la barra de navegación global en la parte superior de la pantalla. GitHub no puede cancelar cuentas en respuesta a un correo electrónico o solicitud telefónica.

### [3. Rescisión por Incumplimiento Sustancial](#3-termination-for-material-breach) ###

Cualquiera de las Partes puede rescindir este Acuerdo inmediatamente después de la notificación si la otra Parte incumple una obligación material en virtud de este Acuerdo y no subsana el incumplimiento dentro de los treinta (30) días a partir de la fecha en que recibe la notificación. GitHub puede rescindir este Acuerdo si la Cuenta del Cliente ha sido suspendida por más de 90 días.

### [4 Efecto de la Terminación](#4-effect-of-termination) ###

* *Formularios de Pedido.* Tras la rescisión de este Acuerdo, el Cliente no podrá ejecutar Formularios de pedido adicionales (si corresponde); sin embargo, este Acuerdo permanecerá en vigor durante el resto de los Formularios de pedido activos. Cuando un Formulario de Pedido se resuelve o vence, en lo que se refiere a dicho Formulario de Pedido: (i) el Periodo de Vigencia finalizará de inmediato; (ii) cualquier Licencia de Suscripción del Formulario de Pedido se resolverá de inmediato y el Cliente ya no tendrá derecho a usar el Servicio; (iii) si se adeudaban Tarifas antes de la rescisión, el Cliente deberá abonarlas de inmediato; (iv) cada Parte devolverá de inmediato (o, si la otra parte lo solicita, destruirá) toda la Información Confidencial que pertenezca a la otra Parte en la medida en que lo permita el Servicio. Sin perjuicio de lo anterior, GitHub hará un esfuerzo razonable para proporcionar al Cliente una copia de los Contenidos de su cuenta legal y no infractora previa solicitud; siempre que el Cliente haga esta solicitud dentro de los 90 días posteriores a la terminación, suspensión o degradación.

* GitHub retendrá y usará la información del Cliente según sea necesario para cumplir con nuestras obligaciones legales, resolver disputas y hacer cumplir los acuerdos de GitHub, pero salvo requisitos legales, GitHub eliminará el perfil completo del Cliente y el Contenido de sus repositorios dentro de los 90 días posteriores a la terminación o vencimiento (aunque parte de la información puede permanecer en las copias de seguridad cifradas). Esta información no se puede recuperar una vez que se ha cancelado la cuenta del Cliente.

* GitHub no eliminará el Contenido que el Cliente haya aportado a los repositorios de Usuarios externos o que los Usuarios externos hayan bifurcado.

### [5. Suspensión](#5-suspension) ###

GitHub tiene el derecho de suspender el acceso a la totalidad o parte del Servicio, incluida la eliminación de Contenido, en cualquier momento por la violación de este Acuerdo o para proteger la integridad, la operatividad y la seguridad del Servicio, con efecto inmediato, con o sin previo aviso. A menos que lo prohíba la ley o un proceso legal, o para evitar daños inminentes al Servicio o a cualquier tercero, GitHub generalmente proporciona un aviso en forma de banner o correo electrónico antes de dicha suspensión. GitHub, a su discreción y de buena fe, adaptará cualquier suspensión según sea necesario para preservar la integridad, la operatividad y la seguridad del Servicio.

### [6. Vigencia](#6-survival) ###

Todas las disposiciones de este Acuerdo que, por su naturaleza, deban sobrevivir a la terminación sobrevivirán a la terminación, incluidas, entre otras, las disposiciones de propiedad, las exenciones de garantía, la indemnización y las limitaciones de responsabilidad.

[L. Comunicaciones con GitHub](#l-communications-with-github)
----------

### [1. Comunicación Electrónica Requerida](#1-electronic-communication-required) ###

A efectos contractuales, el Cliente (1) acepta recibir comunicaciones en formato electrónico a través de la dirección de correo electrónico que envió o a través del Servicio; y (2) acepta que todos los Términos de servicio, acuerdos, avisos, divulgaciones y otras comunicaciones que GitHub proporciona electrónicamente satisfacen cualquier requisito legal que esas comunicaciones cumplirían si estuvieran en papel. Esta sección no afecta los derechos irrenunciables del Cliente.

### [2. Las Notificaciones Legales a GitHub Deben Constar por Escrito](#2-legal-notice-to-github-must-be-in-writing) ###

Las comunicaciones realizadas a través del correo electrónico o del sistema de mensajería de GitHub Support no constituirán un aviso legal para GitHub en ninguna situación en la que se requiera notificación a GitHub por contrato o cualquier ley o regulación. Las notificaciones legales a GitHub deben constar por escrito y [entregarse al representante legal de GitHub](/es/site-policy/other-site-policies/guidelines-for-legal-requests-of-user-data#submitting-requests).

[M. Garantía limitada; Descargo de responsabilidad](#m-limited-warranty-disclaimer)
----------

*Garantía General*. Cada Parte declara y garantiza a la otra que tiene el poder legal y la autoridad para celebrar este Acuerdo, y que este Acuerdo y cada Formulario de pedido y SOW son celebrados por un empleado o agente de dicha Parte con toda la autoridad necesaria para obligar a tal Parte de los términos y condiciones de este Acuerdo.

*Garantía de los Servicios Profesionales.* A menos que se establezca lo contrario en una SOW, GitHub garantiza que todos los Servicios profesionales prestados en virtud de este Acuerdo se realizarán de manera profesional y eficiente por personal debidamente calificado. La única obligación de GitHub y el único recurso del Cliente en caso de incumplimiento de esta garantía será, según el exclusivo criterio de GitHub y por su cuenta y riesgo: (i) volver a prestar de inmediato cualquier Servicio Profesional que no cumpla esta garantía; o bien (ii) si el incumplimiento no se puede subsanar, resolver la SOW y reembolsar las Tarifas prepagadas no utilizadas.

*Exención de Responsabilidad del Servicio.* GitHub presta el Servicio **«TAL CUAL»** y **«SEGÚN DISPONIBILIDAD»** sin garantías de ningún tipo. Sin limitar esto, GitHub renuncia expresamente a todas las garantías, ya sean expresas, implícitas o legales, con respecto al Servicio, incluidas, entre otras, cualquier garantía de comerciabilidad, idoneidad para un propósito particular, título, seguridad, precisión y no infracción. GitHub no garantiza que el Servicio cumplirá con los requisitos del Cliente; que el Servicio será ininterrumpido, oportuno, seguro o libre de errores; que la información proporcionada a través del Servicio es precisa, confiable o correcta; que cualquier defecto o error será corregido; que el Servicio estará disponible en cualquier momento o lugar en particular; o que el Servicio está libre de virus u otros componentes dañinos. GitHub no será responsable de ningún riesgo de pérdida resultante de la descarga y/o el uso por parte del Cliente de archivos, información, Contenido u otro material obtenido del Servicio.

*Exención de Responsabilidad respecto a las Versiones Preliminares Beta.* El cliente puede optar por utilizar las vistas previas beta a su exclusivo criterio. Es posible que las vistas previas beta no sean compatibles y se puedan cambiar en cualquier momento sin previo aviso. Las vistas previas beta pueden no ser tan confiables o disponibles como el Servicio. Las Vistas Previas Beta no están sujetas a las mismas medidas de seguridad y auditoría a las que el Servicio ha estado y está sujeto. GitHub no tendrá ninguna responsabilidad que surja de o en relación con Beta Previews. **El Cliente usa las Versiones Preliminares Beta por su cuenta y riesgo.**

[N. Limitación de Responsabilidad](#n-limitations-of-liability)
----------

***Daños Indirectos.* En la máxima medida permitida por la ley aplicable, en ningún caso ninguna de las Partes será responsable ante la otra ni ante un tercero por daños indirectos, especiales, imprevistos, punitivos o emergentes (incluidos el lucro cesante y la pérdida de ingresos o de datos) ni por el coste de la obtención de productos de sustitución que se deriven de o estén relacionados con este Acuerdo, cualquiera que sea su causa y tanto si la responsabilidad se fundamenta en una reclamación contractual, de garantía o extracontractual (incluida la negligencia), o en la responsabilidad objetiva o en cualquier otro criterio, y tanto si se ha advertido a la Parte de la posibilidad de que se produzcan tales daños como si no.**

***Limitación de la responsabilidad total.* En la máxima medida permitida por la ley aplicable, en ningún caso la responsabilidad acumulada total de cualquiera de las partes en virtud de este Acuerdo por todas las causas de acción y por todas las teorías de responsabilidad excederá el importe de las Tarifas que el Cliente haya abonado realmente a GitHub durante los doce (12) meses anteriores a la reclamación que haya dado lugar a tal responsabilidad. Para los productos y servicios (incluido el uso de los Productos) que se proporcionan de forma gratuita, la responsabilidad de GitHub se limita a los daños directos hasta cinco mil dólares estadounidenses (5000,00 USD). Respecto a las Versiones Preliminares de Beta, la responsabilidad de GitHub se limita a los daños directos hasta quinientos dólares estadounidenses (500,00 USD).**

***Exclusiones.* Las exclusiones y limitaciones establecidas en este apartado N no se aplicarán a la responsabilidad que surja de (1) el incumplimiento de una Parte de sus obligaciones de confidencialidad según el apartado P, a excepción de toda la responsabilidad relacionada con el Contenido (excluido el Contenido de GitHub), que permanecerá sujeta a las limitaciones y exclusiones anteriores, o (2) las obligaciones de defensa de una Parte según el apartado O.**

[O. Defensa frente a Reclamaciones; Exoneración](#o-defense-of-claims-release)
----------

Las Partes se defenderán entre sí contra las demandas de terceros que puedan surgir y en la medida descrita en este apartado O y abonarán el importe de cualquier sentencia final adversa o acuerdo aceptado resultante, pero solo si se notifica de inmediato a la Parte demandada y esta tiene el derecho de ejercer la defensa y cualquier acuerdo relativo a ella. La Parte defendida debe proporcionar a la Parte demandada toda la asistencia, información y autoridad solicitada. La Parte demandada reembolsará a la otra Parte los gastos de bolsillo razonables en los que incurra para brindar asistencia, y no resolverá ni admitirá ningún reclamo con respecto a un reclamo de un tercero sin el consentimiento previo por escrito de la otra Parte, para no ser irrazonablemente retenido o retrasado. En este apartado O se describen los únicos recursos que asisten a las Pates y la responsabilidad total frente a tales demandas.

### [1. Por parte de GitHub](#1-by-github) ###

GitHub defenderá al Cliente contra cualquier reclamo presentado por un tercero no afiliado en la medida en que alegue que el uso autorizado del Servicio por parte del Cliente infringe un derecho de autor, una patente o una marca comercial o se apropia indebidamente de un secreto comercial de un tercero no afiliado. Si GitHub no puede resolver tal reclamación en términos comercialmente razonables, puede, según su exclusivo criterio, ya sea: (a) modificar, reparar o reemplazar el Servicio (según corresponda); o bien (b) resolver la suscripción del Cliente y reembolsar cualquier tarifa de suscripción abonada de antemano que no se haya utilizado. GitHub no tendrá ninguna obligación en virtud de este apartado O.1 por ninguna reclamación de este tipo que surja de: i) la modificación del Servicio o la combinación, el funcionamiento o el uso del Servicio con equipos, dispositivos, software, sistemas o datos que no sean los expresamente autorizados por este Acuerdo (lo que incluye la Documentación); (ii) el hecho de que el Cliente no deje de usar el Servicio después de recibir una notificación en la que se le inste a ello; (iii) las obligaciones del Cliente en virtud del apartado O.2; (iv) cualesquiera productos o servicios (lo que incluye el uso del Servicio) proporcionados por GitHub sin cargo; o (v) el acceso a o el uso de Versiones Preliminares Beta. A los efectos de la obligación de GitHub en virtud de esta Sección O.1, el Servicio incluye componentes de código abierto incorporados por GitHub en el mismo.

### [2. Por parte del Cliente](#2-by-customer) ###

El Cliente defenderá a GitHub contra cualquier reclamación presentada por un tercero no afiliado que surja de: (i) el Contenido del Cliente que el Cliente cargue en el Servicio; (ii) la infracción de este Acuerdo por parte del Cliente, lo que incluye la infracción de la confidencialidad o del apartado C por parte del Cliente; o (iii) cualquier equipo, dispositivo, software, sistema o datos de marcas de terceros que el Cliente combine, opere o use con el Servicio.

### [3. Conflictos con otros Usuarios](#3-disputes-with-other-users) ###

Si el Cliente tiene una disputa con uno o más Usuarios, el Cliente libera a GitHub de todos los reclamos, demandas y daños (reales y consecuentes) de todo tipo y naturaleza, conocidos y desconocidos, que surjan de tales disputas o estén relacionados de alguna manera con ellas.

[P. Confidencialidad](#p-confidentiality)
----------

Ninguna de las Partes utilizará la Información Confidencial de la otra Parte, excepto según lo permita este Acuerdo. Cada Parte acuerda mantener en confidencialidad y proteger la Información Confidencial de la otra Parte utilizando al menos el mismo grado de atención que utiliza para su propia información de naturaleza similar, pero en cualquier caso al menos con un grado de atención razonable. Cada Parte acuerda tomar todas las precauciones razonables para evitar cualquier divulgación no autorizada de la Información confidencial de la otra Parte, incluida, entre otras, la divulgación de dicha Información confidencial solo a sus Representantes que (i) tienen la necesidad de conocer dicha información, (ii) son partes a acuerdos apropiados suficientes para cumplir con esta Sección P, y (iii) están informados de las restricciones de uso y divulgación establecidas en esta Sección P. Cada Parte es responsable de todos los actos y omisiones de sus Representantes. Las obligaciones anteriores no impedirán que ninguna de las Partes revele Información Confidencial de la otra Parte de conformidad con una orden o un requerimiento de un tribunal, juzgado, organismo administrativo u otro organismo público, *siempre y cuando* la Parte a la que se le exija tal revelación se lo notifique en términos razonables la otra Parte para permitirla impugnar la orden o el requerimiento en cuestión, a menos que dicha notificación esté prohibida por ley. Las restricciones establecidas en esta Sección P sobrevivirán a la terminación o vencimiento de este Acuerdo.

[Q. Servicios Profesionales](#q-professional-services)
----------

Cuando el Cliente solicite Servicios profesionales, GitHub proporcionará una SOW que detallará dichos Servicios profesionales. GitHub realizará los Servicios profesionales descritos en cada SOW. GitHub controlará la forma y los medios de realización de los Servicios Profesionales y se reserva el derecho de determinar el personal asignado. GitHub puede utilizar a terceros para realizar los Servicios Profesionales, siempre que GitHub siga siendo responsable de sus actos y omisiones. El Cliente reconoce y acepta que GitHub retiene todos los derechos, títulos e intereses sobre todo lo que se use o desarrolle en relación con la prestación de los Servicios profesionales, incluido el software, las herramientas, las especificaciones, las ideas, los conceptos, las invenciones, los procesos, las técnicas y los conocimientos. En la medida en que GitHub entregue algo al Cliente mientras presta los Servicios profesionales, GitHub otorga al Cliente una licencia no exclusiva, intransferible, mundial, libre de regalías y de duración limitada para usar esos entregables durante la vigencia de este Acuerdo, únicamente en junto con el uso del Servicio por parte del Cliente.

[R. Cambios en el Servicio o los Términos](#r-changes-to-the-service-or-terms)
----------

GitHub se reserva el derecho, a su exclusivo criterio, de modificar este Acuerdo en cualquier momento y actualizará este Acuerdo en caso de que se produzcan tales modificaciones. GitHub notificará al Cliente sobre cambios importantes en este Acuerdo, como aumentos de precios, al menos 30 días antes de que el cambio entre en vigencia mediante la publicación de un aviso en el Servicio o el envío de un correo electrónico a la dirección de correo electrónico principal especificada en su cuenta de GitHub. El uso continuado del Servicio por parte del Cliente después de esos 30 días constituye la aceptación de dichas revisiones de este Acuerdo. Para cualquier otra modificación, el uso continuado del Servicio por parte del Cliente constituye la aceptación de nuestras revisiones de este Acuerdo. El Cliente puede consultar todos los cambios de este Acuerdo en la [directiva del sitio de GitHub](https://github.com/github/site-policy).

GitHub cambia el Servicio a través de Actualizaciones y la adición de nuevas funciones. Sin perjuicio de lo anterior, GitHub se reserva el derecho en cualquier momento de modificar o interrumpir, temporal o permanentemente, el Servicio (o cualquier parte de este) con o sin previo aviso.

[S. Soporte Técnico.](#s-support)
----------

GitHub brindará Soporte técnico estándar para el Servicio sin cargo adicional las veinticuatro (24) horas del día, cinco (5) días a la semana, excepto los fines de semana y los feriados nacionales de EE. UU. El soporte estándar solo se ofrece a través de la emisión de boletos basada en la web a través del soporte de GitHub, y las solicitudes de soporte deben iniciarse desde un usuario con el que el equipo de soporte de GitHub pueda interactuar. GitHub puede proporcionar Soporte premium (con sujeción a los términos del [soporte premium de GitHub para Enterprise Cloud](/es/support/learning-about-github-support/about-github-premium-support)) o Soporte técnico dedicado para el Servicio con el nivel de Soporte, las Tarifas y el Periodo de Suscripción especificados en un Formulario de Pedido o una SOW.

[T. Disposiciones adicionales](#t-miscellaneous)
----------

### [1. Legislación Aplicable](#1-governing-law) ###

Si la oficina principal del Cliente se encuentra en las Américas, este Acuerdo se regirá e interpretará de acuerdo con las leyes del Estado de California, sin dar efecto a los principios de conflicto de leyes, cualquier acción o procedimiento legal que surja de este Acuerdo será presentado exclusivamente en los tribunales federales o estatales ubicados en el Distrito Norte de California, y las Partes por el presente dan su consentimiento a la jurisdicción personal y el lugar en el mismo. Si la oficina principal del Cliente está fuera de las Américas, este Acuerdo se regirá por las leyes de Irlanda, cualquier acción legal o procedimiento que surja de este Acuerdo se iniciará exclusivamente en los tribunales ubicados en Dublín, y las Partes por el presente aceptan la jurisdicción personal y el lugar. en esto. Las Partes acuerdan expresamente que la Convención de las Naciones Unidas sobre Contratos para la Venta Internacional de Mercaderías y la Ley Uniforme de Transacciones de Información Informática no se aplicarán a este Acuerdo. Sin perjuicio de cualquier disposición en contrario en lo anterior, GitHub puede presentar un reclamo de reparación equitativa en cualquier tribunal con jurisdicción adecuada.

### [2. Comentarios](#2-feedback) ###

El Cliente puede proporcionar Comentarios a GitHub con respecto a los Productos. La retroalimentación es voluntaria y no es información confidencial del cliente, incluso si se designa como tal. GitHub puede ejercer y explotar plenamente dichos Comentarios con el fin de (i) mejorar el funcionamiento, la funcionalidad y el uso de las ofertas de productos existentes y futuras de GitHub y comercializar dichas ofertas; y (ii) publicar estadísticas agregadas sobre la calidad de los Productos, siempre que no se utilice ningún dato de dicha publicación para identificar específicamente al Cliente, sus empleados o el código de software propietario del Cliente.

### [3. No Transferibilidad](#3-non-assignability) ###

Ninguna de las Partes puede ceder o transferir este Acuerdo, en su totalidad o en parte, sin el consentimiento previo por escrito de la otra Parte, dicho consentimiento no debe negarse injustificadamente, y cualquier intento de hacerlo será nulo y sin efecto, excepto que GitHub pueda ceder este Acuerdo en su totalidad, previa notificación a la otra parte pero sin el consentimiento de la otra Parte, en relación con una fusión, adquisición, reorganización corporativa o venta de todos o sustancialmente todos los negocios o activos de la parte cedente.

### [4. Renuncia](#4-waiver) ###

Las obligaciones de una Parte en virtud de este Acuerdo solo pueden ser renunciadas por escrito firmado por un representante autorizado de la otra Parte. Ninguna falla o demora por parte de una Parte de este Acuerdo en el ejercicio de cualquier derecho en virtud del presente operará como una renuncia al mismo, ni ningún ejercicio único o parcial del mismo impedirá cualquier otro ejercicio o el ejercicio posterior del mismo o el ejercicio de cualquier derecho en virtud del presente por ley o equidad.

### [5. Conservación](#5-severability) ###

Si un tribunal de jurisdicción competente considera que alguna disposición de este Acuerdo es ilegal, inválida o inaplicable, las Partes modificarán o reformarán este Acuerdo para dar el mayor efecto posible a esa disposición. Cualquier disposición que no pueda modificarse o reformarse de esta manera se considerará eliminada y las disposiciones restantes de este Acuerdo continuarán en pleno vigor y efecto.

### [6. Enmiendas; Acuerdo Completo; Orden de prioridad](#6-amendments-complete-agreement-order-of-precedence) ###

Este Acuerdo solo puede modificarse mediante una enmienda por escrito firmada por un representante autorizado de GitHub, o mediante la publicación de GitHub de una versión revisada de acuerdo con la Sección R. Este Acuerdo representa el acuerdo completo y exclusivo entre las Partes. Este Acuerdo reemplaza cualquier propuesta o acuerdo anterior oral o escrito, y cualquier otra comunicación entre las Partes relacionada con el tema de estos términos, incluidos los acuerdos de confidencialidad o no divulgación. En caso de conflicto entre los términos de este Acuerdo y cualquier Formulario de pedido o SOW, los términos del Formulario de pedido o SOW prevalecerán con respecto a ese Formulario de pedido o SOW únicamente.

### [7. Publicidad](#7-publicity) ###

Si el Cliente muestra públicamente el nombre de su empresa u organización en su cuenta o muestra públicamente sus marcas comerciales o logotipos en su página de perfil, el Cliente permite que GitHub use el nombre de su empresa u organización para identificar al Cliente como cliente de GitHub en materiales promocionales. El Cliente puede revocar este permiso ocultando el nombre de su empresa u organización para que no se muestre públicamente y notificando a GitHub por escrito que deje de usar el nombre de su organización en materiales promocionales. Sin embargo, GitHub no tendrá la obligación de eliminar o recuperar ningún uso o distribución anterior de los materiales promocionales.

### [8. Fuerza Mayor.](#8-force-majeure) ###

GitHub estará exento de responsabilidad en la medida en que no pueda cumplir con ninguna obligación en virtud de este Acuerdo debido a causas extraordinarias fuera de su control razonable, incluidos actos de Dios, desastres naturales, huelgas, cierres patronales, disturbios, actos de guerra, epidemias o fallas de energía, telecomunicaciones o red.

### [9. Contratistas Independientes](#9-independent-contractors) ###

Cada Parte es un contratista independiente con respecto al objeto de este Acuerdo. Nada de lo contenido en este Acuerdo se considerará o interpretará de ninguna manera para crear una asociación legal, sociedad, empresa conjunta, empleo, agencia, fiduciario u otra relación similar entre las Partes, y ninguna de las Partes puede obligar a la otra contractualmente.

### [10. Preguntas](#10-questions) ###

¿Preguntas sobre los Términos de servicio? [Contáctenos](https://github.com/contact/).
