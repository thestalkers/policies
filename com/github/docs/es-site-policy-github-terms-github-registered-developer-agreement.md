Acuerdo de desarrollador registrado de GitHub - Documentación de GitHub(function(){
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
4. Acuerdo de desarrollador registrado de GitHub

[Site policy](/es/site-policy)
----------

Acuerdo de desarrollador registrado de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-registered-developer-agreement)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-registered-developer-agreement.md)

GitHub tiene la suerte de tener muchos desarrolladores que se integran con nuestra plataforma. Creemos que es increíble y queremos que esa experiencia sea aún mejor. El Programa para desarrolladores de GitHub (el "Programa") nos ayuda a conectarnos con usted, compartir información con usted y respaldar sus esfuerzos creativos mejor que nunca. La relación especial entre GitHub y la comunidad de desarrolladores que crea el Programa requiere un conjunto especial de términos. Bienvenido al Acuerdo de desarrollador registrado ("Acuerdo").

Este Acuerdo es un acuerdo legal entre usted ("usted") y GitHub, Inc. ("GitHub", "nosotros" o "nosotros"). Asegúrese de leer este Acuerdo detenidamente: rige su participación en el Programa y solo estamos dispuestos a permitirle participar en el Programa si acepta todos los términos de este Acuerdo. Al hacer clic en "Acepto" a continuación, o al participar en el Programa de cualquier manera, por ejemplo, al acceder a información sobre productos o funciones de GitHub que aún no están disponibles para el público en general, usted acepta estar sujeto a todos los términos de este Acuerdo. SI ESTÁ CELEBRANDO ESTE ACUERDO EN NOMBRE DE UNA COMPAÑÍA U OTRA ENTIDAD LEGAL, USTED DECLARA QUE TIENE LA AUTORIDAD LEGAL PARA VINCULAR A LA ENTIDAD A ESTE ACUERDO, EN CUYO CASO "USTED" SIGNIFICARÁ LA ENTIDAD QUE REPRESENTA. SI USTED NO TIENE DICHA AUTORIDAD, O SI NO ESTÁ DE ACUERDO CON LOS TÉRMINOS Y CONDICIONES DE ESTE ACUERDO, DEBE SELECCIONAR EL BOTÓN "CANCELAR" Y NO PODRÁ PARTICIPAR EN EL PROGRAMA. SI USTED ES UNA EMPRESA U OTRA ENTIDAD LEGAL, USTED REPRESENTA QUE LA PERSONA QUE HACE CLIC EN "ACEPTO" TIENE LA AUTORIDAD PARA VINCULARLO A ESTE ACUERDO.

1. **Se aplicarán los Términos de Uso de GitHub.com**

   Debe tener una cuenta en GitHub.com para poder participar en el Programa. Al hacer clic en «Acepto» en la parte inferior de este Acuerdo, también acepta quedar vinculado por los [Términos de Servicio](/es/site-policy/github-terms/github-terms-of-service) (los «TDS») de GitHub.com. En el caso de un conflicto directo entre este Acuerdo y los TOS, este Acuerdo prevalecerá; de lo contrario, ambos acuerdos se aplicarán a usted al mismo tiempo.

2. **Términos del Programa**

   Publicamos las [Ventajas y directrices del Programa](/es/integrations/concepts/github-developer-program) («Información General del Programa»). Como es de esperar, la descripción general del programa cambiará de vez en cuando. Estos cambios se aplicarán a usted como participante del Programa, por lo que le recomendamos que revise periódicamente la Descripción general del programa para mantenerse informado de cualquier cambio. Por una variedad de razones, es posible que debamos cambiar, suspender o descontinuar el Programa o algunos de los beneficios que ofrecemos. Usted acepta que podemos hacer esas cosas sin responsabilidad hacia usted, excepto como se especifica en la Sección 9.

