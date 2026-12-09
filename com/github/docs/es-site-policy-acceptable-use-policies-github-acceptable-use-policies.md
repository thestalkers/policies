Políticas de uso aceptable de GitHub - Documentación de GitHub(function(){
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
4. Políticas de uso aceptable de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Políticas de uso aceptable de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/acceptable-use-policies/github-acceptable-use-policies)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Facceptable-use-policies%2Fgithub-acceptable-use-policies.md)

En este artículo
----------

* [1. Cumplimiento de la Legislación y la Normativa](#1-compliance-with-laws-and-regulations)

* [2. Seguridad del usuario](#2-user-safety)

* [3. Propiedad Intelectual, autenticidad e información privada](#3-intellectual-property-authenticity-and-private-information)

* [4. Correo no deseado y actividad no auténtica en GitHub](#4-spam-and-inauthentic-activity-on-github)

* [5. Acceso al sitio y seguridad de este](#5-site-access-and-safety)

* [6. Límites de uso de los servicios](#6-services-usage-limits)

* [7. Restricciones de uso de la información](#7-information-usage-restrictions)

* [8. Privacidad](#8-privacy)

* [9. Uso excesivo del ancho de banda](#9-excessive-service-use)

* [10. Publicidad en GitHub](#10-advertising-on-github)

* [11. Protección del usuario](#11-user-protection)

**Versión breve:***Hospedamos una amplia variedad de proyectos colaborativos de todo el mundo, y esa colaboración solo funciona si nuestros usuarios son capaces de trabajar juntos de buena fe. Mientras usa el Servicio, debe cumplir nuestras Directivas de Uso Aceptable, que incluyen algunas restricciones sobre el contenido y la conducta en GitHub relacionadas con la seguridad del usuario, la propiedad intelectual, la privacidad, la autenticidad y otras limitaciones. En resumen, rogamos a los usuarios que se comporten de una forma excelente los unos con los otros.*

Los términos en mayúsculas utilizados pero no definidos en estas Directivas de uso aceptable tienen el significado que se les asigna en su acuerdo principal con nosotros: los [Términos de servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service) o el Contrato de cliente de GitHub, o los [Términos de servicio corporativos de GitHub](/es/site-policy/github-terms/github-corporate-terms-of-service) u otro contrato heredado de GitHub, o un contrato de licencias por volumen de Microsoft. Para los clientes sujetos a los Términos de servicio corporativos heredados, los términos «usted», «su» y demás usos de la segunda persona formal se refieren al «Cliente» o a los «Usuarios». Los términos «nosotros», «nos», y «nuestro» se refieren a «GitHub».

[1. Cumplimiento de la Legislación y la Normativa](#1-compliance-with-laws-and-regulations)
----------

Usted es responsable de utilizar el Servicio de conformidad con todas las leyes y reglamentaciones aplicables y con todas nuestras Políticas de uso aceptable. Estas directivas se pueden actualizar de vez en cuando y se proporcionan a continuación.

[2. Seguridad del usuario](#2-user-safety)
----------

No permitimos contenido o actividad en GitHub que:

* Es ilegal o promueve actividades ilegales;

* sean [sexualmente obscenos](/es/site-policy/acceptable-use-policies/github-sexually-obscene-content) o estén relacionados con la explotación o el abuso sexuales, inclusive si van dirigidos contra menores;

* Es calumnioso, difamatorio o fraudulento;

* sean [discriminatorios o abusivos](/es/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination) hacia cualquier persona física o grupo;

* sean [información falsa, imprecisa o intencionadamente engañosa](/es/site-policy/acceptable-use-policies/github-misinformation-and-disinformation) y sea probable que afecten negativamente a los intereses del público (lo que incluye la salud, la seguridad, la integridad de las elecciones y la participación cívica);

* sean constitutivos de [acoso o abuso](/es/site-policy/acceptable-use-policies/github-bullying-and-harassment) hacia otra persona física o grupo, lo que incluye a nuestros empleados, ejecutivos y agentes, así como a los demás usuarios;

* sean constitutivos de [amenazas o incitación a la violencia](/es/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content) hacia cualquier persona física o grupo, en especial cuando se basen en quiénes son;

* [representen o hagan apología gratuita de la violencia](/es/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content), lo que incluye las imágenes violentas; o

* sean ajenos al tema o interactúen con funciones de la plataforma de un modo que, de forma significativa o reiterada, [alteren la experiencia de los demás usuarios](/es/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users).

[3. Propiedad Intelectual, autenticidad e información privada](#3-intellectual-property-authenticity-and-private-information)
----------

No permitimos contenido o actividad en GitHub que:

* Infrinja cualquier derecho de propiedad de cualquier parte, incluidas patentes, marcas registradas, secretos comerciales, derechos de autor, derechos de publicidad u otros derechos;

* Comparte ilegalmente claves de licencia de productos no autorizadas, software para generar claves de licencia de productos no autorizadas o software para eludir los controles de claves de licencia de productos, incluida la extensión de una licencia gratuita más allá de su período de prueba;

* supongan [hacerse pasar por cualquier persona o entidad](/es/site-policy/acceptable-use-policies/github-impersonation), incluidos todos nuestros empleados o representantes, lo que incluye el uso de asociaciones falsas con GitHub o la falsa manifestación fraudulenta de su identidad o de la finalidad del sitio; o

* [infrinjan la privacidad de cualquier tercero](/es/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy), por ejemplo, la publicación de información personal de otra persona sin su consentimiento.

[4. Correo no deseado y actividad no auténtica en GitHub](#4-spam-and-inauthentic-activity-on-github)
----------

No permitimos contenido o actividad en GitHub que sea:

* Actividad masiva automatizada excesiva y actividad no auténtica coordinada, como
  * spam
  * Minería de criptomonedas;

* Distribución masiva de promociones y publicidad prohibida por los términos y políticas de GitHub;
* Interacciones no auténticas, como cuentas falsas y actividad no auténtica automatizada;
* Abuso de rango, como protagonismo automático o seguimiento;
* Creación o participación en mercados secundarios con el propósito de la proliferación de actividad no auténtica;
* Usar GitHub como plataforma para propagar abusos en otras plataformas;
* Phishing o intento de phishing; o
* uso de nuestros servidores para cualquier forma de actividad masiva automatizada excesiva, para imponer una carga indebida a nuestros servidores a través de medios automatizados o para transmitir cualquier forma de publicidad o de solicitud no solicitadas a través de nuestros servidores, como los planes de enriquecimiento rápido;
* incentivos por (o incentivos del compromiso no auténtico con) recompensas como airdrops de criptomonedas, tokens, créditos, obsequios u otros regalos.

[5. Acceso al sitio y seguridad de este](#5-site-access-and-safety)
----------

No permitimos contenido o actividad en GitHub que:

* apoyen directamente [ataques activos ilegítimos o campañas de malware](/es/site-policy/acceptable-use-policies/github-active-malware-or-exploits) que causen daños técnicos, como el uso de nuestra plataforma para distribuir archivos ejecutables maliciosos o como infraestructura de ataque, por ejemplo, organizando ataques de denegación de servicio o gestionando servidores de comandos y control, sin que exista una finalidad implícita o explícita de doble uso antes de que se produzca el abuso; o
* Utiliza nuestros servidores para interrumpir o intentar interrumpir, u obtener o intentar obtener acceso no autorizado a cualquier servicio, dispositivo, datos, cuenta o red. Tenga en cuenta que las actividades permitidas en los programas de recompensas por la detección de errores, como el [programa de recompensas por la detección de errores de GitHub](https://bounty.github.com), no se consideran "no autorizados", pero solo deben afectar a la organización cuyo programa de recompensas por errores autorizó la actividad.

[6. Límites de uso de los servicios](#6-services-usage-limits)
----------

No reproducirá, duplicará, copiará, venderá, revenderá ni explotará ninguna parte del Servicio, uso del Servicio o acceso al Servicio sin nuestro permiso expreso por escrito.

[7. Restricciones de uso de la información](#7-information-usage-restrictions)
----------

Puede utilizar la información de nuestro Servicio por los siguientes motivos, independientemente de si la información se extrajo, se recopiló a través de nuestra API o se obtuvo de otra manera:

* Los investigadores pueden usar información pública no personal del Servicio con fines de investigación, pero solo si las publicaciones resultantes de esa investigación son de [acceso abierto](https://en.wikipedia.org/wiki/Open_access).
* Los archivistas pueden usar la información pública del Servicio con fines de archivo.

El raspado se refiere a la extracción de información de nuestro Servicio a través de un proceso automatizado, como un bot o un rastreador web. Scraping no se refiere a la recopilación de información a través de nuestra API. Consulte el apartado H de los [Términos de servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service#h-api-terms) para conocer los términos aplicables a la API.

No puede usar información del servicio (ya sea extraída, recopilada a través de nuestra API u obtenida de otra manera) con fines de envío de correo no deseado, ni tampoco para enviar correos electrónicos no solicitados a los usuarios ni para vender información personal a, por ejemplo, seleccionadores de personal, cazatalentos y bolsas de trabajo.

Su uso de la información del Servicio debe cumplir la [Declaración de privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement).

[8. Privacidad](#8-privacy)
----------

Está prohibido el uso indebido de información personal.

Cualquier persona, entidad o servicio que recopile datos del servicio debe cumplir la [declaración de privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement), especialmente en lo que respecta a la recopilación de información personal. Si recopila cualquier información personal del servicio, acepta que solo utilizará dicha información para el propósito para el cual el usuario la autorizó. Usted se compromete a proteger de forma razonable toda información personal que haya recopilado en el servicio y a responder con prontitud a las reclamaciones, solicitudes de retirada y solicitudes de "no contactar" procedentes de nosotros o de otros usuarios.

[9. Uso excesivo del ancho de banda](#9-excessive-service-use)
----------

Las limitaciones de ancho de banda del Servicio varían según las funciones que utilice. Si determinamos que su uso de ancho de banda es significativamente excesivo en relación con otros usuarios de características similares, nos reservamos el derecho de suspender su Cuenta, acelerar su alojamiento de archivos o limitar su actividad de otra manera hasta que pueda reducir su consumo de ancho de banda. También nos reservamos el derecho, después de proporcionar un aviso previo, de eliminar los repositorios que determinamos que ejercen una presión indebida sobre nuestra infraestructura. Para obtener orientación sobre el uso aceptable del almacenamiento de objetos en repositorios, vea [Acerca de los archivos grandes en GitHub](/es/repositories/working-with-files/managing-large-files/about-large-files-on-github). Para obtener más detalles sobre las limitaciones de ancho de banda de funciones específicas, consulte los [Términos adicionales de los productos de GitHub](/es/site-policy/github-terms/github-terms-for-additional-products-and-features).

[10. Publicidad en GitHub](#10-advertising-on-github)
----------

**Versión breve:***En general, no prohibimos el uso de GitHub con fines publicitarios. Sin embargo, esperamos que nuestros usuarios respeten algunas limitaciones para que GitHub no se convierta en un paraíso del correo no deseado. Esto es algo que a nadie le interesa.*

Si bien entendemos que es posible que desee promocionar su Contenido mediante la publicación de los nombres o logotipos de los seguidores en su Cuenta, el enfoque principal del Contenido publicado en o a través de su Cuenta para el Servicio no debe ser la publicidad o el marketing promocional. Esto incluye Contenido publicado en o a través de Páginas, Paquetes, repositorios y todas las demás partes del Servicio. Puede incluir imágenes estáticas, enlaces y texto promocional en los documentos LÉAME o en las secciones de descripción del proyecto asociadas con su Cuenta, pero deben estar relacionados con el proyecto que aloja en GitHub. No puede anunciarse en las Cuentas de otros Usuarios, por ejemplo, mediante la publicación de contenido monetizado o excesivo en ediciones.

No puede promocionar ni distribuir contenidos ni actividades que sean ilegales o estén prohibidos por cualquier otro motivo en virtud de los [Términos de servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service) o de las [Directivas de Uso Aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies), lo que incluye la actividad masiva automatizada excesiva (por ejemplo, el envío de correo no deseado), los planes de enriquecimiento rápido o las manifestaciones falsas o los engaños relacionados con su promoción.

Si decide publicar cualquier material promocional en su Cuenta, usted es el único responsable de cumplir con todas las leyes y reglamentos aplicables, incluidas, entre otras, las Directrices sobre endosos y testimonios de la Comisión Federal de Comercio de EE. UU. Nos reservamos el derecho de eliminar cualquier material promocional o anuncios que, a nuestro exclusivo criterio, violen los términos o políticas de GitHub.

[11. Protección del usuario](#11-user-protection)
----------

No debe participar en actividades que perjudiquen significativamente a otros usuarios.

Interpretaremos nuestras políticas y resolveremos disputas a favor de proteger a los usuarios en su conjunto.

---

**Cumplimiento.** GitHub conserva toda la discreción para [adoptar medidas](/es/site-policy/github-terms/github-community-guidelines#what-happens-if-someone-violates-githubs-policies) en respuesta a cualquier infracción de estas directivas, lo que incluye la suspensión de cuentas, la [resolución](/es/site-policy/github-terms/github-terms-of-service#3-github-may-terminate) de cuentas y la [eliminación](/es/site-policy/github-terms/github-terms-of-service#2-github-may-remove-content) de contenidos. Consulte también las [Pautas de la Comunidad de GitHub](/es/site-policy/github-terms/github-community-guidelines) para obtener las medidas que puede adoptar si algo o alguien lo ofende.

**Restablecimiento y apelaciones.** Si su contenido o su cuenta se han deshabilitado o restringido y desea restablecerlos o presentar una apelación, consulte la [página Apelación y Restablecimiento de GitHub](/es/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) para obtener información sobre el proceso y utilice nuestro [formulario de apelación y restablecimiento](https://support.github.com/contact/reinstatement) para enviar una solicitud al respecto.
