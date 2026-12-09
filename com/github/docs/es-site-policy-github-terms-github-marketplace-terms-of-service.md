Condiciones de servicio del Mercado GitHub - Documentación de GitHub(function(){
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
4. Condiciones de servicio del Mercado GitHub

[Site policy](/es/site-policy)
----------

En este artículo

Condiciones de servicio del Mercado GitHub
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-terms/github-marketplace-terms-of-service)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-terms%2Fgithub-marketplace-terms-of-service.md)

En este artículo
----------

* [A. Condiciones de servicio de GitHub.com](#a-githubcoms-terms-of-service)

* [B. Requisitos de uso](#b-use-requirements)

* [C. Productos para desarrolladores y proveedores de productos](#c-developer-products-and-product-providers)

* [D. Pago, cronograma de facturación y cancelación](#d-payment-billing-schedule-and-cancellation)

* [E. Sus datos y la política de privacidad de GitHub](#e-your-data-and-githubs-privacy-policy)

* [F. Derechos de los productos del desarrollador](#f-rights-to-developer-products)

* [G. Actualizaciones de productos para desarrolladores](#g-updates-to-developer-products)

* [H. Bloqueo de productos de desarrollador](#h-developer-product-blocking)

* [I. Descargo de responsabilidad; Limitación de responsabilidad; Liberación e Indemnización](#i-disclaimer-limitation-of-liability-release-and-indemnification)

* [J. Otras disposiciones](#j-miscellanea)

¡Bienvenido a GitHub Marketplace ("Marketplace")! Estamos felices de que estés aquí. Lea estos Términos de servicio ("Términos de Marketplace") detenidamente antes de acceder o usar GitHub Marketplace. GitHub Marketplace es una plataforma que le permite seleccionar aplicaciones o acciones de desarrollador (gratis o con cargo) que se pueden usar con su cuenta GitHub.com ("Productos de desarrollador"). Aunque los ofrece GitHub, Inc. ("GitHub", "nosotros"), los Productos de desarrollador pueden ser desarrollados y mantenidos por GitHub o por proveedores de software de terceros. Su selección o uso de los Productos de desarrollador está sujeto a estos Términos de Marketplace y a cualquier tarifa aplicable, y puede requerir que acepte términos adicionales proporcionados por el tercero que otorga la licencia de ese Producto de desarrollador (el "Proveedor de productos"). El uso de modelos de GitHub está sujeto a los [términos de GitHub para productos y características adicionales](/es/site-policy/github-terms/github-terms-for-additional-products-and-features).

Al usar Marketplace, usted acepta estar sujeto a estos Términos de Marketplace.

Fecha de entrada en vigor: 27 de abril de 2026

[A. Condiciones de servicio de GitHub.com](#a-githubcoms-terms-of-service)
----------

GitHub proporciona Marketplace y se rige por estos Términos de Marketplace combinados con su acuerdo principal con nosotros: los [Términos del servicio de GitHub](/es/site-policy/github-terms/github-terms-of-service) o el Acuerdo de cliente de GitHub, o los [Términos de servicio corporativos de GitHub](/es/site-policy/github-terms/github-corporate-terms-of-service) u otro acuerdo heredado de GitHub o un contrato de licencias por volumen de Microsoft. Si configura los Productos para desarrolladores para que funcionen con una o más cuentas en el sitio web GitHub.com, su uso de los Productos para desarrolladores también se regirá por los Términos de GitHub aplicables. Cualquier término en mayúscula que no esté definido en este documento se definirá en sus Términos de GitHub aplicables.

No puede usar un Producto de desarrollador para violar sus Términos de GitHub aplicables. Muchos de estos Productos para desarrolladores se utilizan exclusivamente para realizar tareas automatizadas. Además, múltiples Usuarios pueden dirigir las acciones de un Producto de desarrollador. Sin embargo, si compra y/o configura un Producto de desarrollador en su cuenta, o es propietario de una cuenta con un Producto de desarrollador integrado, será responsable de las acciones del Producto de desarrollador que se realicen en su cuenta o a través de ella.

[B. Requisitos de uso](#b-use-requirements)
----------

Para usar Marketplace, debe tener 13 años de edad o más (si vive en los Estados Unidos; si vive en otro país, debe cumplir con las leyes de edad mínima de su país), tener una cuenta de GitHub válida y tener aceptó sus Términos de GitHub aplicables y estos Términos de Marketplace.

Si acepta estos Términos del Mercado en nombre de una empresa, organización u otra entidad legal, declara que tiene la autoridad para vincular a esa entidad, sus afiliados y todos los usuarios que acceden al Mercado en su nombre a estos Términos del Mercado. . Si no tiene autoridad, no debe aceptar estos Términos del Mercado y no puede usar los servicios del Mercado.

[C. Productos para desarrolladores y proveedores de productos](#c-developer-products-and-product-providers)
----------

Si instala y/o compra un Producto de desarrollador, entonces está comprando los Productos de desarrollador de GitHub y debe realizar los pagos relacionados directamente a GitHub. Sin embargo, está recibiendo acceso y los derechos para usar ese Producto de desarrollador de un Proveedor de productos, no de GitHub (a menos que sea un Producto de desarrollador propiedad de GitHub). El Proveedor de productos es el único responsable del Producto de desarrollador que proporciona, el contenido del mismo y cualquier reclamo que usted o cualquier otra parte pueda tener en relación con ese Producto de desarrollador o su uso de ese Producto de desarrollador.

No somos parte del acuerdo entre usted y el Proveedor de productos con respecto a ese Producto de desarrollador. No somos responsables de ese Producto de desarrollador, su contenido ni de ninguna reclamación que usted o cualquier otra parte pueda tener en relación con ese Producto de desarrollador o su uso de ese Producto de desarrollador. Sin embargo, somos un tercero beneficiario del acuerdo entre usted y el Proveedor de productos para cada Producto de desarrollador, y tendremos el derecho (y se considerará que hemos aceptado el derecho) de hacer cumplir ese acuerdo contra usted como tercero beneficiario. .

[D. Pago, cronograma de facturación y cancelación](#d-payment-billing-schedule-and-cancellation)
----------

Todos los pagos de los Productos para desarrolladores se realizarán a través de GitHub. Las condiciones relativas a sus pagos y tarifas se regirán por lo dispuesto en el [apartado L. Pago](/es/site-policy/github-terms/github-terms-of-service#l-payment) o, en su caso, por el apartado equivalente de las Condiciones de servicio de GitHub que resulten aplicables. Al usar Marketplace, acepta pagar a GitHub cualquier cargo incurrido en relación con su compra del Producto de desarrollador. Cada compra es un contrato electrónico entre usted y GitHub, y usted y el Proveedor de productos. Usted es responsable de proporcionarnos un medio de pago válido para las compras de Productos para desarrolladores. Si solo está comprando Productos de desarrollador gratuitos, no es necesario que proporcione información de pago.

**Calendario de Pagos; No se Realizan Reembolsos.** Su cronograma de pago está determinado por el cronograma de pago que eligió cuando creó su cuenta de GitHub (por ejemplo, gratis, mensual, anual). Para los planes de pago mensuales o anuales, las compras en Marketplace se facturan por adelantado en forma mensual o anual, respectivamente, y no son reembolsables. No habrá reembolsos ni créditos por meses parciales de servicio, reembolsos por reducción de categoría o reembolsos por meses no utilizados; sin embargo, el servicio permanecerá activo durante el período de facturación pagado. Si desea cancelar los servicios del Producto de desarrollador, puede hacerlo accediendo a su Configuración en la barra de navegación global en la parte superior de la pantalla.

Si tiene alguna pregunta, duda o desacuerdo con respecto a su facturación, póngase en contacto con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/).

[E. Sus datos y la política de privacidad de GitHub](#e-your-data-and-githubs-privacy-policy)
----------

**Privacidad**. Al seleccionar o usar un Producto para Desarrolladores, GitHub puede compartir determinada Información Personal (tal como se define en la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement)) con el Proveedor del Producto (si se recibe dicha Información Personal de usted) a fin de proporcionarle el Producto para Desarrolladores, con independencia de su configuración de privacidad. Según los requisitos del Producto de desarrollador que elija, GitHub puede compartir tan solo su nombre de cuenta, ID y dirección de correo electrónico principal o tanto como el acceso al contenido de sus repositorios, incluida la capacidad de leer y modificar sus datos privados. Podrá ver el alcance de los permisos que solicita el Producto de desarrollador, y aceptarlos o denegarlos, cuando le otorgue la autorización a través de OAuth.

Si deja de usar el Producto de desarrollador y revoca el acceso a través de la configuración de su cuenta, el Proveedor del producto ya no podrá acceder a su cuenta. El Proveedor del producto es responsable de eliminar su Información personal de sus sistemas dentro de su ventana definida. Comuníquese con el proveedor del producto para asegurarse de que su cuenta se haya cancelado correctamente.

**Exención de Responsabilidad sobre la Seguridad y la Privacidad de los Datos.** Cuando selecciona o usa un Producto de desarrollador, la seguridad del Producto de desarrollador y la custodia de sus datos, incluida su Información personal (si corresponde), es responsabilidad del Proveedor del producto. Usted es responsable de comprender las consideraciones de seguridad y privacidad de la selección o el uso del Producto de desarrollador para su propio riesgo de seguridad y privacidad y consideraciones de cumplimiento.

[F. Derechos de los productos del desarrollador](#f-rights-to-developer-products)
----------

Los derechos que se le otorgan para usar cualquier Producto de desarrollador son personales y no son transferibles a terceros, como sus usuarios finales. Cualquier derecho para proporcionar o revender Productos de desarrollador a terceros debe ser otorgado directamente por el Proveedor de productos.

[G. Actualizaciones de productos para desarrolladores](#g-updates-to-developer-products)
----------

De vez en cuando, GitHub.com puede verificar con servidores remotos (alojados por GitHub o por terceros) las actualizaciones disponibles para los Productos de desarrollador, incluidas, entre otras, correcciones de errores o funciones mejoradas. Usted acepta que dichas actualizaciones se solicitarán, descargarán e instalarán automáticamente sin previo aviso.

[H. Bloqueo de productos de desarrollador](#h-developer-product-blocking)
----------

GitHub puede bloquear un Producto de desarrollador de nuestros servidores o deshabilitar su funcionalidad por motivos legales o de política. En caso de que debamos bloquear o deshabilitar un Producto de desarrollador, trabajaremos con el Proveedor del producto para notificar a los usuarios afectados.

[I. Descargo de responsabilidad; Limitación de responsabilidad; Liberación e Indemnización](#i-disclaimer-limitation-of-liability-release-and-indemnification)
----------

**Exclusión**. Su uso de Marketplace y cualquier Producto de desarrollador obtenido a través de Marketplace es bajo su propio riesgo. Aparte de lo expresamente indicado, GitHub proporciona Marketplace y Productos para desarrolladores "TAL CUAL" y "SEGÚN DISPONIBILIDAD". GitHub no ofrece ni implica garantías ni compromisos sobre Marketplace y los Productos para desarrolladores, lo que incluye, entre otros, la funcionalidad específica disponible a través de Marketplace y los Productos para desarrolladores, su confiabilidad, disponibilidad o capacidad para satisfacer sus necesidades.

Nos reservamos el derecho en cualquier momento y de vez en cuando de modificar o descontinuar, temporal o permanentemente, Marketplace (o cualquier parte de él) con o sin previo aviso.

**Limitación de Responsabilidad.** Usted entiende y acepta que GitHub no será responsable ante usted ni ante ningún tercero por ninguna pérdida de beneficios, uso, fondo de comercio o datos, ni por ningún daño imprevisto, indirecto, especial, emergente o ejemplar, sin importar su origen, que resulten de: (i) su uso o incapacidad para usar Marketplace o cualquier Producto para Desarrolladores; (ii) cualquier modificación, cambio de precio, suspensión o interrupción de Marketplace o de los Productos para Desarrolladores; (iii) Marketplace en general o el software o los sistemas que hacen que Marketplace esté disponible; (iv) acceso no autorizado o modificaciones de sus transmisiones o datos; (v) declaraciones o conducta de cualquier tercero, Proveedor del Producto o Producto para Desarrolladores en Marketplace; (vi) cualquier otra interacción del usuario que haya introducido o recibido a través de su uso del Marketplace; o (vii) cualquier otro asunto relacionado con el Marketplace.

**Liberación e Indemnización.** Si tiene una disputa con uno o más Proveedores de productos, acepta liberar a GitHub de todos y cada uno de los reclamos, demandas y daños (reales y consecuentes) de todo tipo y naturaleza, conocidos y desconocidos, que surjan o estén relacionados de alguna manera con tales disputas.

Usted acepta indemnizarnos, defendernos y eximirnos de toda responsabilidad frente a cualquier reclamo, responsabilidad y gasto, incluidos los honorarios de abogados, que surjan de su uso del Mercado, lo que incluye, entre otros, su violación de estos Términos del Mercado., siempre que GitHub (1) le proporcione de inmediato un aviso por escrito del reclamo, la demanda, la demanda o el procedimiento; (2) le otorga el control exclusivo de la defensa y resolución de la reclamación, demanda, demanda o procedimiento (siempre que no pueda resolver ninguna reclamación, demanda, demanda o procedimiento a menos que la resolución libere incondicionalmente a GitHub de toda responsabilidad); y (3) le proporciona toda la asistencia razonable, a su cargo.

[J. Otras disposiciones](#j-miscellanea)
----------

1. **Legislación Aplicable.** Usted acepta que estos Términos del Mercado y su uso de los Productos de desarrollador se rigen por la ley de California y cualquier disputa relacionada con los Productos de desarrollador debe presentarse ante un tribunal de jurisdicción competente ubicado en o cerca de San Francisco, California.

2. **No Transferibilidad.** GitHub puede asignar o delegar estos Términos de Marketplace y/o la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement), en su totalidad o en parte, a cualquier persona o entidad en cualquier momento con o sin su consentimiento. No puede ceder ni delegar ningún derecho u obligación en virtud de los Términos del Mercado o la Declaración de privacidad sin nuestro consentimiento previo por escrito, y cualquier cesión y delegación no autorizada por su parte es nula.

3. **Divisibilidad, No Renuncia y Supervivencia.** Si alguna parte de estos Términos del Mercado se considera inválida o inaplicable, se interpretará que esa parte de los Términos del Mercado refleja la intención original de las partes. Las partes restantes permanecerán en plena vigencia y efecto. El hecho de que GitHub no ejercite o exija ningún derecho o disposición de estos Términos de Marketplace no constituirá una renuncia de dicho derecho o disposición. Nuestros derechos bajo estos Términos del Mercado sobrevivirán a cualquier rescisión de estos Términos del Mercado.

4. **Sin Modificaciones; Acuerdo Completo.** Estos Términos del Mercado solo pueden modificarse mediante una enmienda por escrito firmada por un representante autorizado de GitHub, o mediante la publicación por parte de GitHub de una versión revisada. Estos Términos de Marketplace, junto con la [Declaración de Privacidad de GitHub](/es/site-policy/privacy-policies/github-general-privacy-statement), representan la declaración completa y exclusiva del acuerdo entre usted y nosotros. Estos Términos del Mercado reemplazan cualquier propuesta o acuerdo previo oral o escrito, y cualquier otra comunicación entre usted y GitHub relacionada con el tema de estos términos.

5. **Encabezados de Apartado.** A lo largo de estos Términos del Mercado, cada sección incluye títulos de los siguientes términos y condiciones. Los títulos de estas secciones no son legalmente vinculantes.

6. **Directivas de Concesión de Licencias a GitHub.** Los Términos de Marketplace se otorgan bajo esta [Licencia Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obtener más información, consulte nuestro [repositorio de directivas del sitio](https://github.com/github/site-policy#license).

7. **Contáctenos.** ¿Preguntas sobre los Términos del Mercado? Contacte con nosotros mediante el [Portal de soporte técnico de GitHub](https://support.github.com/).