3. **Licencia de API**

   Siempre que cumpla con los TDS, este Acuerdo y los Términos del Programa, le concedemos una licencia internacional limitada, no exclusiva e intransferible durante la vigencia de este Acuerdo para acceder y usar nuestra API (como se define en los [TDS](/es/site-policy/github-terms/github-terms-of-service)) únicamente con la finalidad de desarrollar, demostrar, probar y respaldar la interoperabilidad y las integraciones entre sus productos y servicios y los nuestros.

   Prometes no hacer nada malo con nuestra API. Entre otras cosas, esto significa que usted no modificará, publicará, venderá, arrendará, otorgará licencias, distribuirá ni otorgará sublicencias de nuestra API, y no permitirá ni permitirá que otros lo hagan; descompilar, desensamblar, realizar ingeniería inversa o intentar derivar el código fuente de nuestra API; reproducir, modificar o crear trabajos derivados de nuestra API; utilizar nuestra API para proporcionar servicios de oficina, alojamiento de aplicaciones o servicios de procesamiento a terceros; incorporar o combinar o integrar nuestra API con cualquiera de sus productos o servicios; o usar nuestra API para participar, apoyar o permitir cualquier tipo de actividad ilegal.

   Nos reservamos el derecho en cualquier momento de modificar o interrumpir, temporal o permanentemente, su acceso a la API (o cualquier parte de ella) con o sin previo aviso. Es su exclusiva responsabilidad asegurarse de que su uso de la API sea compatible con la API vigente en ese momento. Aparte de los derechos que le otorgamos expresamente en este Acuerdo o los TOS, no le otorgamos ningún derecho o licencia para nuestra API ni para ningún otro producto o servicio de GitHub.

4. **Servicios de autorización de cuentas**

   Como parte del programa, GitHub puede ofrecer servicios de autorización de cuentas, como [OAuth 2.0](/es/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps), para el propósito principal de crear aplicaciones que se pueden integrar con la plataforma de GitHub. Estos servicios de autorización de cuenta no están diseñados para usarse como único proveedor de identidades para su aplicación o servicio. GitHub se reserva el derecho de suspender el acceso a cualquier aplicación mediante sus servicios de autorización de cuenta que: (i) consume una cantidad desproporcionada de recursos en comparación con otras aplicaciones (por ejemplo, si la aplicación está induciendo a los usuarios a crear varias o "desechar" cuentas de GitHub); (ii) infringiría las [Directivas de uso aceptable de GitHub](/es/site-policy/acceptable-use-policies/github-acceptable-use-policies) si la aplicación se hospedaba en nuestra plataforma; (iii) facilita o incentiva cualquier actividad de spam o no auténtica en GitHub (por ejemplo, recompensas prometedores para la creación de cuentas); (iv) se presenta a sí mismo o a su página de inicio de sesión de una manera que sugiere patrocinio, aprobación o afiliación con GitHub; o (v) falsifica o oculta lo que hace (por ejemplo, si una aplicación realiza alguna acción, como repositorios protagonizados, en nombre de un usuario sin que se revele explícitamente esta acción).

5. **Sus Productos, Servicios e Integraciones**

   Sus productos, servicios e integraciones (colectivamente, sus "Productos") son su responsabilidad. Eso significa que usted es el único responsable de desarrollar, operar y mantener todos los aspectos de sus Productos; asegurarse de que todos los materiales utilizados con o en sus Productos sean legales en todas las jurisdicciones donde se utilizan sus Productos y no promuevan actividades ilegales; obtener cualquier derecho o licencia necesarios para usar y/o distribuir cualquier software de terceros que use, incluya, integre o distribuya con sus Productos; y brindar a sus clientes usuarios finales el mismo soporte técnico de alta calidad para sus Productos cuando operan en conjunto con nuestra API o cualquier otro de nuestros productos y servicios que usted cuando operan por su cuenta.

