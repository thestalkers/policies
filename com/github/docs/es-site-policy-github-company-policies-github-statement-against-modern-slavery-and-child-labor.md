Declaración de GitHub contra la esclavitud moderna y el trabajo infantil - Documentación de GitHub(function(){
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
3. [Políticas de empresa de GitHub](/es/site-policy/github-company-policies)
4. Declaración de GitHub contra la esclavitud moderna y el trabajo infantil

[Site policy](/es/site-policy)
----------

En este artículo

Declaración de GitHub contra la esclavitud moderna y el trabajo infantil
==========

Copiar Markdown

Copiar MarkdownUse con cualquier LLM[Visualizar como Markdown (se abre en la pestaña nueva)Abrir página en otra pestaña](/api/article/body?pathname=/es/site-policy/github-company-policies/github-statement-against-modern-slavery-and-child-labor)[Pregunta a Copilot (se abre en la pestaña nueva)Abrir directamente en Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fes%2Fsite-policy%2Fgithub-company-policies%2Fgithub-statement-against-modern-slavery-and-child-labor.md)

En este artículo
----------

* [Estructura, negocio y cadenas de suministro de GitHub](#githubs-structure-business-and-supply-chains)

* [Políticas en relación con la esclavitud moderna y el trabajo infantil](#policies-in-relation-to-modern-slavery-and-child-labor)

* [Leyes y prácticas laborales](#labor-laws-and-practices)

* [Procesos de debida diligencia en relación con la esclavitud moderna y el trabajo infantil en sus negocios y cadenas de suministro](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)

* [Lugares en las cadenas de suministro y negocios de GitHub donde existe el riesgo de esclavitud moderna y trabajo infantil, y los pasos que GitHub ha tomado para evaluar y administrar ese riesgo](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)

* [Eficacia para garantizar que ni la esclavitud moderna ni el trabajo infantil ocurran en las cadenas de suministro o comerciales de GitHub](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)

* [Capacitación para el personal de GitHub sobre la esclavitud moderna y la trata de personas](#training-for-github-staff-about-modern-slavery-and-human-trafficking)

*Declaración de 2018*

Según la Organización Internacional del Trabajo (OIT), [40 millones de personas fueron víctimas de la esclavitud moderna y 152 millones de niños fueron sometidos al trabajo infantil](https://www.ilo.org/global/about-the-ilo/newsroom/news/WCMS_574717/lang--en/index.htm) en todo el mundo en 2016. Tal y como indican los [informes de la OIT](https://www.ilo.org/topics-and-sectors/forced-labour-modern-slavery-and-trafficking-persons):

* 1 de cada 4 víctimas de la esclavitud moderna son niños.
* De los 24,9 millones de personas atrapadas en trabajos forzados, 16 millones son explotadas en el sector privado, como el trabajo doméstico, la construcción o la agricultura; 4,8 millones de personas en explotación sexual forzada y 4 millones de personas en trabajos forzados impuestos por las autoridades estatales.
* Las mujeres y las niñas se ven afectadas de manera desproporcionada por el trabajo forzoso, ya que representan el 99 % de las víctimas en la industria del sexo comercial y el 58 % en otros sectores.

GitHub deplora la presencia y la persistencia de la esclavitud moderna y el trabajo infantil, y se toma en serio su responsabilidad de garantizar que ni la esclavitud moderna ni el trabajo infantil se lleven a cabo en su cadena de suministro ni en ninguna parte de su negocio. ("La esclavitud moderna" en esta declaración se refiere a la esclavitud, el trabajo forzado u obligatorio, la trata, la servidumbre y los trabajadores encarcelados, contratados o en condiciones de servidumbre. "Trabajo infantil" se refiere al trabajo realizado por una persona menor de 16 años de edad, o menor de 14 años para trabajos livianos, siempre que no se limite a períodos que interfieran con la escolarización del niño y no en condiciones que interfieran con la salud o el bienestar del niño. .)

De acuerdo con la [Ley de Esclavitud Moderna del Reino Unido](https://www.legislation.gov.uk/ukpga/2015/30/section/54/enacted) y en consonancia con el [Protocolo de la OIT de 2014 de su Convenio sobre Trabajos Forzosos](https://www.ilo.org/dyn/normlex/en/f?p=NORMLEXPUB:12100:0::NO::P12100_ILO_CODE:P029), la [Declaración de la OIT Relativa a los Principios y Derechos Fundamentales en el Trabajo](https://www.ilo.org/ilo-declaration-fundamental-principles-and-rights-work) y los [Objetivos de Desarrollo Sostenible de las Naciones Unidas (objetivo 8.7)](https://sdgs.un.org/goals/goal8), esta Declaración contra la Esclavitud Moderna y el Trabajo Infantil de 2018 («la Declaración») describe los pasos que ha realizado GitHub para evitar la esclavitud moderna y el trabajo infantil en su negocio o cadena de suministro.

[Estructura, negocio y cadenas de suministro de GitHub](#githubs-structure-business-and-supply-chains)
----------

GitHub es una plataforma de desarrollo de software con sede en San Francisco y empleados y contratistas que trabajan en numerosos países.

Todos los empleados de GitHub y los contratistas independientes individuales son voluntarios y a voluntad. GitHub tiene una fuerza laboral ampliamente distribuida y se esfuerza por brindar compensaciones y beneficios competitivos a sus empleados y contratistas, independientemente de su ubicación. Esto es cierto ya sea que contratemos contratistas independientes directamente oa través de un intermediario.

GitHub no lleva a cabo la fabricación ni produce hardware, ni GitHub utiliza agencias de contratación para los tipos de servicios que suelen realizar los trabajadores migrantes. La naturaleza del negocio de GitHub no lo somete a cambios repentinos en la carga de trabajo o presiones de precios, que a menudo impulsan la demanda de prácticas que aumentan el riesgo de trabajo forzoso en las cadenas de suministro, como las horas extra forzadas.

GitHub ofrece software gratuito y de pago y software basado en web como servicio a clientes de todo el mundo. Los productos de GitHub incluyen:

* GitHub.com: plataforma de alojamiento de código y colaboración Web
* GitHub Enterprise: software de alojamiento de código y colaboración local
* Electron: plataforma para crear aplicaciones de escritorio multiplataforma
* GitHub Desktop: aplicación de escritorio para acceder a GitHub.com y GitHub Enterprise

La cadena de suministro de GitHub consta de bienes y servicios para nuestros productos y operaciones, incluidos los servicios informáticos, la planificación de eventos, la compra de artículos promocionales y minoristas, suministros de oficina y el alquiler de instalaciones, como espacio de oficina y centros de datos.

[Políticas en relación con la esclavitud moderna y el trabajo infantil](#policies-in-relation-to-modern-slavery-and-child-labor)
----------

### [La esclavitud moderna y el trabajo infantil](#modern-slavery-and-child-labor) ###

**Código Ético de GitHub** prohíbe usar, participar, apoyar o tolerar de manera consciente la esclavitud moderna (esclavitud, trabajo forzoso u obligatorio, tráfico de personas, servidumbre o trabajadores que están encarcelados, obligados a trabajar a la fuerza o por el pago de deudas) o el trabajo infantil en sus operaciones comerciales. Cualquier empleado o contratista de GitHub que viole esta prohibición estará sujeto a la rescisión de la relación laboral o comercial.

**Normas de Conducta de GitHub** prohíben las conductas no seguras e ilegales, como usar, participar, apoyar o tolerar de manera consciente la esclavitud moderna (esclavitud, trabajo forzoso u obligatorio, tráfico de personas, servidumbre o trabajadores que están encarcelados, obligados a trabajar a la fuerza o por el pago de deudas) o el trabajo infantil.

GitHub cumple las leyes que prohíben la trata de personas y el trabajo infantil en las jurisdicciones en las que trabaja, incluido el [Reglamento Federal de Adquisiciones de EE. UU. 22.17 sobre la lucha contra la trata de personas](https://www.govinfo.gov/content/pkg/CFR-2009-title48-vol1/pdf/CFR-2009-title48-vol1-part22-subpart22-17.pdf).

Además, GitHub estableció una asociación con el Programa FairHotel, lo que significa que GitHub alienta a sus empleados a elegir hoteles respaldados por FairHotel, donde los trabajadores tienen salarios justos, beneficios adecuados y una voz en el trabajo. Ser socio de FairHotel también significa que GitHub brinda negocios a los hoteles como un empleador justo.

En el futuro, GitHub comunicará esta Declaración a todos los empleados, contratistas y proveedores, incluidos los reclutadores y las agencias de empleo. Además, GitHub está desarrollando capacitación para todos los empleados de GitHub sobre la esclavitud moderna y el trabajo infantil. GitHub publica su Declaración contra la Esclavitud Moderna y el Trabajo Infantil.

GitHub tiene una política de no represalias por informar inquietudes relacionadas con el lugar de trabajo. De acuerdo con esta Declaración, GitHub permite a los empleados y contratistas informar problemas relacionados con la esclavitud moderna y el trabajo infantil sin temor a represalias.

[Leyes y prácticas laborales](#labor-laws-and-practices)
----------

Las prácticas laborales de GitHub son

**justas**:

* GitHub paga a sus empleados y contratistas un salario justo, de acuerdo con los salarios legales aplicables
* GitHub mantiene condiciones de trabajo humanas
* GitHub no requiere que los trabajadores excedan el máximo de horas de trabajo diario establecido por las leyes o regulaciones locales y nacionales
* GitHub paga a sus empleados y contratistas de manera oportuna, con documentación (como un talón de pago) que indica la base sobre la cual se les paga, y mantiene registros de empleados de acuerdo con las leyes locales y nacionales.

**humanas y éticas**:

* GitHub usa solo trabajo voluntario
* GitHub prohíbe el trabajo infantil
* GitHub no se involucra en disciplina física o abuso
* GitHub no tolera el acoso o la discriminación ilegal en la fuerza laboral o el lugar de trabajo

**respetuosas**:

* GitHub protege los derechos de sus empleados a la libertad de asociación y negociación colectiva de acuerdo con los requisitos legales, incluida la publicación de avisos legales de los derechos de los empleados en virtud de la Ley Nacional de Relaciones Laborales.
* GitHub brinda beneficios a los empleados en o por encima de los niveles esperados en la industria
* GitHub anima a los empleados a reportar cualquier queja en el lugar de trabajo y no tolera represalias por reportar

[Procesos de debida diligencia en relación con la esclavitud moderna y el trabajo infantil en sus negocios y cadenas de suministro](#due-diligence-processes-in-relation-to-modern-slavery-and-child-labor-in-its-business-and-supply-chains)
----------

GitHub evalúa su negocio y cadena de suministro en busca de riesgos relacionados con la esclavitud moderna y el trabajo infantil. Basándose en la experiencia interna y externa en derechos humanos, GitHub se comprometió en un análisis interfuncional (que incluye Política, Legal, Adquisiciones, Finanzas y Operaciones, especialmente Recursos Humanos) para determinar dónde existen servicios laborales en su negocio y cadena de suministro e identificar posibles riesgos relacionados con la esclavitud moderna y el trabajo infantil. GitHub prioriza áreas donde esos riesgos pueden ser más significativos en términos de gravedad, escala o probabilidad para una mayor diligencia debida, monitoreo y verificación. GitHub continúa considerando dónde pueden ocurrir riesgos y cómo abordarlos. Además, GitHub ahora obtiene la garantía de sus proveedores de que tienen prácticas consistentes con esta Declaración, incluso mediante el cumplimiento de las leyes relacionadas con la esclavitud moderna o el trabajo infantil.

[Lugares en las cadenas de suministro y negocios de GitHub donde existe el riesgo de esclavitud moderna y trabajo infantil, y los pasos que GitHub ha tomado para evaluar y administrar ese riesgo](#places-in-githubs-business-and-supply-chains-where-there-is-a-risk-of-modern-slavery-and-child-labor-and-steps-github-has-taken-to-assess-and-manage-that-risk)
----------

GitHub no ha identificado ningún proveedor de alto riesgo; sin embargo, la esclavitud moderna o el trabajo infantil serían más probables con los proveedores de servicios que implican trabajo manual, como el apoyo a eventos, la construcción, los servicios de instalaciones y los servicios de alimentación. GitHub auditará a sus proveedores existentes y requerirá que aquellos en áreas de mayor riesgo confirmen que brindan servicios de acuerdo con esta Declaración.

Aunque GitHub no tiene conocimiento de esclavitud moderna real o supuesta o trabajo infantil en su negocio o cadena de suministro, y no tiene una base creíble para creer que está ocurriendo, GitHub se compromete a proporcionar remedios si GitHub mismo causara directamente la esclavitud moderna o el trabajo infantil y a la remediación de patrones más amplios de incumplimiento con esta Declaración causados por deficiencias en los sistemas o procesos de GitHub. La remediación de GitHub para víctimas individuales incluiría protocolos para la acción inmediata apropiada para eliminar las prácticas modernas de esclavitud y trabajo infantil, junto con recursos para servicios razonables y apropiados para víctimas diseñados para compensar el daño experimentado.

[Eficacia para garantizar que ni la esclavitud moderna ni el trabajo infantil ocurran en las cadenas de suministro o comerciales de GitHub](#effectiveness-in-ensuring-neither-modern-slavery-nor-child-labor-is-occurring-in-githubs-business-or-supply-chains)
----------

GitHub cumple y seguirá cumpliendo con las leyes relacionadas con la esclavitud moderna y el trabajo infantil.

En el futuro, GitHub ahora requiere que sus proveedores cumplan con esta Declaración, así como con las leyes relacionadas con la esclavitud moderna y el trabajo infantil. GitHub ahora también requiere que sus proveedores:

* No usar, participar, apoyar ni tolerar la esclavitud moderna o el trabajo infantil
* No utilizar prácticas de contratación o compromiso engañosas o fraudulentas para los empleados o trabajadores contratados
* No cobrar a los empleados ni a los trabajadores contratados tarifas de contratación o compromiso
* No destruya, oculte, confisque ni niegue de otro modo el acceso de un empleado o trabajador contratado al pasaporte, permiso de conducir u otros documentos de identidad;
* Permitirnos rescindir nuestros acuerdos con ellos por cualquier violación de sus obligaciones relacionadas con la esclavitud moderna o el trabajo infantil; y
* Remediar cualquier daño causado a cualquier trabajador que se encuentre sujeto a cualquier forma de esclavitud moderna o trabajo infantil, si así lo exige la ley.

Además, GitHub alienta encarecidamente a sus proveedores a:

* Llevar a cabo procesos de debida diligencia contra la esclavitud moderna y el trabajo infantil, incluidas las evaluaciones de riesgos, para sus proveedores;
* Tomar medidas para abordar los riesgos identificados; y
* Utilizar un lenguaje similar contra la esclavitud moderna y el trabajo infantil con sus proveedores.

Las instrucciones de adquisición de GitHub para los empleados que realizan compras en la empresa ahora incluyen una referencia al requisito de que los proveedores cumplan con el Código de conducta para proveedores de Microsoft o esta Declaración.

[Capacitación para el personal de GitHub sobre la esclavitud moderna y la trata de personas](#training-for-github-staff-about-modern-slavery-and-human-trafficking)
----------

GitHub está desarrollando capacitación sobre esclavitud moderna y trabajo infantil que será obligatoria para todos los empleados, con miras al negocio y la cadena de suministro de GitHub. GitHub enfatizará a los proveedores que brindan servicios que involucran trabajo manual, como soporte de eventos, construcción, servicios de instalaciones y servicios de alimentos, como áreas de mayor riesgo potencial.

**La Junta directiva de GitHub aprobó esta declaración. Consulte una [copia de esta declaración firmada por el Consejo general y el responsable de estrategias de GitHub (PDF)](/assets/images/help/site-policy/github-statement-against-modern-slavery-and-child-labor.pdf).**
