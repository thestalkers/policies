Términos de GitHub para productos y funciones adicionales - Documentación de GitHub(function(){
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
4. Términos de GitHub para productos y funciones adicionales

[Site policy](/es/site-policy)
----------

En este artículo

Términos de GitHub para productos y funciones adicionales
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-terms-for-additional-products-and-features)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-terms-for-additional-products-and-features.md)

En este artículo
----------

* [Comportamiento](#actions)

* [Seguridad avanzada](#advanced-security)

* [Base de datos de asesoramiento](#advisory-database)

* [Espacios de código](#codespaces)

* [Puntos de referencia competitivos](#competitive-benchmarking)

* [Conectar](#connect)

* [Copiloto de GitHub](#github-copilot)

* [Importador de GitHub Enterprise](#github-enterprise-importer)

* [npm](#npm)

* [Paquetes](#packages)

* [Páginas](#pages)

* [Versiones Preliminares](#previews)

* [Programa de Patrocinadores](#sponsors-program)

* [Imágenes de servidor SQL](#sql-server-images)

Fecha de entrada en vigor de la versión: 27 de agosto de 2026

Cuando usa GitHub, es posible que tenga acceso a muchos productos y funciones adicionales ("Productos y funciones adicionales"). Dado que muchos de los Productos y Funciones Adicionales ofrecen diferentes funcionalidades, su Contrato con nosotros (el «Acuerdo») incluye los términos específicos de ese producto o función combinados con su acuerdo principal: los Términos de servicio de GitHub o el Acuerdo de cliente de GitHub, o los Términos de servicio corporativos de GitHub u otro acuerdo heredado de GitHub, o un contrato de licencias por volumen de Microsoft. A continuación, enumeramos esos productos y características, junto con los términos adicionales correspondientes que se aplican a su uso de ellos.

Al usar los Productos y funciones adicionales, también acepta los Términos de GitHub aplicables para los Productos y funciones adicionales que se enumeran a continuación. El incumplimiento de estos términos de GitHub en relación con los productos y características adicionales supone el incumplimiento del acuerdo. Los términos en mayúsculas que no estén definidos aquí tendrán el significado que se les confiera en el Acuerdo.

**Para usuarios de Enterprise**

* Los usuarios de **GitHub Enterprise Cloud** podrían tener acceso a los siguientes productos y características adicionales: Actions, Advanced Security (incluidos Code Security y Secret Protection), Advisory Database, Codespaces, Dependabot, GitHub Enterprise Importer, Packages y Pages.

* Los usuarios de **GitHub Enterprise Server** podrían tener acceso a los siguientes productos y características adicionales: Actions, Advanced Security (incluidos Code Security y Secret Protection), Advisory Database, Connect, Dependabot, GitHub Enterprise Importer, Packages, Pages e imágenes de SQL Server.

[Comportamiento](#actions)
----------

Acciones de GitHub le permite crear flujos de trabajo de ciclo de vida de desarrollo de software personalizados directamente en su repositorio de GitHub. Las acciones se facturan en función del uso. En la [documentación de Actions](/es/actions) se incluyen los detalles, como las cantidades de recursos informáticos y almacenamiento (según el plan de su Cuenta) y cómo supervisar el uso de minutos de Actions y establecer límites de uso.

No se puede usar Actions ni ningún elemento del producto o servicio de Actions si eso supone el incumplimiento del Acuerdo, las [Directivas de Uso Aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies) o las limitaciones del servicio de Acciones de GitHub establecidas en la [documentación de Actions](/es/actions/concepts/billing-and-usage). Además, independientemente de si una acción utiliza ejecutores autohospedados, las acciones no deben usarse para:

* Criptominería;
* Interrumpir, obtener o intentar obtener acceso no autorizado a cualquier servicio, dispositivo, dato, cuenta o red (que no sean los autorizados en el [Programa de Recompensas por la Detección de Errores de GitHub](https://bounty.github.com));
* La provisión de una aplicación o servicio independiente o integrado que ofrezca el producto o servicio de Acciones, o cualquier elemento del producto o servicio de Acciones, con fines comerciales;
* Cualquier actividad que suponga una carga para nuestros servidores, cuando esa carga sea desproporcionada con respecto a los beneficios proporcionados a los usuarios (por ejemplo, no uses Acciones como una red de entrega de contenido o como parte de una aplicación sin servidor, pero una Acción de bajo beneficio podría estar bien si también es de baja carga); o
* Si usas ejecutores alojados en GitHub, cualquier otra actividad no relacionada con la producción, prueba, implementación o publicación del proyecto de software asociado con el repositorio donde se usan las Acciones de GitHub.

Para evitar violaciones de estas limitaciones y el abuso de las Acciones de GitHub, GitHub puede monitorear su uso de las Acciones de GitHub. El uso indebido de las Acciones de GitHub puede resultar en la terminación de trabajos, restricciones en su capacidad para usar Acciones de GitHub, la desactivación de repositorios creados para ejecutar Acciones de una manera que viole estos Términos o, en algunos casos, la suspensión o terminación de su cuenta de GitHub.

*Uso para Desarrollo y Pruebas*

Solo puede acceder y usar Acciones de GitHub para desarrollar y probar sus aplicaciones. Solo un usuario con licencia puede acceder a una máquina virtual proporcionada por Actions en cualquier momento.

*Desarrollador Autorizado*

Designas a GitHub como tu desarrollador autorizado con respecto al software de Apple incluido en Acciones. GitHub es responsable de cumplir con los términos de cualquier software incluido en las Acciones y mantendrá confidencial cualquier información confidencial de Apple a la que se acceda como parte de las Acciones.

*Acceso a los Servicios de Repositorios de Terceros*

Si otorga acceso a GitHub a sus cuentas de servicio de repositorio de terceros, autoriza a GitHub a escanear las cuentas, incluidos los contenidos de sus repositorios públicos y privados, con el fin de proporcionar acciones de GitHub.

*Programas de Ejecución Autohospedados en Acciones de GitHub*

Si usa ejecutores autohospedados, tiene la capacidad de desactivar las actualizaciones automáticas, pero GitHub se reserva el derecho de anular su elección para las actualizaciones de seguridad críticas.

[Seguridad avanzada](#advanced-security)
----------

GitHub pone a disposición de los clientes características de seguridad adicionales con licencias de Advanced Security. A partir del 1 de abril de 2025, las características que anteriormente solo estaban disponibles en una única licencia de GitHub Advanced Security estarán disponibles de forma alternativa en dos licencias independientes: GitHub Code Security (características de escaneo de código y análisis de dependencias) y GitHub Secret Protection (características de análisis de secretos). En la [documentación de Advanced Security](/es/get-started/learning-about-github/about-github-advanced-security) encontrará más detalles.

Se otorgan licencias para las características de Advanced Security con base en "Confirmadores únicos". Un "Confirmador único" es un usuario con licencia de GitHub Team, GitHub Enterprise, GitHub Enterprise Cloud o GitHub Enterprise Server, que ha realizado una confirmación en los últimos 90 días en cualquier repositorio con alguna funcionalidad de GitHub Advanced Security activada. Debes adquirir una licencia de usuario de GitHub Advanced Security apropiada para cada uno de tus confirmadores únicos. Solo puedes utilizar las características de GitHub Advanced Security en las bases de código que desarrollas o que se desarrollan para ti. En el caso de los usuarios de GitHub Team y GitHub Enterprise Cloud, algunas características de Advanced Security también requieren utilizar Acciones de GitHub.

Para el análisis de secretos con GitHub Advanced Security o GitHub Secret Protection, al participar en comprobaciones automáticas de validez de los patrones de asociados, los tokens de terceros expuestos se pueden compartir con el asociado correspondiente, con el fin de proporcionarle más información sobre la validez del token. No todos los asociados tienen su sede en Estados Unidos. La [documentación](/es/enterprise-cloud@latest/code-security/reference/secret-security/supported-secret-scanning-patterns) sobre patrones de examen de secretos proporciona más detalles sobre qué asociados admiten la comprobación de validez.

[Base de datos de asesoramiento](#advisory-database)
----------

La base de datos de asesoramiento de GitHub le permite explorar o buscar vulnerabilidades que afectan los proyectos de código abierto en GitHub.

*Concesión de Licencia a Nosotros*

Necesitamos tener el derecho legal de enviar sus contribuciones a GitHub Advisory Database en conjuntos de datos de dominio público, como la [Base de Datos Nacional de Vulnerabilidades](https://nvd.nist.gov/), y de conceder la licencia de GitHub Advisory Database en virtud de unos términos abiertos para que la utilicen los investigadores de seguridad, la comunidad de código abierto, la industria y el público. Usted acepta publicar sus contribuciones a GitHub Advisory Database de acuerdo con la [licencia de Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/).

*Licencia de GitHub Advisory Database*

La licencia de GitHub Advisory Database se concede bajo la [licencia de Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). La condición de atribución se puede cumplir mediante un enlace a GitHub Advisory Database en <https://github.com/advisories> o a los registros individuales de GitHub Advisory Database utilizados, con el prefijo <https://github.com/advisories>.

[Espacios de código](#codespaces)
----------

*Nota: El servicio github.dev, que está disponible presionando . en un repositorio o navegando directamente a github.dev, se rige por los Términos del servicio de la versión beta de GitHub*.

GitHub Codespaces le permite desarrollar código directamente desde su navegador usando el código dentro de su repositorio de GitHub. Codespaces y cualquier elemento del servicio de Codespaces no se pueden usar en violación del Acuerdo o las Políticas de uso aceptable. Además, Codespaces no debe usarse para:

* Criptominería;
* Usar nuestros servidores para interrumpir, obtener o intentar obtener acceso no autorizado a cualquier servicio, dispositivo, datos, cuenta o red (que no sean los autorizados por el programa de recompensas por errores de GitHub);
* La provisión de una aplicación o servicio independiente o integrado que ofrezca Codespaces o cualquier elemento de Codespaces con fines comerciales;
* Cualquier actividad que suponga una carga para nuestros servidores, cuando esa carga sea desproporcionada con respecto a los beneficios proporcionados a los usuarios (por ejemplo, no uses Codespaces como una red de entrega de contenido, como parte de una aplicación sin servidor o para alojar cualquier tipo de producción frente a la aplicación); o
* Cualquier otra actividad no relacionada con el desarrollo o prueba del proyecto de software asociado con el repositorio donde se inicia GitHub Codespaces.

Para evitar violaciones de estas limitaciones y el abuso de los espacios de código de GitHub, GitHub puede monitorear su uso de los espacios de código de GitHub. El uso indebido de GitHub Codespaces puede resultar en la terminación de su acceso a Codespaces, restricciones en su capacidad para usar GitHub Codespaces o la desactivación de repositorios creados para ejecutar Codespaces de una manera que viole estos Términos.

Codespaces le permite cargar extensiones desde Microsoft Visual Studio Marketplace ("Extensiones de Marketplace") para usar en su entorno de desarrollo, por ejemplo, para procesar los lenguajes de programación en los que está escrito su código. Las licencias de Extensiones de Marketplace se conceden de acuerdo con sus propios términos de uso, como se indica en el Marketplace de Visual Studio, que se encuentran en <https://aka.ms/vsmarketplace-ToU>. GitHub no ofrece garantías de ningún tipo en relación con las Extensiones del Mercado y no es responsable de las acciones de los autores externos de las Extensiones del Mercado a los que se les otorga acceso a Su Contenido. Codespaces también le permite cargar software en su entorno a través de funciones devcontainer. Dicho software se proporciona bajo los términos de uso separados que lo acompañan. Su uso de cualquier aplicación de terceros es bajo su propio riesgo.

La versión de disponibilidad general de Codespaces no está disponible actualmente para los clientes del gobierno de EE. UU. Los clientes del gobierno de EE. UU. pueden continuar usando Codespaces Beta Preview bajo términos separados. Consulte los [Términos de Beta Preview](/es/site-policy/github-terms/github-terms-of-service#k-beta-previews).

[Puntos de referencia competitivos](#competitive-benchmarking)
----------

Si ofrece un producto o servicio que haga competencia a cualquier producto o servicio de GitHub, mediante ese producto o servicio de GitHub, acepta y renuncia por la presente a cualquier restricción relativa a GitHub sobre el uso competitivo y las pruebas comparativas en las condiciones que rigen su producto o servicio competitivo. Si no pretende renunciar a estas restricciones en sus condiciones de uso, no podrá usar ese producto o servicio de GitHub.

[Conectar](#connect)
----------

Con GitHub Connect, puede compartir determinadas características y datos entre su implementación de GitHub Enterprise Server y su organización de GitHub Enterprise Cloud o su cuenta empresarial de GitHub.com. Para habilitar GitHub Connect, debe tener al menos una (1) cuenta en GitHub Enterprise Cloud o GitHub.com y una (1) implementación con licencia de GitHub Enterprise Server. Su uso de GitHub Enterprise Cloud o GitHub.com a través de Connect se rige por los términos bajo los cuales obtiene la licencia de GitHub Enterprise Cloud o GitHub.com. El uso de los Datos Personales se rige por la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement).

[Copiloto de GitHub](#github-copilot)
----------

Para los titulares de licencias de GitHub Copilot Business y Copilot Enterprise que las adquieran directamente de GitHub, el uso de GitHub Copilot se regirá por los [Términos específicos de los servicios de IA generativa de GitHub](https://github.com/customer-terms/github-generative-ai-services-terms).

Si realiza la compra a través de Microsoft, el uso de GitHub Copilot se regirá por los [Términos de producto de Microsoft](https://www.microsoft.com/licensing/terms).

Para el resto de usuarios de GitHub Copilot, el uso de dicho servicio se regirá por lo dispuesto en el [apartado J (Funciones de IA) de los Términos de servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service#j-ai-features-training-and-your-data).

[Importador de GitHub Enterprise](#github-enterprise-importer)
----------

Importer es un marco para exportar datos de otras fuentes para importarlos a la plataforma GitHub. Importer se entrega «tal cual».

[npm](#npm)
----------

Npm es un servicio de alojamiento de paquetes de software que le permite alojar sus paquetes de software de forma privada o pública y utilizar paquetes como dependencias en sus proyectos. Npm es el registro de registro para el ecosistema de JavaScript. El registro público de npm es de uso gratuito, pero a los clientes se les factura si desean publicar paquetes privados o administrar paquetes privados mediante equipos. La [documentación de npm](https://docs.npmjs.com/) incluye datos sobre la limitación de los tipos de cuentas y cómo administrar [paquetes privados](https://docs.npmjs.com/about-private-packages) y [organizaciones](https://docs.npmjs.com/organizations). El uso aceptable del registro de npm se describe en los [términos del código abierto](https://www.npmjs.com/policies/open-source-terms). Hay términos complementarios para los planes [solo](https://www.npmjs.com/policies/solo-plan) y [org](https://www.npmjs.com/policies/orgs-plan) de npm. Los [Términos de Uso](https://www.npmjs.com/policies/terms) de npm se aplican a su uso de npm.

[Paquetes](#packages)
----------

GitHub Packages es un servicio de alojamiento de paquetes de software que le permite alojar sus paquetes de software de forma privada o pública y utilizar paquetes como dependencias en sus proyectos. Los paquetes de GitHub se facturan según el uso. La [documentación de Packages](/es/packages/learn-github-packages/introduction-to-github-packages) incluye datos, como el ancho de banda y las cantidades de almacenamiento (según el plan de su Cuenta), y cómo supervisar el uso de Packages y establecer límites de uso. El uso del ancho de banda de Packages está limitado por las [Directivas de Uso Aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies).

[Páginas](#pages)
----------

Cada Cuenta incluye acceso al [Servicio de hospedaje estático de GitHub Pages](/es/pages/getting-started-with-github-pages/what-is-github-pages). Las páginas de GitHub están destinadas a alojar páginas web estáticas, pero principalmente como escaparate para proyectos personales y organizacionales.

Las Páginas de GitHub no están destinadas ni permitidas para ser utilizadas como un servicio de alojamiento web gratuito para ejecutar su negocio en línea, sitio de comercio electrónico o cualquier otro sitio web que esté dirigido principalmente a facilitar transacciones comerciales o proporcionar software comercial como servicio (SaaS ). Se permiten algunos esfuerzos de monetización en las páginas, como botones de donación y enlaces de financiación colectiva.

*Límites de Uso y Ancho de Banda*

Las Páginas de GitHub están sujetas a algunos límites de uso y ancho de banda específicos, y pueden no ser apropiadas para algunos usos de ancho de banda alto. Consulte nuestros [Límites de GitHub Pages](/es/pages/getting-started-with-github-pages/github-pages-limits) para obtener más información.

*Usos Prohibidos*

GitHub Pages no se puede utilizar de ninguna forma que incumpla el Acuerdo, las [Directivas de Uso Aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies) o las limitaciones del servicio de GitHub Pages que se establecen en la [documentación de Pages](/es/pages/getting-started-with-github-pages/github-pages-limits#usage-limits).

Si tiene dudas sobre si el uso actual o previsto se incluye en estas categorías, póngase en contacto con el [Portal de soporte técnico de GitHub](https://support.github.com/). GitHub se reserva el derecho en todo momento de reclamar cualquier subdominio de GitHub sin responsabilidad.

*Ejercicios educativos*

No se prohíbe el uso de GitHub Pages para crear una copia de un sitio web existente como ejercicio de aprendizaje. Sin embargo, debe escribir el código usted mismo, el sitio no debe recopilar ningún dato de usuario, y debe incluir una renuncia de responsabilidad destacada en el sitio que indica que el proyecto no está asociado con el original y que solo se creó para fines educativos.

[Versiones Preliminares](#previews)
----------

Vistas previas significa software, servicios en línea y productos y funciones adicionales proporcionados con fines de vista previa, evaluación, demostración o prueba, o versiones preliminares de estos, como alfa, beta o acceso anticipado. Si su Acuerdo no incluye términos y condiciones que aborden las Vistas previas, se aplicarán los siguientes términos. GitHub otorga un derecho limitado para usar una instancia que no sea de producción de la Vista previa. Las vistas previas se proporcionan "TAL CUAL", "CON TODOS LOS DEFECTOS" y "SEGÚN DISPONIBILIDAD". GitHub puede modificar o cancelar las Versiones Preliminares en cualquier momento y sin aviso previo. Cualquier información que le proporcionemos sobre una vista previa privada se considerará información confidencial de GitHub. Si elige proporcionar comentarios o sugerencias sobre una Vista previa, podemos usar esos comentarios para cualquier propósito sin obligación de ningún tipo. La responsabilidad máxima de GitHub se limita a los daños directos hasta un importe de 500 $ estadounidenses. GitHub no tiene la obligación de defenderlo, indemnizarlo o eximirlo de toda responsabilidad por reclamos presentados por terceros que surjan de su uso de las Vistas previas.

[Programa de Patrocinadores](#sponsors-program)
----------

Los patrocinadores de GitHub permiten a la comunidad de desarrolladores apoyar financieramente a las personas y organizaciones que diseñan, construyen y mantienen los proyectos de código abierto de los que dependen, directamente en GitHub. Para convertirse en Desarrollador Patrocinado, debe aceptar los [Términos Adicionales del Programa de Patrocinadores de GitHub](/es/site-policy/github-terms/github-sponsors-additional-terms).

[Imágenes de servidor SQL](#sql-server-images)
----------

Puede descargar la imagen de contenedor de Microsoft SQL Server Standard Edition para archivos de Linux ("Imágenes de SQL Server"). Deberá desinstalar las Imágenes de SQL Server cuando finalice su derecho a utilizar el Software. Microsoft Corporation puede deshabilitar las imágenes de SQL Server en cualquier momento.