6. **Marketing y publicidad**

   El marketing y la publicidad de sus integraciones con GitHub son valiosos para ambos. Queremos asegurarnos de que eso suceda de la manera correcta, por lo que hemos incluido algo de lenguaje aquí para ayudar a aclarar algunos "hacer" y "no hacer" básicos.

   Usted acepta que no hará ninguna representación, garantía o respaldo a nadie en nombre de GitHub (incluidos, entre otras cosas, cualquier producto o servicio de GitHub). A menos que digamos específicamente que está bien en los Términos del programa, promete no declarar ni dar a entender que hemos desarrollado, respaldado, revisado o aprobado de otro modo ninguno de sus Productos.

   Si decide promocionar o publicitar alguno de nuestros productos o servicios en relación con sus Productos, tendrá que asegurarse de cumplir con los términos de este Acuerdo, los Términos del Programa, los TDS, nuestra [directiva de marcas comerciales](/es/site-policy/content-removal-policies/github-trademark-policy) y cualquier otra directiva de GitHub aplicable. Sujeto a los términos y condiciones de este Acuerdo y los TDS, y durante la vigencia de este Acuerdo, le concedemos una licencia internacional limitada, revocable, no exclusiva e intransferible para usar nuestras marcas comerciales, marcas de servicio y logotipos (conjuntamente, las «Marcas de GitHub») de acuerdo con nuestra [directiva de marcas comerciales](/es/site-policy/content-removal-policies/github-trademark-policy) y como se especifica en los Términos del Programa, únicamente con la finalidad de publicitar su pertenencia al Programa.

   Queremos contarle al mundo sobre ti y tu participación en el Programa. Para ayudarnos a hacer eso, nos otorga una licencia limitada, revocable, mundial, no exclusiva e intransferible para usar sus marcas comerciales, marcas de servicio y logotipos (colectivamente, las "Marcas de socios") en nuestros materiales de marketing, únicamente para con la finalidad de promocionar el Programa y dar a conocer su participación en el mismo.

   A excepción de lo establecido en este Acuerdo y los TOS, nada en este Acuerdo se considerará que otorga a una de las partes ningún derecho, título o interés en las Marcas de la otra parte. Usted se compromete a no hacer lo siguiente, ya sea durante o después de la vigencia de este Acuerdo: (i) impugnar o ayudar a otros a impugnar las Marcas de GitHub, o nuestro registro o cumplimiento de las Marcas de GitHub; (ii) intentar adoptar, utilizar, solicitar o registrar cualquier marca comercial, marca de servicio, logotipo, URL, nombre de dominio de Internet o símbolo que resulte engañosamente similar a las Marcas de GitHub; o (iii) hacer declaraciones negativas, falsas o despectivas (ya sean escritas u orales) a cualquier tercero sobre nosotros, nuestros productos o nuestros servicios.

