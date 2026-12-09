Términos y condiciones de las aplicaciones de código abierto de GitHub - Documentación de GitHub(function(){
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
4. Términos y condiciones de las aplicaciones de código abierto de GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Términos y condiciones de las aplicaciones de código abierto de GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-open-source-applications-terms-and-conditions)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-open-source-applications-terms-and-conditions.md)

En este artículo
----------

* [Conexión a GitHub](#connecting-to-github)

* [Avisos y licencias de código abierto](#open-source-licenses-and-notices)

* [Logotipos de GitHub](#githubs-logos)

* [Privacidad](#privacy)

* [Servicios adicionales](#additional-services)

* [Otras disposiciones](#miscellanea)

Estos Términos y condiciones de las aplicaciones de código abierto de GitHub ("Términos de la aplicación") son un acuerdo legal entre usted (ya sea como individuo o en nombre de una entidad) y GitHub, Inc. con respecto a su uso de las aplicaciones de GitHub, como GitHub Desktop™ y documentación asociada ("Software"). Estos Términos de la aplicación se aplican a la versión del código ejecutable del Software. El código fuente del Software está disponible por separado y de forma gratuita según los acuerdos de licencia de software de código abierto. Si no está de acuerdo con todos los términos de estos Términos de la aplicación, no descargue, instale, use ni copie el Software.

[Conexión a GitHub](#connecting-to-github)
----------

Si configura el Software para que funcione con una o varias cuentas en el sitio web GitHub.com o con una implementación de GitHub Enterprise Server, el uso del Software también se regirá por los Términos del servicio del sitio web GitHub.com aplicables y/o el acuerdo de licencia correspondiente a su implementación de GitHub Enterprise Server («Términos de GitHub»).

Cualquier uso del Software que viole sus Términos de GitHub aplicables también será una violación de estos Términos de la aplicación.

[Avisos y licencias de código abierto](#open-source-licenses-and-notices)
----------

La licencia de código abierto para el Software se incluye en la documentación "Avisos de código abierto" que se incluye con el Software. Esa documentación también incluye copias de todas las licencias de código abierto aplicables.

En la medida en que los términos de las licencias aplicables a los componentes de código abierto requieran que GitHub haga una oferta para proporcionar el código fuente en relación con el Software, dicha oferta se realiza por el presente y puede ejercerla poniéndose en contacto con GitHub: <https://github.com/contact>

A menos que se acuerde lo contrario por escrito con GitHub, su acuerdo con GitHub siempre incluirá, como mínimo, estos Términos de la aplicación. Las licencias de software de fuente abierta para el código fuente del Software constituyen acuerdos escritos separados. En la medida limitada en que las licencias de software de código abierto reemplazan expresamente estos Términos de la aplicación, las licencias de código abierto rigen su acuerdo con GitHub para el uso del Software o los componentes específicos incluidos del Software.

[Logotipos de GitHub](#githubs-logos)
----------

La concesión de licencia incluida con el Software no es para las marcas comerciales de GitHub, que incluyen los diseños del logotipo del Software. GitHub se reserva todos los derechos de marca registrada y derechos de autor en y para todas las marcas registradas de GitHub. Los logotipos de GitHub incluyen, por ejemplo, los diseños estilizados que incluyen "logotipo" en el título del archivo en la carpeta "logotipos".

Los nombres GitHub, Escritorio de GitHub, GitHub para Mac, GitHub para Windows, Octocat y los logotipos y/o nombres estilizados de GitHub relacionados son marcas comerciales de GitHub. Usted se compromete a no mostrar ni utilizar estas marcas comerciales en modo alguno sin el permiso previo y por escrito de GitHub, salvo lo permitido por la Política de Uso y Logotipos de GitHub: <https://github.com/logos>.

[Privacidad](#privacy)
----------

El Software puede recopilar información personal. Puede controlar qué información recopila el Software en el panel de configuración. Si el Software recopila información personal en nombre de GitHub, GitHub tratará dicha información de acuerdo con la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement).

[Servicios adicionales](#additional-services)
----------

**Servicios de Actualización Automática**

El Software puede incluir un servicio de actualización automática ("Servicio"). Si elige usar el Servicio o descarga el Software que habilita automáticamente el Servicio, GitHub actualizará automáticamente el Software cuando haya una nueva versión disponible.

**Limitaciones y Exenciones de Responsabilidad**

EL SERVICIO SE PROPORCIONA "TAL CUAL", Y NO SE OTORGA NINGUNA GARANTÍA, NI EXPLÍCITA NI IMPLÍCITA. SU USO DEL SERVICIO ES BAJO SU PROPIO RIESGO. GitHub no garantiza que (i) el Servicio cumpla con sus requisitos específicos; (ii) el Servicio es totalmente compatible con cualquier plataforma en particular; (iii) su uso del Servicio será ininterrumpido, oportuno, seguro o libre de errores; (iv) los resultados que puedan obtenerse del uso del Servicio serán exactos o fiables; (v) la calidad de cualquier producto, servicio, información u otro material comprado u obtenido por usted a través del Servicio cumplirá con sus expectativas; o (vi) se corregirá cualquier error en el Servicio.

USTED ENTIENDE Y ACEPTA EXPRESAMENTE QUE GITHUB NO SERÁ CONSIDERADO RESPONSABLE DE NINGÚN DAÑO DIRECTO, INDIRECTO, INCIDENTAL, ESPECIAL, CONSECUENTE O EJEMPLAR, INCLUIDOS ENTRE OTROS, LOS DAÑOS POR PÉRDIDA DE BENEFICIOS, BUENA VOLUNTAD, USO, DATOS U OTRAS PÉRDIDAS INTANGIBLES (INCLUSO SI GITHUB HUBIERA SIDO INFORMADO DE LA POSIBILIDAD DE QUE SE PRODUJERAN TALES DAÑOS) RELACIONADOS CON EL SERVICIO, incluidos, por ejemplo: (i) el uso o la imposibilidad de utilizar el Servicio; (ii) el coste de adquisición de bienes y servicios sustitutivos resultantes de cualesquiera bienes, datos, información, servicios adquiridos u obtenidos, mensajes recibidos o transacciones realizadas a través o desde el Servicio; (iii) el acceso no autorizado o la alteración de sus transmisiones o datos; (iv) las declaraciones o la conducta de cualquier tercero en el Servicio; (v) o cualquier otro asunto relacionado con el Servicio.

GitHub se reserva el derecho en cualquier momento y de vez en cuando de modificar o descontinuar, temporal o permanentemente, el Servicio (o cualquier parte del mismo) con o sin previo aviso. GitHub no será responsable ante usted ni ante ningún tercero por ningún cambio de precio, suspensión o interrupción del Servicio.

[Otras disposiciones](#miscellanea)
----------

1. Prohibición de renuncias. El hecho de que GitHub no ejerza ni exija ningún derecho o disposición de estos Términos de Aplicaciones no constituirá una renuncia a dicho derecho o disposición.

2. Acuerdo completo. Estos Términos de la aplicación, junto con los Avisos de privacidad aplicables, constituyen el acuerdo completo entre usted y GitHub y rigen su uso del Software, reemplazando cualquier acuerdo anterior entre usted y GitHub (incluidas, entre otras, las versiones anteriores de los Términos de la aplicación). ).

3. Legislación Aplicable. Usted acepta que estos Términos de la aplicación y su uso del Software se rigen por la ley de California y cualquier disputa relacionada con el Software debe presentarse ante un tribunal de jurisdicción competente ubicado en o cerca de San Francisco, California.

4. Paquetes de terceros. El Software es compatible con "Paquetes" de terceros que pueden modificar, agregar, eliminar o alterar la funcionalidad del Software. Estos Paquetes no están cubiertos por estos Términos de la Aplicación y pueden incluir su propia licencia que rige su uso de ese paquete en particular.

5. Sin Modificaciones; Acuerdo Completo. Estos Términos de la aplicación solo pueden modificarse mediante una enmienda por escrito firmada por un representante autorizado de GitHub, o mediante la publicación por parte de GitHub de una versión revisada. Estos Términos de la aplicación, junto con las Licencias y avisos de código abierto aplicables y la Declaración de privacidad de GitHub, representan la declaración completa y exclusiva del acuerdo entre usted y nosotros. Estos Términos de la aplicación reemplazan cualquier propuesta o acuerdo previo oral o escrito, y cualquier otra comunicación entre usted y GitHub relacionada con el tema de estos términos.

6. Directivas de Concesión de Licencias a GitHub. La licencia de estos Términos de Aplicaciones se otorga bajo esta [Licencia Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obtener más información, consulte nuestro [repositorio de directivas del sitio](https://github.com/github/site-policy#license).

7. Contáctenos. ¿Preguntas sobre los Términos de servicio? Contacte con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/).