7. **Confidencialidad; materiales de prelanzamiento**

   Como desarrollador registrado en el Programa, puede obtener acceso a información especial que no está disponible para el resto del mundo. Debido a la naturaleza confidencial de esta información, es importante que nos aseguremos de que la mantenga en secreto.

   Usted acepta que cualquier información no pública que le proporcionemos, o a la que pueda tener acceso como parte del Programa, se considerará información confidencial de GitHub (colectivamente, "Información confidencial"), independientemente de si está marcada o identificada como tal. . Usted acepta usar dicha Información Confidencial únicamente para sus propósitos autorizados como participante en el Programa (el "Propósito"), y no para ningún otro propósito. Debe tomar precauciones razonables para evitar cualquier uso, divulgación, publicación o difusión no autorizados de nuestra Información confidencial. Usted se compromete a no divulgar, publicar ni difundir ninguna Información Confidencial a terceros que no sean sus empleados y personal subcontratado, y sólo en la medida en que: (i) necesitan conocer la Información Confidencial para la Finalidad; (ii) usted les hace saber la naturaleza confidencial de la Información Confidencial; (iii) usted sigue siendo responsable de los actos y omisiones de dichos empleados y personal subcontratado; y (iv) nosotros no prohibimos ni restringimos en modo alguno dicha divulgación.

   Usted comprende que la divulgación o el uso no autorizados de nuestra Información confidencial podría causarnos un daño irreparable y una lesión significativa que puede ser difícil de cuantificar para nosotros. En consecuencia, acepta que tendremos derecho a solicitar medidas cautelares inmediatas para asegurarnos de que cumple con este Acuerdo, además de cualquier otro derecho y recurso que podamos tener. Si la ley, el reglamento o una orden vinculante válida de un tribunal de jurisdicción competente le exige que divulgue nuestra Información confidencial, puede hacerlo, pero solo si nos notifica antes de hacerlo y hace todo lo posible para limitar dicha divulgación y para buscar un tratamiento confidencial y protector de dicha información.

   Las obligaciones de este Apartado 7 no se aplicarán a aquella información que pueda acreditar que: (i) estaba a disposición del público de forma general antes de que se la reveláramos; (ii) pasó a estar a disposición del público de forma general después de que se la reveláramos, sin que mediara acción u omisión por su parte, o por parte de sus empleados o personal subcontratado; (iii) tenía conocimiento de ella antes de que se la reveláramos a usted; (iv) le fue revelada por un tercero, que no tenía ninguna obligación de confidencialidad con respecto a ella; (v) la desarrolló usted de forma independiente sin vulnerar ninguna obligación de confidencialidad con nosotros o con terceros; o (vi) le dimos permiso para revelarla, en un escrito firmado por uno de nuestros representantes autorizados.

   Si le proporcionamos cualquier software de prelanzamiento o documentación o materiales relacionados, que pueden incluir videos u otras formas de contenido ("Materiales de prelanzamiento"), entonces sujeto a su cumplimiento de los términos y condiciones de este Acuerdo y los TOS, por la presente le otorgamos un derecho y una licencia no exclusivos, intransferibles y revocables para usar los Materiales preliminares únicamente para respaldar su prueba y/o desarrollo de productos o servicios que están diseñados para operar en combinación con los sistemas o programas para los cuales el Prelanzamiento Los materiales de liberación están diseñados. Si los Materiales de prelanzamiento van acompañados de un acuerdo de licencia por separado, usted acepta que se aplicará el acuerdo de licencia por separado (además de cualquier disposición más restrictiva contenida en este Acuerdo o los TOS). Usted acepta no descompilar, realizar ingeniería inversa, desensamblar ni reducir de otro modo los Materiales de versión preliminar a una forma perceptible por humanos, y promete no modificar, interconectar, alquilar, arrendar, transmitir, vender o prestar los Materiales de versión preliminar., entero o en parte. Usted comprende que no tenemos ninguna obligación de proporcionarle ningún Material de versión preliminar, de proporcionarle actualizaciones, mejoras o correcciones a los Materiales de versión preliminar, ni de notificarle los cambios que realizamos en nuestros productos y servicios., ahora o en el futuro.

8. **Cuotas y pago**

   Puede haber cargos asociados con la participación en el Programa. Le informaremos cuáles son esas tarifas en los Términos del programa, ya que las actualizamos de vez en cuando (las "Tarifas del programa"). Si nos proporcionó su información de pago anteriormente, acepta que podemos cargar la misma tarjeta de crédito o cuenta de PayPal como parte de este Acuerdo. De lo contrario, deberá proporcionarnos una cuenta de pago válida y otra información de respaldo. Salvo que se indique expresamente lo contrario en la Sección 9, los pagos que nos haga por el Programa no son reembolsables. Usted nos autoriza a realizar un cargo automático en su cuenta de pago en el aniversario de su primera fecha de pago para cubrir todas las Cuotas del Programa del año siguiente, a menos que usted rescinda primero este Acuerdo con arreglo al Apartado 1. Todas las tarifas se pagan en dólares estadounidenses y no incluyen todos los impuestos, gravámenes o derechos impuestos por las autoridades fiscales (usted es responsable de todos ellos, excepto los impuestos basados en nuestros ingresos).

9. **Periodo de vigencia y rescisión**

   Este Acuerdo comienza en la fecha en que hace clic en "Aceptar" y continúa por un período de un (1) año. Este Acuerdo se renovará automáticamente por períodos sucesivos de un año, a menos que cualquiera de las partes notifique por escrito al menos treinta (30) días antes de que expire el plazo actual que desea rescindirlo, o uno de nosotros lo rescinde antes de acuerdo con esta Sección 9.

   Usted o GitHub pueden rescindir este Acuerdo por cualquier motivo, sin causa, con treinta (30) días de notificación previa por escrito a la otra parte. Si rescindimos este Acuerdo o descontinuamos su acceso al Programa por cualquier motivo que no sea su incumplimiento de este Acuerdo, los Términos del Programa o los TOS, como su único recurso y nuestra única obligación para dicha rescisión, le reembolsaremos el pro parte proporcional de las Tarifas del programa que nos pagó durante el plazo actual de este Acuerdo. Este Acuerdo terminará de inmediato, sin necesidad de notificación, si usted incumple cualquier término de este Acuerdo, los Términos del Programa o los TOS.

   Los derechos y obligaciones en las Secciones 1, 2, 3 (párrafos segundo y tercero), 4, 5, 6 (párrafos segundo y último), 7, 8 y 10 a 22 de este Acuerdo sobrevivirán a la terminación o vencimiento de este Acuerdo. Tras la rescisión o el vencimiento de este Acuerdo, todos los derechos y licencias que le otorgamos en este Acuerdo dejarán de existir de inmediato, usted devolverá (o, si lo solicitamos, destruirá) toda nuestra Información confidencial y cualquier copia (incluidas las copias electrónicas) que estén en su posesión o control, y certificará por escrito que ha cumplido con estos requisitos.

10. **Garantías y exenciones**

   Usted nos garantiza que: (i) tiene la autoridad necesaria para formalizar este Acuerdo y cumplir con sus obligaciones; (ii) llevará a cabo negocios de una manera que refleje favorablemente en todo momento los productos y servicios de GitHub y nuestro buen nombre, buena fe y reputación; (iii) no hará declaraciones ni manifestaciones falsas o engañosas con respecto a GitHub o nuestros productos y servicios; (iv) no asumirá ninguna obligación o responsabilidad, ni hará ninguna manifestación, garantía o respaldo a nadie en nuestro nombre (incluidos, entre otros, cualquiera de nuestros productos o servicios); y (v) no afirmará ni insinuará que nosotros hemos desarrollado, respaldado, revisado o aprobado en modo alguno sus Productos.

   EL PROGRAMA, LA API Y CUALQUIER INFORMACIÓN CONFIDENCIAL QUE LE DAMOS (INCLUYENDO, ENTRE OTROS, LOS MATERIALES DE PRE-LANZAMIENTO) SE PROPORCIONAN "TAL CUAL", Y SIN GARANTÍA DE NINGÚN TIPO, EXPLÍCITA O IMPLÍCITA. RENUNCIAMOS ESPECÍFICAMENTE A TODAS LAS GARANTÍAS O CONDICIONES IMPLÍCITAS DE COMERCIABILIDAD, IDONEIDAD PARA UN FIN DETERMINADO Y NO INFRACCIÓN. NO GARANTIZAMOS QUE LOS SERVICIOS O PRODUCTOS QUE PONEMOS A SU DISPOSICIÓN CUMPLIRÁN SUS REQUISITOS O LOS DE SUS USUARIOS FINALES.

11. **Indemnizaciones**

   Como parte del Programa, le brindamos muchas cosas útiles de prelanzamiento, y hay formas en que podría usar esas cosas de manera incorrecta que podrían causarnos daño. Con eso en mente, y dado que no podemos controlar las formas en que usted participa en el Programa, usted acepta que nos indemnizará, defenderá y eximirá de responsabilidad a todos y contra todos los reclamos que puedan surgir en relación con su participación en el Programa. el programa; su uso de la API, nuestra Información confidencial o cualquier otro producto y servicio de GitHub; su negligencia o mala conducta intencional; sus Productos, o cualquier integración que desarrolle, diseñe, promueva o distribuya utilizando nuestra API o cualquier Información Confidencial; cualquier declaración falsa que haga con respecto a nosotros, o nuestros productos o servicios; o su violación de cualquier parte de este Acuerdo.

12. **Limitación de responsabilidad**

   EN NINGÚN CASO SEREMOS RESPONSABLES ANTE USTED O TERCEROS POR DAÑOS INDIRECTOS, ESPECIALES, INCIDENTALES, CONSECUENTES, EJEMPLARES O PUNITIVOS, INCLUIDOS, ENTRE OTROS, DAÑOS POR PÉRDIDA DE DATOS, PÉRDIDA DE BENEFICIOS O COSTOS DE ADQUISICIÓN DE BIENES O SERVICIOS DE SUSTITUCIÓN, CUALQUIERA QUE SEA CAUSADO Y BAJO CUALQUIER TEORÍA DE RESPONSABILIDAD, YA SEA POR CONTRATO, AGRAVIO (INCLUYENDO, ENTRE OTROS, RESPONSABILIDAD POR PRODUCTOS, RESPONSABILIDAD ESTRICTA Y NEGLIGENCIA), O CUALQUIER OTRA TEORÍA, Y SI CONOCEMOS O NO DEBEMOS HABER CONOCIDO LA POSIBILIDAD DE DICHO DAÑO. EN NINGÚN CASO NUESTRA RESPONSABILIDAD TOTAL HACIA USTED QUE SURJA O ESTÉ RELACIONADA CON ESTE ACUERDO POR CUALQUIER CAUSA, E INDEPENDIENTEMENTE DE LA FORMA DE ACCIÓN, YA SEA POR CONTRATO O AGRAVIO, EXCEDERÁ LA MAYOR DE LAS (I) CANTIDADES QUE REALMENTE NOS PAGÓ EN VIRTUD DE ESTE ACUERDO; O (II) QUINIENTOS DÓLARES ($500). LAS LIMITACIONES ANTERIORES SE APLICARÁN A PESAR DE LA FALLA DEL PROPÓSITO ESENCIAL DE CUALQUIER RECURSO LIMITADO ESTABLECIDO EN ESTE ACUERDO.

13. **Control de exportaciones**

   No se le permite exportar o reexportar ninguna de nuestra Información confidencial, excepto según lo autoricen las leyes de los Estados Unidos y las leyes de la jurisdicción en la que se obtuvo la Información confidencial. En particular, no se le permite exportar o reexportar nuestra Información confidencial a ningún país embargado por EE. UU., a ninguna persona que figure en la lista de ciudadanos especialmente designados del Departamento del Tesoro de EE. UU. ni a ninguna persona que figure en la lista o entidad de personas denegadas del Departamento de Comercio de EE. Lista. Al unirse al Programa o recibir cualquiera de nuestra Información Confidencial, usted declara y garantiza que no se encuentra en ninguno de esos países ni en ninguna de esas listas.

14. **Derechos de propiedad**

   Usted acepta que GitHub y sus licenciantes poseen todos los derechos, títulos e intereses sobre la API, los Materiales de versión preliminar y todos los demás productos y servicios de GitHub; toda la información y datos relativos a sus configuraciones y combinaciones; y todas las modificaciones y trabajos derivados de cualquiera de los anteriores. Usted acepta no eliminar, alterar, cubrir ni ofuscar ningún aviso de derechos de autor u otros derechos de propiedad que coloquemos o incorporemos en la API, los Materiales de versión preliminar o cualquier otro producto y servicio de GitHub.

15. **Usuarios de la administración pública**

   Si usted es una entidad gubernamental, esta Sección se aplica a usted. Parte de nuestra Información confidencial puede considerarse "Artículos comerciales", tal como se define ese término en 48 CFR §2.101, que consta de «Software Informático Comercial» y «Documentación de Software Informático Comercial» tal como se definen dichos términos en 48 C.F.R. §12.212 o 48 CFR §227.7202, según corresponda. De acuerdo con 48 C.F.R. §12.212 o 48 CFR §227.7202-1 a través de 227.7202-4, según corresponda, el Software informático comercial y la Documentación del software informático comercial se otorgan bajo licencia a usuarios finales del gobierno de EE. UU. (a) solo como Artículos comerciales y (b) solo con los derechos que se otorgan a todos los demás usuarios finales de conformidad a los términos y condiciones del presente. GitHub, Inc. 88 Colin P. Kelly Street, San Francisco, CA 94107.

16. **Desarrollo independiente**

   Nada en este Acuerdo afectará nuestro derecho a desarrollar, adquirir, licenciar, comercializar, promocionar o distribuir productos, software o tecnologías que puedan competir con sus Productos.

17. **Comentarios**

   Siempre estamos tratando de mejorar, y sus comentarios nos ayudarán a hacerlo. Si elige enviarnos comentarios, sugerencias o recomendaciones para el Programa o para nuestros productos o servicios (colectivamente, "Comentarios"), reconoce y acepta que somos libres de usar esos Comentarios de la manera que queramos, sin restricciones ( sujeto a las patentes o derechos de autor aplicables, por supuesto).

18. **Contratistas independientes**

   Las partes de este Acuerdo son contratistas independientes. Ninguno de nosotros será considerado un empleado, agente, socio, franquiciador, franquiciado o representante legal del otro para ningún propósito y ninguno de nosotros tendrá ningún derecho, poder o autoridad para crear una obligación o responsabilidad en nombre del otro. .

19. **Cesión**

   No se le permite ceder o transferir este Acuerdo, o cualquiera de sus derechos en virtud del mismo, en su totalidad o en parte, por ministerio de la ley o de otra manera, sin nuestro consentimiento previo por escrito.

20. **Legislación aplicable y fuero**

   Este Acuerdo se interpretará e interpretará de acuerdo con las leyes del Estado de California, sin tener en cuenta los principios de conflicto de leyes. Todas las disputas que surjan de este Acuerdo estarán sujetas a la jurisdicción exclusiva de los tribunales estatales y federales ubicados en el condado de San Francisco, California, y cada uno de nosotros acepta la jurisdicción personal allí.

21. **Enmiendas; renuncias; ausencia de terceros beneficiarios**

   Este Acuerdo no puede modificarse, excepto mediante un escrito firmado por ambas partes. Cualquier renuncia a las disposiciones de este Acuerdo oa los derechos o recursos de una de las partes en virtud de este Acuerdo debe hacerse por escrito para que sea efectiva. Si se determina que algún término, condición o disposición de este Acuerdo es inválido o inaplicable, los términos restantes seguirán siendo válidos y exigibles en la mayor medida permitida por la ley. Cada uno de nosotros acepta expresamente que no hay terceros beneficiarios de este Acuerdo.

22. **Acuerdo completo**

   Este Acuerdo, los TOS y los Términos del programa contienen el acuerdo completo de las partes con respecto a su objeto y reemplazan todas las comunicaciones, representaciones, entendimientos y acuerdos anteriores, ya sean escritos u orales. Los términos o condiciones de cualquiera de sus órdenes de compra, reconocimientos u otros documentos que nos envíe en relación con este Acuerdo serán nulos y sin efecto.
